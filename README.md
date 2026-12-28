# sleepmicrotools.github.io — org root redirect

GitHub Pages organization site for `sleepmicrotools`. The root URL
`https://sleepmicrotools.github.io/` used to return HTTP 404 because only the
project repository `sleep-micro-tools` existed (its Pages URL is
`https://sleepmicrotools.github.io/sleep-micro-tools/`).

This repository holds a minimal, instant redirect from the root to the tools hub:

- `index.html` — meta refresh + `location.replace()` → `/sleep-micro-tools/` (hash preserved), canonical/hreflang to the hub EN/JA.
- `robots.txt` — allow all + sitemap references.
- `sitemap.xml` — sitemap index pointing to `/sleep-micro-tools/sitemap.xml` (source of truth for the 24 URLs).

The actual site content is maintained in `sleepmicrotools/sleep-micro-tools` (project Pages).
Created 2026-12-29.
