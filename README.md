# All-in-One Fortune — Kon's Fortune Shrine (Free Version) for GitHub Pages

Put the contents of this folder at the root of a GitHub repository and
GitHub Pages will serve the free version. PWA-ready: it can be added to a
phone home screen and works offline after the first open.

## Contents

- `index.html` — the free version (Today's Fortune + Numerology, Tarot,
  Omikuji + Read Them All for those 3 traditions)
- `manifest.webmanifest` — PWA manifest (name, icons, display)
- `sw.js` — service worker (offline cache)
- `icon-192.png` / `icon-512.png` / `icon-maskable-512.png` — home-screen icons
- `apple-touch-icon.png` / `favicon-32.png` — iOS icon / favicon

## Publishing (only after the go-ahead)

1. Create a public GitHub repository (e.g. `all-in-one-fortune-free`)
2. Push this folder's contents to the repository root
3. In Settings -> Pages, set Source to "Deploy from a branch",
   Branch `main` / `(root)`, and save
4. After a few minutes it is live at
   `https://<account>.github.io/all-in-one-fortune-free/`
5. Open it on a phone and check home-screen install and offline display

## Updating

- Replace `index.html` and bump the cache version in `sw.js`
  (otherwise an old cache may linger)
- To change the free version's scope, regenerate from the build
  (hidden_files/en/build.py)

## Notes

- Saved data (profiles etc.) stays in the visitor's browser; nothing is sent out
- The entertainment disclaimer is shown inside the app
