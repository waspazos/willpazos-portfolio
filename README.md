# willpazos.com

Personal portfolio site for Will Pazos — Sr Manager, AI & Data Solutions at Dexerto.

## Stack

Single self-contained `index.html` — vanilla HTML/CSS/JS, no build step.
IBM Plex Mono via Google Fonts. Hash-based routing.

Hosted on Vercel.

## Run locally

Open `index.html` directly in a browser, or:

```sh
npx serve -l 3000 .
```

Then visit `http://localhost:3000`.

## Edits

All content (copy, case studies, notes) lives inline in `index.html`. To add a note or case study, find the `WORK` or `NOTES` arrays in the `<script>` block near the top, and the corresponding `casestudyPage()` / `notePage()` template functions further down.
