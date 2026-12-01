# HISTORY — Cookie Consent

Newest first. One section per shipped milestone.

## [M1 — Core] — Unreleased

Outcome: pending. Setup and modal positioning shipped; JavaScript behavior remains.

- modal-css (96cf084..68072f2, 2026-11-06) — positioned the modal relative to the
  viewport, centred it on both axes, and hid it initially so the upcoming JavaScript
  lesson can reveal it. Shipped through issue #3 and PR #4; visual verification
  remains outstanding and the build could not run because Vite was not installed.
- setup (57f66ff..eaedac0, 2026-10-25 to 2026-10-27) — created the repo from the Scrimba
  starter with Vite, marked `.claude/**` as vendored so GitHub language stats reflect
  only the project code, and added the head metadata the starter lacked (doctype, `lang`,
  charset, viewport, page title) via issue #1 and PR #2.
