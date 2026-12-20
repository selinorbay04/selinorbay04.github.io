# Selin Orbay portfolio site

Static personal portfolio, hosted on GitHub Pages from `main`. Plain HTML, CSS and JS: no build step, no package manager.

## Where to work
- Work only in `~/code/selinorbay04.github.io`. The copy in `~/Desktop` is synced by iCloud, which has evicted files mid-work and corrupted `.git`. It is out of date: never edit or commit there.
- New images the user drops in the Desktop copy arrive as PNG: convert them to JPEG (WebP if they need transparency) before adding them here.

## Rules
- Never push to `main` without my explicit OK. Commit only when I ask.
- For multi-step redesigns, stop after each phase so I can review, and tell me about every deviation from the brief.
- Keep the Bangers graffiti font on the Playground, Art, CAD and sketch titles. It is a deliberate signature.

## Layout
- One `.html` file per page in the repo root (`index`, `projects`, `about`, plus one per project).
- `css/base.css` holds the shared tokens, nav and footer. Each page keeps page-specific values in its inline `:root` through `--nav-*`, `--footer-*` and `--page-bg/fg` tokens.
- `js/motion.js` holds the shared motion and scroll effects.
- Images live in `assests/` (the misspelling is intentional, since every link uses it). Sketch images on the site are the rotated web copies in `assests/playground/sketches/web/`, and the `manifest.json` there holds their dimensions. Never modify the originals.

## Checks
- `python3 tools/check-links.py` verifies that every local `src`/`href` resolves and flags root-absolute (`/...`) links, which break on GitHub Pages. A Stop hook runs it automatically.
- For visual checks, preview pages in the built-in browser. Playwright works only under Node 20 (`~/.nvm/versions/node/v20.20.1`). Screenshots go in `_review/` (gitignored).
