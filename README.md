# Portfolio

Single-page personal site for Ajinkya Datir. Plain HTML, CSS and a little JavaScript. No build step, no dependencies, no framework.

## Files

- `index.html` — the whole page
- `styles.css` — layout, type, colour, responsive rules
- `main.js` — IST clock, scroll reveals, active nav link, footer year
- `fonts.css` + `InterTight.woff2` / `JetBrainsMono.woff2` — self-hosted Inter Tight and JetBrains Mono (latin subset), so the page loads no external fonts
- `favicon.svg` — monogram

## Run it locally

From this directory:

```bash
python3 -m http.server 8000
```

Then open http://localhost:8000

(Opening `index.html` directly works too, since everything is relative and static.)

## Deploying

The site is static, so GitHub Pages can serve it as-is from the root of the default branch. Pages is intentionally not enabled yet.
