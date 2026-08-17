# Registry

*The honeymoon fund and the Target/Amazon product registry.*

## Registry — Honeymoon Fund

1. Go to **Admin → Registry → Honeymoon Fund**
2. Click **+ Add Experience** — enter emoji, title, price, description
3. Use **+ Log Gift** to record contributions received via Venmo/Zelle/etc.
4. Items show progress bars and "Fully Funded" badge when complete

## Registry — Product Items (Target & Amazon)

#### Bulk import from Target registry (bookmarklet method)

Target doesn't offer a native CSV export, so a one-click bookmarklet handles it:

1. In **Admin → Registry → Registry Items**, expand **🎯 Import from Target Registry** → click **Show bookmarklet instructions**
2. Drag the **"🎯 Export Target Registry"** link to your browser bookmarks bar
3. Go to **target.com** → your registry → **Manage registry**; scroll until all items are visible
4. Click the bookmark — a `target-registry.csv` file downloads automatically
5. Back in the admin panel, click **Upload CSV** — every item imports with title, price, image, and link
6. Duplicate items (same title) are skipped automatically

#### Bulk import from Amazon registry (recommended for Amazon)

1. Go to your Amazon registry → **Manage** → **Download list as spreadsheet (.csv)**
2. In **Admin → Registry → Registry Items**, click **Upload CSV**
3. Select the downloaded file — every item imports individually with title, price, image, and link auto-populated
4. Duplicate items (same title) are skipped automatically

#### Add individual items by URL

1. Paste a product URL (e.g. `https://www.target.com/p/...`) → click **Fetch →**
2. The site auto-fills title, image, description, and price from the page
3. Edit any field if the auto-fetch is incomplete (Amazon may block single-URL fetches)
4. Click **Save Item** — it appears on the public Registry tab immediately
5. Items are grouped by store on both admin and public pages

---

[← All pages](Home)
