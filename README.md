# Xgo Security Checklist — Demo — v100.0

An original interactive security checklist web app for Joel's own Xgo
projects, inspired by the Threat Intel Dashboard / Abuse IP Checker
family of demos and by the "Master the Book of Secret Knowledge"
style of checklist — **not** a copy of any of them. No outside
branding, logos, assets, or text are used. The name, colours, layout
and copy are original.

Open `index.html` in a browser. Single file, no accounts, no keys, no
network calls.

## What it does

- **21 checklist items in 5 groups** — Passwords (5), Two-factor
  authentication / 2FA (4), Backups (4), Updates (4), Public repos (4).
  Items are written for Joel's own projects, for example:
  - Use a password manager; give GitHub, Gumroad and email their own
    long, unique passwords; change any password that was ever shared,
    pasted or reused.
  - Enable 2FA on GitHub, Gumroad and Google/Gmail; check the recovery
    codes are saved somewhere safe.
  - Back up demo balances and project notes, back up the Xgo project
    files, and check a backup can actually be opened and restored.
  - Update the Xgo apps and demo builds, the browser and phone apps,
    and the computer operating system; remove old or unused apps and
    browser extensions.
  - Review which GitHub repos are public and which are private; check
    no real passwords, keys or tokens are in any public repo; check
    public READMEs do not promise live or real features; review Gumroad
    listings and payouts.
- **Progress bar** — overall % complete and "X of 21 done", plus a
  per-group count (e.g. "1 of 5 done") and a mini progress bar under
  each group heading, and a short note that changes as you progress.
  When the checklist reaches 100%, the date it was last fully
  completed is recorded and shown (browser local date).
- **Tick / untick** — click any item to tick it off (ticked items are
  struck through); click again to untick.
- **Search and filter** — a search box finds items by word, and
  All / To do / Done buttons show only the items in that state.
  A "Jump to next unfinished" button takes you to the first
  unticked item.
- **Collapsible groups** — each group can be hidden or shown, and
  the choice is remembered.
- **My notes** — a private notes box for checklist reminders, saved
  locally like the ticks. Never put a real password, key or token
  in here.
- **Save a copy** — export ticks, notes, collapsed groups and the
  last-finished date as a `.json` file on this device, and import
  one back (with a confirm step and a check that the file is a
  valid checklist file). A "Copy progress summary" button copies
  a short text summary to the clipboard.
- **Print-friendly** — printing shows the whole checklist on a
  light background with buttons and the demo log hidden.
- **Saved locally only** — ticks, notes, collapsed groups and the
  last-finished date are saved in this browser only
  (`localStorage`, key `xgo_security_checklist_v100`) and restored
  on reload. Ticks saved under the old v1 key are carried over
  once automatically, and the old key is then removed. No account,
  no network calls, no data sent anywhere.
- **Reset button** — clears every tick (with a confirm step) and
  removes the saved state; notes are kept. A "Tick everything done"
  button is also provided.
- **Related demos** — footer links to the Xgo Threat Intel Dashboard
  and the Xgo Abuse IP Checker (relative links).

## Honest limits

- **Demo / personal checklist only.** This is general personal
  guidance for Joel's own projects, not professional security advice.
- It does not check anything live: it cannot tell whether 2FA is
  really on, whether a password is really unique, or whether a repo
  really contains a secret. Each item is for Joel to check himself.
  The same limits are listed on the page under "What this checklist
  cannot check".
- It does not scan accounts, repos or devices, and it never connects
  to GitHub, Gumroad or Google.
- Ticks live only in the browser they were made in; they do not sync
  to another device or browser, and clearing browser data clears them.

## Files

- `index.html` — the whole app (HTML, CSS, JavaScript)
- `README.md` — this file


## Changelog

### Milestone A — Find and focus (v2.0–v3.0)
- v2.0: Search box (live, case-insensitive, with a "no items match"
  message) and All / To do / Done filter buttons with `aria-pressed`
  state; groups with no visible items are hidden while filtering.
- v3.0: "Jump to next unfinished" button (expands the group, clears
  the search, focuses the item) and a mini progress bar under each
  group heading alongside the per-group count.

### Milestone B — Data portability and memory (v4.0–v5.0)
- v4.0: Export the whole state (ticks, notes, collapsed groups,
  last-finished date) as `xgo-security-checklist-v100.json` and
  import it back, with file validation and a confirm step; "Copy
  progress summary" copies a short text summary (clipboard API
  with a fallback).
- v5.0: "My notes" box saved locally (debounced save), and the
  date the checklist was last fully completed recorded and shown
  using the browser's local date.

### Milestone C — Accessibility and responsive layout (v6.0–v7.0)
- v6.0: Collapsible groups (Show/Hide button per group with
  `aria-expanded`, choice saved locally), a skip link to the
  checklist, and labelled search / filter / notes controls.
- v7.0: Phone layout at 375px — header stacks and centres, nav
  wraps, action buttons go full-width, progress head stacks, and
  filter buttons share the row evenly; print stylesheet added
  (light background, controls and demo log hidden, collapsed
  groups expanded on paper).

### Milestone D — Consolidation (v100.0)
- v100.0 (13 Dec 2026): Versioned storage — new key
  `xgo_security_checklist_v100`, with one-time automatic migration
  of ticks from the old `xgo_security_checklist_v1` key (old key
  removed after migration); "What this checklist cannot check"
  limits block added to the page; version bumped to v100.0 in the
  header, footer and README. All 21 items, groups, demo log
  (capped 8) and honest limits unchanged; nothing published.

### Earlier versions
- v1.2 (13 Dec 2026): Peak Performance upgrade — one delegated change listener on <main> replaces 21 per-checkbox listeners; group sections, per-group counts and each item's <label> are cached at init instead of re-querying the whole document on every tick; progress update reuses cached group data and writes text only when changed; saves stay synchronous on purpose (one tick writes 21 booleans, so debouncing would only delay persistence); cards use content-visibility to skip off-screen paint. All features, demo log (capped 8, "Demo log · simulated entries only") and honest limits unchanged; no price change; nothing published.
- v1.1 (13 Dec 2026): 2027-spec polish — glassy rounded cards with soft shadows, tighter header with version and SVG shield icon, tabular numbers, 44px touch targets, larger 22px checkboxes and focus-visible outlines, responsive layout, reduced-motion support, and a capped (8) on-screen demo log ("Demo log · simulated entries only", with Clear button) logging local tick/untick, tick-all and reset actions. Added explicit local-only privacy note. Demo warnings and honest limits unchanged; nothing published.

## Testing

- `node --check` on the extracted script: pass (no syntax errors)
- Re-tested after v1.1 (13 Dec 2026): 20/20 pass, 0 errors — including demo-log start/cap/clear, tick/untick logging, check-all, reload restore and reset.
- Re-tested after v1.2 Peak Performance upgrade (13 Dec 2026): 12/12 pass, 0 errors — including tick → 1 of 21 / 5% / Passwords 1 of 5 with synchronous localStorage save, untick, tick-everything 100%, reset removing the storage key, seeded reload restoring 100%, and demo-log cap/clear.
- jsdom functional tests after v1.2: **33/33 pass, 0 errors** — page loads with
  no JS errors, demo / personal-checklist label and no-data-sent
  wording present, 21 items in 5 groups (5/4/4/4/4), initial progress
  0%, ticking one item shows 1 of 21 done / 5% / bar 5% / Passwords
  group 1 of 5 / tick saved to localStorage, unticking restores 0%,
  "Tick everything done" reaches 100% / 21 of 21 / bar 100% with the
  all-done note, reload with seeded localStorage restores 100% and
  all 21 ticks, reset clears all ticks, returns progress to 0% and
  removes the localStorage key, no external network references and
  no `fetch` / `XMLHttpRequest` in the source, and related-demo links
  to the Threat Intel Dashboard and Abuse IP Checker are present.
- jsdom functional tests after v100.0 (13 Dec 2026): **83/83 pass,
  0 errors** — everything above, plus: v100.0 shown in header and
  footer, no external network references, print stylesheet and
  375px-class media query present, skip link and on-page honest-limits
  block present, tick → group mini-bar 20% and save under the v100
  key, search ("gumroad", no-match message, clear restores all),
  To-do / Done / All filters with `aria-pressed`, jump-to-next
  focuses the first unchecked item (and reports nothing left at
  100%), copy summary text (2 of 21, group counts, local-only),
  tick-all records the last-fully-completed local date, export
  produces version-100 JSON with all 21 ticks, notes saved after
  debounce and restored on reload, group collapse persisted on
  reload, valid import (ticks, notes, collapsed, last-full) and
  invalid import rejected with state kept, v1 → v100 migration
  (ticks carried over, old key removed), reset removes the key and
  clears the last-full date while keeping notes, reset cancelled
  by confirm keeps ticks, and demo-log cap (8) and clear. One
  jsdom-only artefact: the export anchor click reports "Not
  implemented: navigation" in jsdom — in a real browser the file
  downloads normally; the exported blob itself was verified.

Suggested price if listed on Gumroad: US$19, in line with Joel's
affordable catalogue. Suggested GitHub repo (private, after approval):
`Xgo-Security-Checklist`.

Nothing has been published.

---
© 2026 Joel Garland / Xgo — All rights reserved. Do not copy, redistribute or use commercially without permission.

## Contribute

Want to help add to this project? See [CONTRIBUTING.md](CONTRIBUTING.md). Contributions are welcome via pull request and are licensed to Joel Garland / Xgo — see CONTRIBUTING.md for details.
