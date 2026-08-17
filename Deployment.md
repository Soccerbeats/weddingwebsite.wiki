# Deployment

*Build, push, redeploy — and what to do when Portainer's button returns a 500.*

## Deployment (Portainer Production)

```bash
# Build and push (--cache-from speeds up repeat builds significantly)
docker pull ghcr.io/soccerbeats/weddingwebsite:latest 2>/dev/null || true && \
docker build --cache-from ghcr.io/soccerbeats/weddingwebsite:latest --target production \
  -t ghcr.io/soccerbeats/weddingwebsite:latest . && \
docker push ghcr.io/soccerbeats/weddingwebsite:latest

# Then in Portainer: Pull and redeploy
```

> ⚠️ Always use image name `ghcr.io/soccerbeats/weddingwebsite:latest` — do not change it.
> The Dockerfile runs `npm run build` internally — no need to run it locally before `docker build`.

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

---

[← All pages](Home)
