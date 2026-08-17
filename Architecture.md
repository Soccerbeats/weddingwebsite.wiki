# Architecture

*Where data lives, the database tables, and the stack it is built on.*

## File Storage

| Data | Location | Persisted via |
|------|----------|---------------|
| Uploaded photos | `public/photos/` | Docker volume |
| Site config | `public/config/site.json` | Docker volume |
| Photo metadata | `public/config/photos.json` | Docker volume |
| Timeline | `public/config/timeline.json` | Docker volume |
| Registry items | inside `site.json` (`registryItems[]`) | Docker volume |
| RSVPs / guest list | PostgreSQL | Docker volume |

> Photos are served via `/api/photos/[filename]` — not as static files — because Next.js standalone doesn't serve runtime volume files statically.

## Database Tables

| Table | Purpose |
|-------|---------|
| `rsvps` | Guest RSVP submissions |
| `guest_list` | Pre-populated guest list with contact info |
| `wip_toggles` | Per-page WIP/Hidden toggle state |
| `seating_*` | Seating chart room/table/assignment data |
| `donations` | Wedding/shower gifts from guests (Registry page) |
| `finance_settings` | Headcount and payment-plan config (single row) |
| `finance_categories` / `finance_items` / `finance_subitems` | Budget sections, line items, and component parts |
| `finance_payers` | Who pays, with share percentages |
| `finance_purchases` | Spend log, linked to a payer and either a budget line or a whole section |
| `finance_contributors` / `finance_receipts` | Gift-money pledges and the payments actually received, earmarkable to a line or section |
| `finance_schedule` | Scheduled payments — deposits, instalments, final balances, with due dates |
| `finance_snapshots` | One row per day of headline figures, for the trend chart |
| `honeymoon_trip` | Trip title, optional start date, currency (single row) |
| `honeymoon_regions` | Areas (Canggu, Ubud, Singapore…) with the guide's write-up |
| `honeymoon_places` | The candidate library — coordinates, category, status, links |
| `honeymoon_days` / `honeymoon_stops` / `honeymoon_travel` | Itinerary: numbered days, ordered stops, travel legs |
| `honeymoon_notes` | Know Before You Go cards (money, water, transport, culture) |

## Tech Stack

- **Frontend**: Next.js 16, React 19, TypeScript, Tailwind CSS
- **Backend**: Next.js API Routes, Node.js 20
- **Database**: PostgreSQL 15
- **Auth**: Cookie-based with bcrypt
- **File Storage**: Docker volumes, served via API route
- **Deployment**: Docker multi-stage build → GitHub Container Registry → Portainer

---

[← All pages](Home)
