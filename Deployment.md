# Deployment

*Pushing to main is the deploy — and what to do when Portainer's button returns a 500.*

## The pipeline

**A merge to `main` publishes the image.** There is no laptop step: GitHub Actions
runs the build, and the "Wedding Planner" workflow (`.github/workflows/ci-cd.yml`)
pushes to GitHub Container Registry.

| Event | What happens |
|---|---|
| Pull request (incl. forks) | Image is **built, never pushed** — no credentials needed |
| Push to `main` | Publishes `:latest`, `:v<CHANGELOG version>` and `:sha-<short sha>` |
| Push to `develop` | Builds only |
| `v*` tag | Publishes the version and sha tags — **never moves `:latest`** |

`:latest` is what the Portainer stack pulls, so only `main` is allowed to move it.
A tag marks a *past* release (`git tag v0.9.5 <old sha>`), and if tagging moved
`:latest` the next redeploy would quietly ship old code.

The version in the tag comes from the topmost `vX.Y.Z` heading in `CHANGELOG.md`,
the same way the admin panel decides what version it is — so stamp the changelog
in the same commit. The workflow also runs `npm run build` and
`npm run check:changelog`, so a broken commit or a malformed entry fails there
rather than in a container.

A second workflow, **"Demo Instance"** (`.github/workflows/demo-deploy.yml`),
waits for that image and then builds and publishes the seeder
(`ghcr.io/soccerbeats/weddingwebsite-seeder:latest`), so the demo can reseed
itself with data for whatever just shipped. See [The demo instance](The-Demo-Instance).

So the deploy loop is:

1. Commit with a stamped `CHANGELOG.md` entry, push to `main`.
2. Wait for the run to go green — the image is published.
3. **Pull and redeploy** in Portainer (or the manual compose command below).

Building by hand is still possible and is occasionally the fastest way to test a
Dockerfile change, but it is no longer how anything gets deployed:

```bash
docker build --target production -f docker/Dockerfile \
  -t ghcr.io/soccerbeats/weddingwebsite:latest .
```

> ⚠️ Always use image name `ghcr.io/soccerbeats/weddingwebsite:latest` — do not change it.
> The Dockerfile runs `npm run build` internally, so there is no local build step first.

## If Portainer's "Pull and redeploy" returns 500

**Root cause (confirmed 2026-07-29):** Docker Compose discovers a project's containers by filtering on the *presence* of the `com.docker.compose.config-hash` label — a label compose writes **only on containers it creates itself**. A container made by hand with `docker run` can never have it (you cannot add a label to an existing container). So compose sees **zero** containers for service `web`, tries to create a fresh one, and collides with the name that is already taken:

```
Stack pull successful
Container wedding-web-prod  Error response from daemon: Conflict.
The container name "/wedding-web-prod" is already in use by container "..."
```

**The image pull itself succeeds** — only the container swap fails. Two side effects:

- The web container keeps running the **old** image, so it looks like the deploy silently did nothing.
- A failed redeploy can leave `wedding-db-prod` created-but-stopped, i.e. **the database down**. Always check after a failed attempt:
  ```bash
  docker ps -a | grep wedding-db-prod   # start it if it isn't running
  ```

Diagnose in one command — if `wedding-web-prod` is missing from this list, that is the bug:

```bash
docker ps -a --filter label=com.docker.compose.project=weddingwebsite \
             --filter label=com.docker.compose.config-hash --format '{{.Names}}'
```

**Fix:** the container must be *created by compose*. Adding labels by hand cannot work — see *Manual deploy* below, which uses `docker compose` for exactly this reason. After the fix, `docker compose ... up -d --dry-run` reports both containers as `Running` instead of `Creating`, and Portainer's button works again.

> ⚠️ **Never recreate `wedding-web-prod` with `docker run`.** It produces a container with no `config-hash`, which silently re-breaks Portainer's "Pull and redeploy" until someone recreates it with compose again.

Portainer-EE itself runs in **Proxmox LXC 210**, not on docker-server (which only runs `portainer_agent`). Direct SSH to `10.0.0.210` fails; reach it via `ssh root@10.0.0.100` then `pct exec 210 -- ...`. Stack id is `146`; its compose file lives inside that container at `/var/lib/docker/volumes/portainer_data/_data/compose/146/v1/docker-compose.yml`, and the stack's env vars (`DATABASE_URL`, `POSTGRES_USER`, `POSTGRES_DB`) live in Portainer's own database, not in that file.

## Manual deploy (bypassing Portainer)

Use **`docker compose`**, never `docker run` — this is what keeps the `config-hash` label intact so Portainer can still manage the stack afterwards.

A mirror of the Portainer stack lives on docker-server at `/data/compose/146/v1/` (`docker-compose.yml` + `stack.env`, mode 600 — it holds the DB password and `ADMIN_PASSWORD`). The paths deliberately match the ones inside the Portainer container so the resulting labels line up.

```bash
ssh root@10.0.0.188
cd /data/compose/146/v1
docker pull ghcr.io/soccerbeats/weddingwebsite:latest

# --no-deps so the database is left running untouched
docker compose -p weddingwebsite --env-file stack.env -f docker-compose.yml \
  up -d --no-deps --force-recreate web
```

If the stack files are ever missing, re-copy them from Portainer:

```bash
ssh root@10.0.0.100 'pct exec 210 -- cat /var/lib/docker/volumes/portainer_data/_data/compose/146/v1/docker-compose.yml'
ssh root@10.0.0.100 'pct exec 210 -- cat /var/lib/docker/volumes/portainer_data/_data/compose/146/v1/stack.env'
```

Verify:

```bash
docker inspect wedding-web-prod --format '{{.Config.Labels}}' | grep -o 'config-hash:[^ ]*'  # must be present
curl -o /dev/null -w '%{http_code}\n' http://localhost:3000/             # 200
curl -o /dev/null -w '%{http_code}\n' http://localhost:3000/admin/rsvps  # 307 (login redirect)
docker compose -p weddingwebsite --env-file stack.env -f docker-compose.yml ps
```

The image's own entrypoint/cmd are correct (`docker-entrypoint.sh` + `sh -c "/app/init-db.sh && node server.js"`) — do not override them.

## Redeploying the demo

The public demo — **[weddingwebsitedemo.com](https://weddingwebsitedemo.com)** —
runs on the OVH box as the Portainer stack `weddingwebsitedemo`, with Nginx Proxy
Manager on the same machine in front of it (forwarding to `172.17.0.1:3001`,
since the two stacks sit on different Docker networks). Redeploy it from
Portainer, or by hand:

```bash
ssh root@40.160.231.11
cd /data/compose/160/v1
docker compose pull      # app image *and* seeder
docker compose up -d     # recreates web, reseeds
```

A second copy runs on docker-server at `:3001` from
`/data/compose/demo/docker-compose.yml` — not proxied, LAN only.

The seed runs on every `up`, so the demo comes back holding data for whatever
just shipped. Verify:

```bash
curl -s https://weddingwebsitedemo.com/api/demo-status   # {"demo":true,...}
curl -s -o /dev/null -w '%{http_code}\n' -X PATCH \
  -H 'Content-Type: application/json' -d '{"id":1,"guest_name":"x"}' \
  localhost:3001/api/admin/guest-list                   # 200, and nothing changes
```

If that second command *does* change something, `DEMO_MODE` was refused — check
the database in `DATABASE_URL` is named `demo`. See
[The demo instance](The-Demo-Instance).

---

[← All pages](Home)
