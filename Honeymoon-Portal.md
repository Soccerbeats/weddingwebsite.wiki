# Honeymoon portal

*The private trip planner: map, itinerary, places, stays, excursions, guide.*

`/admin/honeymoon` — a private planning tool. It is **not** a public page: there
is no guest-facing route and no WIP toggle, so nothing here is ever visible on the
wedding site.

**Loading the Bali guide.** The portal ships with the guide already extracted
into seed data — 7 regions, 224 places and 12 practical notes. Load it once:

```bash
DATABASE_URL=... npm run seed:honeymoon
```

Coordinates were geocoded ahead of time and committed to
`src/lib/honeymoonCoords.ts`, so this runs in seconds and needs no internet.
Anything the geocoder couldn't resolve is inserted **unpinned**, ready for you to
place by hand.

The seed is **idempotent and non-destructive**: it matches on place name and skips
anything already present, so re-running never overwrites an edit you made.
(The flip side: if you *rename* a seeded place, the next run treats the original
name as missing and re-adds it. Delete rather than rename if you want one gone.)
Use `--dry` to preview and `--no-geo` to skip the network fallback entirely.

**Every seeded pin starts flagged "needs review."** A geocoder will confidently
return *a* result for a name it only half-recognises, and this guide contains
waterfalls that share names across regions. Unconfirmed pins draw with a dashed
amber ring on the map and can be filtered to in both Map and Places tabs. Confirm
them before you plan a day around one.

**Unconfirmed pins are hidden from the map.** A bulk-geocoded guess renders
exactly like a real location, so the map shows only pins you have confirmed. The
count line always says how many are being withheld (*"12 pinned · 114 unconfirmed
hidden"*) — the map never quietly omits things. **⚠ Show unconfirmed** *adds*
them alongside the confirmed pins rather than swapping to them, so you keep your
bearings while reviewing: lasso the ones that look right, Mark reviewed. Anything you have
actually scheduled on a day still shows in that day's view regardless, since
hiding a stop you deliberately planned would break its route.

**Every tab uses the full window width.** The map owns the viewport outright and
never scrolls; the others scroll inside their own container so the heading and
tab bar stay put. Tabs that would read badly as one very wide column lay
themselves out in responsive columns instead — Itinerary shows days two or three
abreast, Guide does the same for regions and notes, and Settings puts its cards
side by side rather than stretching a text input across the screen.

## Dashboard

**Dashboard** is the landing page — the whole trip on one screen, and it is
literally one screen: the layout fills the window with no scrollbar and no dead
space, at any resolution down to a 1280×800 laptop. Cards flex to the space
available and long lists scroll *inside* their own card. Below the point where
nothing could fit, the page scrolls rather than crushing everything.

Its map shows **confirmed pins only** — an unconfirmed pin is a guess, and an
overview built from guesses is worse than a smaller honest one — with **your
itinerary drawn over it**, each day in its own colour with numbered stops. Headline stats
sit top-left (days, countdown, places, pins to review, stays, to-dos,
excursions) with a **small map** alongside them on the right showing everything
pinned; below that the itinerary with each day's stops and empty days flagged,
then a **Needs attention** list, a rough cost, your shortlist, and a
planning-progress bar. It's a read-out rather than another
editor: every number links to the tab that does the work.

The cost figure only counts entries that actually have a number in them, says how
many it couldn't price, and ignores nights and headcount — it's a sense of scale,
not a budget, and it says so on the card.

**Every tab is its own URL** — `/admin/honeymoon`, `/map`, `/itinerary`,
`/places`, `/stays`, `/excursions`, `/guide`, `/settings`. A refresh keeps you where you were, and each
view is bookmarkable. One shared data load backs all six, so moving between them
doesn't refetch.

**The map keeps your view.** Toggling layers never re-frames it — pan and zoom
are yours once you've set them. The map fits itself when you arrive at the page,
and **⤢ Fit** re-frames on demand. (This applies to *all* filters, so changing
region or day no longer auto-zooms either; press Fit when you want it.)

A country filter excludes only places known to be somewhere **else**. A place
whose country is unknown — no region, or a region created without one — stays
visible and is counted in the status line, because a filter that silently drops
unclassified data hides the very things you need to see to fix them. Set a
region's country on the **Guide** tab, or set the country on the place itself in
its editor; regions without one are flagged on the Guide tab.

**Country** is a saved trip setting, not a session preference — pick Indonesia and
it stays picked across refreshes, logins and devices, hiding everything outside
it. Places with no region are hidden while a country is chosen, since there's
nothing to judge them by. **Switching country re-frames the map** to that
country's pins, and clearing back to *All countries* frames everything again —
it's a change of destination, unlike the layer toggles, which still leave your
view exactly where you put it.

**The type dropdown only lists types actually on the map**, with the count in the
label, so it reflects what's in front of you rather than every category that
exists.

**🗓 Show itinerary** overlays every day's stops at once, each day in its own
colour with numbered badges. A panel lists each day and its stops in order, with
numbers matching the badges, so a line on screen reads back to a real plan.

## To Do

**To Do tab.** A checklist for everything that isn't a place — visas, jabs,
insurance, the house-sitter. **Ticking an item asks what happened** — a booking
reference, an outcome, anything worth remembering — and the note shows under the
item afterwards (click it to edit). The tick saves first, so skipping the note
leaves the item done rather than undoing your click. Add an item with an
optional group, tick it off,
set a due date, drag to reorder, hide what's done. Groups are whatever you type
(earlier ones are offered as you go), because a fixed set of categories would be
wrong for someone else's trip. Progress shows on the dashboard.

## Map

**Map tab.** The map runs **full-bleed** — it fills the whole content area edge to
edge and top to bottom, and nothing on this tab scrolls. The filter row sits
above it; the legend, the selected-place card and the lasso actions float *over*
the map rather than taking height from it.

**Lasso select.** Hit **◯ Lasso select** and drag to draw a freehand loop around
any pins you want; everything inside is selected and gets a dark ring. A floating
bar then offers the same verbs as the Places tab — set status, mark reviewed,
delete, clear.

The Places tab's own selection bar carries the same verbs — **Add to day…**, the
**⋯** field menu, mark reviewed, delete — so which ones you get doesn't depend on
whether you happened to select on a map or in a list. A scheduled place says
*which* day it is on, not just that it is on one.

The **⋯** button on that bar, left of *Mark reviewed*, changes **any** field
across the whole selection in two clicks: pick the field, pick the value. Type,
region, country, status, source, review flag, excursion and rating are all there,
with their options built from your own data — a category or region you invented
five minutes ago is in the list. Name, notes and coordinates deliberately are
not: they describe one place, and writing one value across a selection would
destroy them.

Hold **Shift** (or Ctrl/Cmd) while drawing to add to the current
selection instead of replacing it. Clustering switches off while the lasso is
armed, since you can't meaningfully draw around pins hidden inside a count badge.
Places with no coordinates can never be lassoed, so they can't be swept into a
bulk delete by accident.

Pins are **clustered** — framing Singapore and Bali together puts
~1,700 km on screen, where 118 individual pins would collapse into two unreadable
blobs; clustering shows counts that split apart as you zoom. Clustering switches
off while a day's route is displayed, since merging consecutive stops would hide
the ordering the route exists to show.

The view always fits itself to whatever is currently showing: with no
filters it frames Singapore and Bali together; filter to a region and it zooms to
that island; pick a day and it zooms to that day's stops and draws the route
between them in order, numbered. Pin colour is the category, and the legend lists
only the categories actually on screen. Click a pin and its detail card opens in the
**top-right corner**, clear of the legend and the itinerary panel, with an *Open
in Google Maps* link.

## Stays

**Stays tab.** A shortlist for accommodation. Paste (or drop) **Booking.com links
— one per line, several at once** — and each becomes a candidate. Rate them
**👍 Interested / 👎 Not interested** (click the active one again to clear it),
filter by rating, and add price and notes inline. **Preview** opens the listing
in a popup inside the portal, with an *Open in a tab* escape hatch.

Type a bare number into a stay's price field and it tidies itself on Enter —
`250` becomes **$250 per night**, `1200` becomes **$1,200 per night**. Anything
that isn't a plain number is left exactly as typed, so a note like
*~500k IDR entry* survives. The symbol follows the trip's currency in Settings.

Each stay shows the **listing's own photo**, pulled from its Open Graph tags when
the link is added. Stays saved before this existed get a **Get photos for N**
button. Price and notes are still yours to add.

Two limits worth knowing, both imposed by Booking.com rather than by choice:

- **A listing that gives nothing falls back to the URL slug for its name.**
  Booking.com answers an ordinary server request with a bot challenge, but serves
  full metadata to link-preview crawlers, so the title and photo do come through.
  Airbnb gives crawlers nothing — those links save with a slug-derived name and
  no photo.
- **The in-portal preview is best-effort.** Booking.com currently sends
  `frame-ancestors 'none'` in *report-only* mode, so embedding works today but is
  one config change away from not. If the frame doesn't load, the popup says so
  and offers the link instead. Your notes and rating live here either way.

There's no import of your Booking.com favourites — that would need your account
credentials, which this app should never hold. Pasting a batch of links is the
supported route.

## Excursions

**Excursions tab.** Things to do — tours, classes, dives, day trips. Paste or drop
**any link**, not just booking sites; the name and photo come from the page where
it offers them, falling back to the URL when it doesn't. Each card carries:

- **What it is** — the type, from the same category list as everywhere else, so a
  custom one like *Cooking class* works here too
- **Cost** — type `120` and it becomes **$120**. No unit is invented, because an
  excursion might be per person, per couple or per boat; type
  `120 per person` and it stays exactly as typed
- Notes, a 👍/👎 rating, and a **Preview** popup

Excursions are ordinary places carrying a flag, so one can also be pinned on the
map and dropped onto a day like anything else. The flag is separate from the
category deliberately — *what* an excursion is varies, and tying the tab to one
category would drop anything you re-typed.

## Itinerary

**Itinerary tab.** **Drag a day by its ⠿ handle to reorder the trip** — the days
renumber, their dates follow, and each day's stops travel with it. Days have
their own handle in the header so dragging a day never fights the stop handles
or the inline text fields inside it.

Each day also takes a **note** (via its ⋯ menu) and so does each stop — for the
booking ref, what to bring, who to ask for. **Duplicate day** copies a day's
structure and stops onto the end of the trip, and a stop's ⋯ menu can **move it
to another day**. **🖨 Print** produces a clean day-by-day sheet with no admin
chrome — every day, its travel legs, its stops and the guide notes, on paper you
can fold into a passport. **🗓 Export** is the same `.ics` as Settings.

**☰ Days / 🗓 Calendar**, top right, switches between the working list and the
trip on a real calendar — every month it touches, Sunday-first, with the days
either side shown greyed so you can see the shape of it against the month. Each
trip day is a tile with its title, travel legs and first three stops; click one
to open the very same day card the list uses, so there is only ever one place a
day is edited. The calendar needs a **start date** (Settings) to exist at all,
and says so if there isn't one. Your choice of view is remembered in that
browser.

Days are numbered (Day 1, Day 2…). Each day holds:
- a **base** — where you're sleeping, chosen from places categorised *Stay*
- optional **travel legs** — flight/boat/car/train/walk, with times and a
  confirmation reference (add via the day's **⋯** menu)
- an ordered list of **stops**, dragged to reorder, each with an optional time

Between consecutive pinned stops the portal shows the **straight-line distance**,
and warns when a single hop exceeds 40 km. This is not driving time — no routing
API is involved — but on single-lane Balinese roads it's enough to catch a day
that pairs a Canggu beach club with a North Bali waterfall.

A stop doesn't have to be a pinned place: type a free-text label for "lunch near
the rice terraces." Deleting a place that's already scheduled **keeps the stop**
and just unlinks it, so the itinerary never grows holes.

## Places

**Places tab.** The library, built for a few hundred rows: search plus filters for
**source**, region, category, status, *needs review* and *not pinned*. Tick
multiple rows for bulk status changes, to clear review flags, or to **delete the
selection** in one go. Each place carries a status — **Idea → Shortlisted →
Booked** — and rows already on the itinerary show a *scheduled* badge.

**Sources.** Every place and guide note records who suggested it, so batches from
different people stay tellable apart — the bundled data ships as *YouTube Travel
Guide* (224 places, 12 notes) and *Amy's Suggestions* (7 places, 2 notes), and
anything you add yourself defaults to *Added by me*. It is a free-text label, not
a fixed list: type a new one in the place editor and it becomes a filter option
on both the Places and Map tabs automatically. Bulk-deleting a place that is on
your itinerary leaves the stop in place as plain text, and the confirmation says
so before you commit.

**Adding or re-pinning a place.** The editor's **Find** box takes three kinds of
input:

| Input | Example | Accuracy |
|-------|---------|----------|
| A name to search | `Tukad Cepung Waterfall` | Good for landmarks, poor for small businesses |
| A Google Maps link | paste the URL straight in | Exact — reads the pin out of the URL |
| Raw coordinates | `-8.4715, 115.3567` | Exact |

Right-clicking a pin in Google Maps copies the coordinates, which is the most
reliable route for anywhere the search can't find.

**Country sits between Category and Region**, and is normally left alone: it
reads *— from region (Indonesia) —* and follows whatever region you pick, so
there's nothing to keep in sync. Set it explicitly when a place has no region at
all (a one-off with nowhere to file it) or genuinely sits outside its region's
country — the editor says *Overrides its region* when it does. Clear it back to
the inherit option and it follows the region again. The region dropdown shows
each region's country beside its name, so an unset one is visible at the point
you'd notice.

**Categories and regions are yours to manage.** Both dropdowns end with
**＋ Custom…** and **✎ Edit / remove…** — pick it, type the new one, press Enter. A new category is used
immediately and joins the filter lists and the map legend with its own colour; a
new region is created as a real region (so it gets a write-up on the Guide tab)
and is reused rather than duplicated if the name already exists.

**Edit / remove…** opens the list with a usage count against each entry.
Renaming keeps everything filed where it is — the underlying key never changes.
Deleting a **category** moves its places to *Other* rather than stripping them;
deleting a **region** keeps its places and just clears their region. *Other* is
the fallback and can't be deleted.

Categories ship as Stay, Beach Club, Bar, Nightlife, Restaurant, Cafe, Waterfall,
**Beach**, **Hiking**, **Nature**, Temple, Attraction, Activity, Spa, Hair &
Nails, Gym, Cowork, Shopping, Transport, Other — all editable and removable.

**Lasso → itinerary.** With pins selected, **Add to day…** puts every one of them
on that day as stops, skipping any already there. That's the point of selecting
on a map: draw a loop round a neighbourhood and send the lot to Tuesday.

**A pasted or dropped Google Maps link fills in the rest.** It resolves as soon
as it lands — no need to press Find — and sets the **name** (from the link's
place segment), the **address** (reverse-geocoded from the coordinates, so it's a
real address rather than a URL slug), the **pin**, and keeps the **link itself**
on the place. Anything you already typed wins; it only fills blanks.

**+ Add place** sits on the Map tab as well as the Places tab, so a place can be
added without leaving the map.

As soon as there is a coordinate, a **map appears inside the Location card**
showing exactly where the pin landed — so "Looks right" is a judgement you can
actually make rather than a guess. **Drag the pin, or click anywhere on the map,
to move it**; that covers the common geocoder failure of right-street-wrong-side
without going back to Google Maps. Placing the pin by hand counts as confirming
it and clears the review flag on its own.

## Guide

**Guide tab.** The half of the travel guide with no coordinates. Region write-ups
(expand a region to edit its description) and **Know Before You Go** cards grouped
by category — the tap-water warning, the rupiah rate, Grab vs. Gojek, the helmet
law, **driver contacts**, and an **Itinerary ideas** card holding the suggested
Ubud walking route. All inline-editable, all deletable; note bodies grow to fit
rather than scrolling inside a fixed box.

## Settings

**Settings tab — drag the trip onto a calendar.** Two months are shown side by
side: press on the first day you're away and release on the last. The range
shades as you drag, either end can be picked up and moved afterwards, and
**Quick set** does 7 / 10 / 14 days from the current start.

Setting the range **builds the day rows to match it**, which is the point — a
fourteen-night trip stops being fourteen presses of *+ Add day*. Moving the whole
range shifts every date and touches nothing else. Shortening it deletes the
trailing days, and says exactly what is on them first (*"Days 12–14 would be
deleted, along with 7 stops and 1 travel leg"*). **Clear dates** goes back to
relative day numbers and keeps every day.

Also here: the trip's **currency** (the symbol on prices you type as a bare
number, and on the dashboard's rough costs — nothing is converted), and two
exports.

**Take it with you.** **Add to calendar (.ics)** downloads the trip as a calendar
file — one all-day event per day carrying its stops, plus timed events for every
travel leg and every stop with a time. It imports into any phone with no account
and works with no signal, which is the state you'll actually be in. **Download a
backup (JSON)** saves the whole portal to one file; take one before any big bulk
edit, because nothing here is versioned.

**Nothing you delete is really gone for ten seconds.** Deleting a place, a day, a
stop, a travel leg, a guide note or a to-do puts an **Undo** at the bottom of the
screen. Undo restores the row *and* its links — a restored place is re-attached
to the stops it was scheduled on, and a restored day comes back with its stops
and travel legs. Hovering the toast pauses the countdown. Because of this most
deletes no longer ask "are you sure" — a confirm you can undo is two speed bumps
for one hazard. Deleting a whole lasso of places still asks, because "116 places"
is worth reading twice.

**⌘K finds anything.** Places, guide notes, to-dos, days and regions in one box,
from any tab, with ↑↓ and Enter. Every kind is guaranteed a result before the rest
fill by relevance, so two hundred places can't bury the one to-do that matches.
Picking a place opens its editor where you stand; anything else takes you to its
tab.

**The place editor won't throw away your typing.** Escape, the ✕ and a click
outside all ask first if you have changed anything, and stay put if you say no.
**⌘/Ctrl+Enter** saves from anywhere in the form.

Verify the portal's logic (no database or network needed):

```bash
npm run check:honeymoon    # distances, date maths, URL parsing, seed integrity
```

---

[← All pages](Home)
