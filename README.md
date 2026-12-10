# We ❤️ Your Data – a satirical cookie-consent modal

A landing page that promises to teach you to code by osmosis, then interrupts you with a cookie-consent modal that is upfront about tracking and spamming you. The starter came from Scrimba's Fullstack Developer Path. Every lesson was published as its own issue, branch and pull request, so the commit history is a step-by-step log of the modal coming together.

Live site: [https://we-love-your-data.netlify.app/](https://we-love-your-data.netlify.app/)

## What was built

- **Modal positioning.** Fixed the modal over the page, centred on both axes, and hid it by default so JavaScript decides when it appears.
- **Timed reveal.** `setTimeout` shows the modal 1.5 seconds after load, and a close button hides it again.
- **Form handling.** A name and email form that calls `preventDefault()` on submit and reads the values with `FormData`, and a Decline button set to `type="button"` so it doesn't submit the form.
- **Staged messages.** Nested timers swap the modal text from a loading state to "Making the sale" to a personalised thank-you using the submitted name.
- **Close button unlocked at the end.** The close button starts `disabled` and is only enabled once the final message has shown.
- **Runaway Decline button.** Hovering Decline toggles a class on the button container that applies `flex-direction: row-reverse`, so Accept and Decline swap places.

## Run it locally

```
npm install
npm run dev
```

Vite serves the page at http://localhost:5173.

## Built with

HTML, CSS and vanilla JavaScript, served with Vite. No frameworks.

## Course

Built while working through Scrimba's [Fullstack Developer Path](https://scrimba.com/fullstack-path-c0fullstack).
The starter code is Scrimba's; the modal behaviour is mine.