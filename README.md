# Jayrico Orola — Portfolio

Static site: one `index.html`, no build step, no dependencies.

## Run locally (VS Code)
1. Open this folder in VS Code.
2. Install the recommended **Live Server** extension (prompted automatically).
3. Right-click `index.html` → **Open with Live Server**.

Or from a terminal: `npx http-server -p 8080 -c-1` then open http://localhost:8080.
(Any static server works; the hero plays a frame sequence, not a video.)

## Structure
```
index.html             page markup, styles, and scripts
img/                   logo, profile photo, hero video + poster
img/hero/              hero frames (001-120.webp) scrubbed by scroll; rebuild from hero.mp4 with the ffmpeg command in index.html
portfolio/<platform>/  gallery screenshots
logos/                 tool logos
Jayrico_Orola_CV.pdf   resume
```

## Edit content
All data lives in the `<script>` near the bottom of `index.html`:
- `services` — service cards
- `jobs` — experience timeline
- `gallery` — gallery tabs; add an item as `['Title', 'folder/file.webp', 'Description']`
  and drop the image in `portfolio/folder/`
- `tools` — tool grid; logo file is `logos/<domain>.png`

## Deploy
Drag the folder onto https://app.netlify.com/drop, or push to GitHub and import in Vercel / GitHub Pages.

## Contact form
Currently opens the visitor's email app (mailto). To capture leads, replace the
`#cform` submit handler with a POST to Formspree or a GoHighLevel inbound webhook.
