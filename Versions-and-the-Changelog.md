# Versions and the changelog

*How versions work, the entry format, and the in-app viewer.*

## Versions and the changelog

**`CHANGELOG.md` is the source of truth for the app's version.** The topmost
`vX.Y.Z` heading *is* the version — there is no number in `package.json` to keep in
step. The button beside the **Admin Panel** heading shows it, so the panel always
says which build you are looking at, and a dot appears when that version is one
this browser hasn't opened.

Every entry is stamped:

```
## vX.Y.Z — [Released|Unreleased] <title> (`branch`, YYYY-MM-DD HH:MM)
```

Times are UTC (`date -u '+%Y-%m-%d %H:%M'`), entries are newest-first, and changes
go under `### Added` / `### Changed` / `### Fixed` — the viewer renders those three
as coloured badges. Bump the patch on every deploy, the minor when asked. Flip
`[Unreleased]` → `[Released]` when it ships. Entries predating the convention carry
a date but no time.

**The viewer is `/admin/changelog`**, and it is Jarvis's changelog view carried
over class-for-class: a sticky version nav down the left — version, tag and title
per item — beside a reading pane of cards, each with a version pill, a
Released/Unreleased pill, its date and badged groups. A **scrollspy** highlights
the version you are reading and scrolls the *nav* to keep it visible, never the
reading pane; clicking a version jumps to it. Inter for titles, DM Mono for
versions. The nav hides below a 640px **container** width rather than viewport
width, because the admin sidebar eats 256px of the window and the pane is what
matters.

The version button appears in the sidebar and in the mobile top bar, sharing one
request, because on a phone the sidebar's own header sits behind the site's
floating nav and can't be tapped.

Markdown is parsed into tokens and rendered as React elements — never
`dangerouslySetInnerHTML` — so nothing in the file can be injected as markup.
Verify the parser against the real file:

```bash
npm run check:changelog
```

---

[← All pages](Home)
