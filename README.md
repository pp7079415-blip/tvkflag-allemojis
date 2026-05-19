# EmojiFlag Hub — Static Site

Pure HTML / CSS / vanilla JS. No build step.

## Folder structure
```
project/
├── index.html
├── style.css
├── script.js
├── assets/
└── images/
```

## Run locally
Option 1 — just open the file:
- Double-click `index.html`

Option 2 — local server (recommended, avoids browser file:// quirks):
```bash
cd project
python3 -m http.server 8000
```
Then open http://localhost:8000

Or with Node:
```bash
npx serve project
```

## Notes
- Favorites and recents are saved with `localStorage`.
- Fonts load from Google Fonts (needs internet).
- Place any custom images in `images/`, other downloads in `assets/`.
