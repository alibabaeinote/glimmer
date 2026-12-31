# Quality and release gates
## Current automated suite
Run node test.cjs from root: load, empty state, save Persian moment/anchor/mood and combined capture, validation, historical mood IDs/scopes, daily and monthly reporting, Jalali month boundaries, edit timestamps, reload, safe text escaping. node build-design-system.cjs regenerates specimens; guide uses only synthetic examples.

## Manual acceptance tests (complete for each change that affects path)
1. 360, 390, 440px and desktop: no horizontal overflow; labels wrap; bottom nav never covers last action; keyboard can reach controls. Verify iOS Safari separately when device access allows.
2. Capture mood-only and moment+asset: save once, no duplicates, confirm dashboard and journal. Deselect/reselect and keyboard selection; focus visible; no dark border on selected card, white symbol.
3. One scope group above mood cards (now/today/tonight); no repeat below. Actual time at click, including change of minute/day; day and night reflections not hourly bins. Legacy independent scopes retained unless explicitly changed; import and export preserve night. Edit historical record and check same id/timestamps, old labels unchanged.
4. Empty state, invalid orphan detail, failed write, duplicate import, malformed/oversized import, export→import roundtrip; never claim success if mutation fails. Confirm delete only selected note.
5. Month boundaries, timezone and date formatting (including Persian months and Saturday start); previous/next navigation and compare current day.
6. Reduced motion preference off/on; finite touch animations, header stays constant; no gesture-only interaction. Contrast and font legibility; no extra analytics or access requests.
7. Public build: no private note payloads, account/token, private URL, proprietary font or unpublished work. Assets load under project base path; guide and app link both work. Validate repository Pages deployment and public URL independently.
8. Future account/sync: test authorized and unauthorized roles, cross-account reads/writes, logout, migration idempotence, conflict, deletion and account export. No launch until passed.

## Evidence
Functional tests do not prove adoption, therapeutic benefit, or absence of all vulnerabilities. Record test date, commit SHA, devices checked and known limitations. Keep deploy link and rollback commit. Stop on regressions in privacy, persistence or data fidelity; revert to last known working static release.
