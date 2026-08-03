# World of Heto

Personal-brand website for **Heto** — a modern rebuild of the original 2013
"Life of Heto" site, in a dark blue/red "command center" style.

Static site — plain HTML + CSS, no build step. Hosted on GitHub Pages.

## Structure
- `index.html` — home hub (hero + Builds/Play/Shop teasers, About, Connect)
- `builds.html` — projects (AutoRipper, Home Command Center, mods, this site)
- `play.html` — game servers & gaming
- `shop.html` — Heto Shop (placeholder; checkout not yet wired)
- `assets/site.css` — shared stylesheet (all pages)
- `assets/heto-battlestation.jpg` — hero artwork
- `assets/favicon.svg` + `assets/favicon.png` (the H-in-circle logo)

## Local preview
Open `index.html` in a browser, or from this folder run:

    python -m http.server 8080

then visit http://localhost:8080
