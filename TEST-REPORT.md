# Functional testing report

## Executed and passed
- Node syntax checks: app.js, service worker and all four modules.
- Unit tests (`node tests/unit.mjs`): counts, IDs, headword uniqueness, assigned day counts, required core fields, 8 question modes generating prompts/answers, objective answer normalization, test size, adaptive Again/Hard/Good/Easy date calculations, overdue inclusion, CSV formula escaping, schema-version validation.
- Static manifest and referenced offline asset presence (Python JSON and filesystem check).
- Static localhost HTTP server returned status 200.

## Attempted but blocked
Playwright launched Chromium. Localhost navigation returned `net::ERR_BLOCKED_BY_ADMINISTRATOR` under environment browser policy, preventing runtime UI testing. No real-browser success is claimed for navigation, notebook save/restore, IndexedDB persistence, mobile viewport, timer, tests, clipboard/share, synthesis, service worker installation, offline reload, or installability. The code implements these, but browser behavior remains unverified. No iOS/Android device or hosted site was tested. Backup validation is basic schema v1 validation; future schema migrations are not implemented or tested.

## Reproduce
Run `node tests/unit.mjs` at the project root. Serve the folder over localhost or HTTPS and check the following in your own browser: introduce perceive, enter a note, reload, confirm note remains, rate a recall, inspect next review date, take a mini-test, export JSON, reset, restore JSON, confirm old note and score, test mobile layout, then disconnect internet and reload after cache install. Report any failures before relying on this app for long-term use.
