# AGENTS.md

## Cursor Cloud specific instructions

### What this is
Single static web app: `index.html` (no build system, no package manager, no backend). It's a Korean labor-cost settlement app ("인건비 정산"). All data is persisted in the browser's `localStorage` (key `ingunbi_db_v2`); there is no server-side database. The only external dependency is the SheetJS `xlsx` library loaded from a CDN at runtime (used for Excel export, with a CSV fallback if the CDN is unavailable).

### Running it
There is nothing to install or build. Serve the file with any static server and open it in a browser:

```
python3 -m http.server 8000   # then open http://localhost:8000/index.html
```

Opening `index.html` directly via `file://` also works.

### Notes / gotchas
- No lint/test/build tooling exists in this repo. "Testing" means manually exercising the UI in a browser.
- Excel export needs internet access for the `xlsx` CDN; without it the app falls back to CSV export.
- App state lives entirely in `localStorage`; clear it (or use the in-app data wipe) to reset to the seeded default sites.
