# HISTORY — Cookie Consent

Newest first. One section per shipped milestone.

## [M1 — Core] — 2026-12-10

Outcome: shipped. The modal reveals on a timer, handles the form with a loading and thanks sequence, unlocks the close button, and swaps Accept and Decline on Decline hover. Published at https://we-love-your-data.netlify.app/.

- final polish (issue #28, 2026-12-10) — replaced the Scrimba README with a portfolio README, added `netlify.toml`, ignored `.netlify`, restored the head metadata (doctype, `lang`, charset, viewport, title, Open Graph description), and set the GitHub About description and homepage.
- modal-js (2026-12-01 to 2026-12-10) — reveal after 1.5 seconds, close button, form submit with `preventDefault` and `FormData`, nested timers for the loading and thanks messages, close button enabled after the final message, and the Decline hover swap via `flex-direction: row-reverse`.

- modal-css (96cf084..68072f2, 2026-11-06) — positioned the modal relative to the
  viewport, centred it on both axes, and hid it initially so the upcoming JavaScript
  lesson can reveal it. Shipped through issue #3 and PR #4; visual verification
  remains outstanding and the build could not run because Vite was not installed.
- setup (57f66ff..eaedac0, 2026-10-25 to 2026-10-27) — created the repo from the Scrimba
  starter with Vite, marked `.claude/**` as vendored so GitHub language stats reflect
  only the project code, and added the head metadata the starter lacked (doctype, `lang`,
  charset, viewport, page title) via issue #1 and PR #2.
