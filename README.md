# Xgo Security Checklist — Demo — v1.2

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
  per-group count (e.g. "1 of 5 done") under each group heading, and a
  short note that changes as you progress.
- **Tick / untick** — click any item to tick it off (ticked items are
  struck through); click again to untick.
- **Saved locally only** — ticks are saved in this browser only
  (`localStorage`, key `xgo_security_checklist_v1`) and restored on
  reload. No account, no network calls, no data sent anywhere.
- **Reset button** — clears every tick (with a confirm step) and
  removes the saved state. A "Tick everything done" button is also
  provided.
- **Related demos** — footer links to the Xgo Threat Intel Dashboard
  and the Xgo Abuse IP Checker (relative links).

## Honest limits

- **Demo / personal checklist only.** This is general personal
  guidance for Joel's own projects, not professional security advice.
- It does not check anything live: it cannot tell whether 2FA is
  really on, whether a password is really unique, or whether a repo
  really contains a secret. Each item is for Joel to check himself.
- Ticks live only in the browser they were made in; they do not sync
  to another device or browser, and clearing browser data clears them.

## Files

- `index.html` — the whole app (HTML, CSS, JavaScript)
- `README.md` — this file


## Changelog
- v1.2 (13 Dec 2026): Peak Performance upgrade — one delegated change listener on <main> replaces 21 per-checkbox listeners; group sections, per-group counts and each item's <label> are cached at init instead of re-querying the whole document on every tick; progress update reuses cached group data and writes text only when changed; saves stay synchronous on purpose (one tick writes 21 booleans, so debouncing would only delay persistence); cards use content-visibility to skip off-screen paint. All features, demo log (capped 8, "Demo log · simulated entries only") and honest limits unchanged; no price change; nothing published.
- v1.1 (13 Dec 2026): 2027-spec polish — glassy rounded cards with soft shadows, tighter header with version and SVG shield icon, tabular numbers, 44px touch targets, larger 22px checkboxes and focus-visible outlines, responsive layout, reduced-motion support, and a capped (8) on-screen demo log ("Demo log · simulated entries only", with Clear button) logging local tick/untick, tick-all and reset actions. Added explicit local-only privacy note. Demo warnings and honest limits unchanged; nothing published.

## Testing

- `node --check` on the extracted script: pass (no syntax errors)
- Re-tested after v1.1 (13 Dec 2026): 20/20 pass, 0 errors — including demo-log start/cap/clear, tick/untick logging, check-all, reload restore and reset.
- Re-tested after v1.2 Peak Performance upgrade (13 Dec 2026): 12/12 pass, 0 errors — including tick → 1 of 21 / 5% / Passwords 1 of 5 with synchronous localStorage save, untick, tick-everything 100%, reset removing the storage key, seeded reload restoring 100%, and demo-log cap/clear.
- jsdom functional tests: **33/33 pass, 0 errors** — page loads with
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

Suggested price if listed on Gumroad: US$19, in line with Joel's
affordable catalogue. Suggested GitHub repo (private, after approval):
`Xgo-Security-Checklist`.

Nothing has been published.
