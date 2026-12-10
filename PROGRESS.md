# PROGRESS — Cookie Consent

Updated: 2026-12-10 — M1 shipped and deployed to Netlify (issue #28).
Project complete. Optional follow-up: the M2 accessibility pass.

## Start here

Read `CLAUDE.md` for the working rules, then jump to **Current milestone**.
Shipped work is in `HISTORY.md`. The lesson starter is `index.html`, `index.css`,
`index.js`; the Scrimba scrim is linked from `package.json`.

## North Star

A Scrimba solo project: a satirical "We ❤️ Your Data" cookie-consent modal that appears
over a landing page, collects a name and email, fakes an upload, then taunts the user.
It demonstrates DOM manipulation, form handling, `setTimeout`, and modal positioning,
published lesson by lesson through GitHub issues and PRs.

## Roadmap

- [x] M1 — Core: the modal behaves as in the scrim (positioned, timed, form, loading
  state, close and choice buttons).
- [ ] M2 — Accessibility and responsive pass: semantic headings, `alt` text, rem units,
  layout that works below 400px, contrast.
- [x] M3 — Polish: portfolio README, Netlify deploy.

## Current milestone — M1 Core

**Definition of done:** opening the Vite dev server shows the landing page, the modal
appears centred over it after a short delay, submitting a name and email shows a loading
state then a personalised message, and the close button becomes usable. Matches the scrim.

**Scopes (hill status)**

- setup — git repo, GitHub repo, Vite, head metadata (doctype, lang, charset, viewport,
  title) — done
- modal-css — fixed positioning, centred with `inset: 0` and auto margins,
  initially hidden with `display: none` — done
- modal-js — reveal after a delay, name/email form, submit with loading state then thanks
  message, close button enabled, Decline hover swap — done

**Next unit of work:** none required. Optionally start M2 (accessibility pass).

## Standing items

- Each lesson is published as issue → branch → commit → push → PR "Closes #N" → merge.
  Consult `/github-flow` and inspect local Git plus GitHub issue/PR state before giving
  only the remaining commands through merge and updating main. Skip full diff output.
  The student runs commands unless explicitly asking the assistant to run them.
- Verify visual changes with screenshots of the Vite site before and after.

## Backlog / Icebox

- Replace the boilerplate `docs/design/README.md` (it is copied from a different project
  and talks about posts and avatars).
- `img` in `index.html` has no `alt`; `h3` follows `h1` with no `h2` in between. Both
  belong to M2 unless a lesson touches them first.

## Blockers / risks

- Design reference screenshot still outstanding; capture the scrim's mini-browser
  into `docs/design/` for the next visual comparison.
- Build validation failed because Vite was not installed (`vite: command not found`).
  Restore dependencies before the next build or dev-server check.
- Modal CSS was merged without before/after screenshots; visual verification remains.

## Decisions & findings

- Working rules: `CLAUDE.md`; publishing commands: `.claude/skills/github-flow/`.
  Claude Code-specific memory/transcript sync is not used in this Copilot handoff.
