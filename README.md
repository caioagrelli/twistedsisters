# Twisted Sisters at Pub 21

Landing page for Twisted Sisters at Pub 21 — 107 4th Ave W, Ada, MN 56510.

Single-file static page (`index.html`). No build step, no external dependencies:
CSS and JavaScript are inline and all artwork is embedded as base64 SVG.

## Features

- Mobile-first responsive layout, breakpoints at 768 px and 1120 px
- Accessibility: semantic HTML, WCAG AA contrast, keyboard navigation,
  touch targets of at least 44 px, honours `prefers-reduced-motion`
- Click-to-call button pinned in the header
- Google Maps loaded on demand — the map only contacts Google once the
  visitor asks for it, so the page stays fast and private by default

## Structure

```
index.html                      the whole site
copy.md                         section-by-section copy
.github/workflows/deploy.yml    automatic GitHub Pages deployment
```

## Development

There is no build step. Open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 8000
```

## Deployment

Every push to `main` triggers the workflow and publishes to GitHub Pages.
Under **Settings → Pages**, set **Source: GitHub Actions**.

## To confirm with the owner

- Opening hours — sources disagree; the page currently shows Tue–Sat 11:00 AM–2:00 AM
- Menu prices — none are published, only the $10–20 range
- Burger descriptions — drafted from customer reviews, pending approval
