# Creator Command Center

A zero-cost, offline-first personal PWA for managing social channels, tasks, deadlines and manual progress logs.

## Files
- `index.html`: complete app (vanilla HTML/CSS/JavaScript; no external dependencies)
- `manifest.webmanifest`: install metadata
- `sw.js`: offline app-shell cache

## Run locally
A PWA service worker requires a secure context (HTTPS or localhost). For a quick local preview:
1. Extract the ZIP.
2. Run `python -m http.server 8000` from this folder.
3. Open `http://localhost:8000`.

## Publish free
Deploy these files to a static HTTPS host such as GitHub Pages. Create a repository, upload all three files to the published root, and enable Pages in repository settings. Once the HTTPS URL is live, open it on your phone and use the browser's Add to Home Screen / Install option.

## Data
Records are stored in IndexedDB in the browser profile. Use Backup & settings → Export JSON regularly. Import JSON on another device to transfer. There is no automatic cloud sync, login, or multi-device merge.

## Important
- Browser storage can be cleared by device cleanup or browser settings. Keep JSON backups.
- This is a personal tracker, not an analytics integration. Enter platform metrics manually.
- Notifications and background reminders are intentionally omitted to keep the first version simple and reliable.
