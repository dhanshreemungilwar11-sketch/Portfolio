# Dhanshree Mungilwar – Portfolio

Static site (single `index.html`, no build step, no API keys).

## Run locally
    python3 -m http.server 8000   # then open http://localhost:8000

## Deploy
Netlify: drag this folder in (see DEPLOY.md). Vercel: import the folder, framework "Other", no build command, output dir `.`.

## What was added in this pass
- Dark theme is now the default (toggle still works; saved choice is respected).
- "View project details" dialog per project (keyboard accessible, Esc closes). Edit the `P` array at the bottom of index.html; empty fields are hidden, so only fill in facts that are true.
- Layout-preview mockups for each project, shown only until real screenshots exist (screenshots/tasty-express.png, screenshots/ai-expense-tracker.png).
- Wireless Charging Highway is labelled "Concept design – not a built prototype".
- Active section highlighting in the nav.
- Clicking your name opens a "developer.js" card (typed code, then a greeting, with Let's connect / Explore projects / Resume). The resume icon was removed.
- Skills: "Where I used them" buttons highlight skills per project (mapping in the script near the end of index.html; only uses what project descriptions state). Skill tags also show a "Used in" tooltip.
- Project previews animate on hover (static under reduced-motion).

## Needs external setup
- Contact form uses Netlify Forms: it only delivers on Netlify (enable email notification there). On Vercel it will not send; the mailto links still work.
- Add the two screenshots, and the project detail fields (problem, challenges, learned, future) you want to show.

## Environment variables
None.
