# Development

*Local setup, the check scripts and the seeds.*

## Running it locally

```bash
npm install
# A Postgres to point at — anything will do
docker run -d --name wed-db -e POSTGRES_USER=wed -e POSTGRES_PASSWORD=wed \
  -e POSTGRES_DB=wed -p 5432:5432 postgres:15-alpine

DATABASE_URL=postgresql://wed:wed@localhost:5432/wed ADMIN_PASSWORD=dev npm run dev
```

Then `http://localhost:3000`, and `/admin` with `ADMIN_PASSWORD`.

The schema creates itself: `database/init.sql` is idempotent and the container runs
it on every boot. Running locally with `npm run dev` skips that, so apply it once
by hand — `psql … < database/init.sql`.

## Checks

None of these need a network, and only `check:finance:db` needs a database, so
they are cheap to run before a commit.

| Command | What it covers |
|---|---|
| `npm run check:types` | `tsc --noEmit` over the app *and* the scripts |
| `npm run lint` | ESLint |
| `npm run check:honeymoon` | Distances, date maths, URL parsing, the calendar grid, `.ics` output, search ranking, seed integrity — 225 assertions |
| `npm run check:changelog` | The changelog parser against fixtures *and* the real `CHANGELOG.md` — 56 assertions |
| `npm run check:photos` | The photo route: thumbs, resizing, 404s, the traversal guard |
| `npm run check:finance` | Budget arithmetic |
| `npm run check:finance:db` | The same against a live database |
| `npm run check:finance:ui` | The finance UI's contracts |
| `npm run audit:finance` | A deeper sweep over the finance logic |

`check:changelog` is the one that catches a hand-editing mistake in
`CHANGELOG.md` — most usefully, **nested backticks inside a code span**, which
cannot parse and render as raw `**` in the in-app viewer.

## Seeds

| Command | What it does |
|---|---|
| `npm run seed:honeymoon` | Loads the bundled Bali/Singapore travel guide into the honeymoon portal — 7 regions, 224 places, 12 notes. Idempotent: it matches on place name and skips anything already there, so it never reverts an edit. |
| `npm run seed:demo -- --yes-wipe` | Fills an instance with a completely fictional wedding. **Destructive.** See [The demo instance](The-Demo-Instance). |

## Conventions worth knowing

- **`CHANGELOG.md` is the source of truth for the version.** There is no number in
  `package.json`. See [Versions and the changelog](Versions-and-the-Changelog).
- **`database/init.sql` is the only copy of the schema.** Some tables are also
  created at runtime by the API route that owns them; if you add one of those,
  add it here too or a fresh install comes up without it.
- **Photos are served through `/api/photos/[...]`, never `/photos/…`** — with
  standalone output, files written into a volume at runtime are not served
  statically. See [Architecture](Architecture).
- `CLAUDE.md` in the repository root carries the working agreements for this
  project: the deploy loop, the changelog rules, and the traps that have cost
  time before.

---

[← All pages](Home)
