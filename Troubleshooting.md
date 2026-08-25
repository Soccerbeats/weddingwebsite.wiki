# Troubleshooting

*Things that have gone wrong before, and what fixed them.*

| Problem | Fix |
|---------|-----|
| Photos not showing | Must use `/api/photos/[filename]` path, not `/photos/[filename]` |
| Thumbnails show broken-image icons | `/api/photos/<file>/thumb` is 404ing. Run `npm run check:photos` — it exercises thumbs, full-size, `?w=` resize and the traversal guard against the route handler directly. In `src/app/api/photos/[...filepath]/route.ts` the trailing `thumb` segment must be stripped **before** the `fs.existsSync()` check, or it stats `<file>/thumb` and 404s everything |
| Can't log in | Verify `ADMIN_PASSWORD` env var; try incognito |
| An admin page shows no data, or a save silently fails | The API now returns **401** without the admin cookie. Check the browser has it (HttpOnly, SameSite=Lax) and that the session hasn't expired — the token lasts 2 hours. A page that fetches an admin endpoint from *public* code will 401 unless the endpoint is one of the three allowlisted reads in `src/middleware.ts` |
| A public page lost its content after a deploy | It probably reads an `/api/admin/*` endpoint that is not allowlisted. The allowlist is `PUBLIC_ADMIN_READS` in `src/middleware.ts`; only add a read whose content is already public |
| The dev server loads but nothing works — buttons dead, forms submit as GETs | Every chunk is 403ing: the origin you are browsing is not in `allowedDevOrigins` in `next.config.ts`. Next 16.3 enforces this where 16.0 only warned, and it bites the docker dev stack because it is reached by the server's LAN address |
| RSVP not found | Guest name must match guest_list exactly (case-insensitive) |
| Registry fetch blank | Amazon blocks scrapes — fill in manually after fetch attempt |
| WIP page showing | Admin → WIP Control → toggle page to Live |
| Build fails | Run `rm -rf .next` then rebuild — stale cache causes false errors |
| Demo instance is saving changes | `DEMO_MODE` was refused. The flag needs the database in `DATABASE_URL` to be named `demo`; check the container's logs for the one-line refusal. A demo that is *actually* read-only always shows the banner, so banner + persisted writes is impossible |
| Demo shows the banner but no data | The one-shot `seed` service failed. `docker logs wedding-seed-demo` — usually the database wasn't up yet, and `docker compose up -d` again re-runs it |
| Demo redeploy hits a port clash | Something else is already on 3001 — most likely a copy of the stack under a different project name. `docker ps --filter publish=3001`, and bring the old one down. The demo compose file pins `name: weddingdemo` so it keeps the same volumes |
| A Portainer webhook 404s with "Unable to find the stack by webhook ID" | The token was never saved. Portainer's UI can show you a UUID it did not persist — check the database before trusting it (see [Deployment](Deployment)). Both servers pull their own images anyway, so a dead webhook costs nothing |
| Saving something returns 500 and the log says "violates not-null constraint" | A blank was coerced to `null` for a column that is `NOT NULL DEFAULT ''`. The field needs `blankAsEmpty: true` in the resource map — `regions.country` and `notes.body` both hit this (v0.9.38); `places.country` and `trip.focus_country` already had it |
| A merge to `main` didn't publish an image | Check the **Wedding Planner** run in Actions. A malformed `CHANGELOG.md` fails `check:changelog` before the image is built; the published version tag comes from its topmost heading |
| Map pins don't respond to clicks | Fixed in v0.9.15, but the shape is worth knowing: Leaflet markers are focusable by default, and focusing one on a map that runs past the bottom of the window scrolls it out from under the cursor between mousedown and mouseup. Markers are created with `keyboard: false` |

## Backup

```bash
# Database
docker-compose exec db pg_dump -U wedding_user wedding_db > backup-$(date +%Y%m%d).sql

# Photos + config
docker cp <container>:/app/public/photos ./backup/photos
docker cp <container>:/app/public/config ./backup/config
```

---

[← All pages](Home)
