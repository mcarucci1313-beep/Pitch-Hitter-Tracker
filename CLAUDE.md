# Pitch Tracker

Single-file web app (`index.html`, vanilla JS, no build step) for charting pitches during
Savannah State baseball games. Originally a claude.ai artifact:
https://claude.ai/artifact/2EJfXbhY8kJTsyjtazHmSL (slug 09f4b193-d62b-4c2e-8331-812c7a3a205d).

## How it works
- State lives in the global `S`; `render()` rebuilds `#app` from string templates; one
  delegated `click`/`change`/`input` handler dispatches on `data-act`.
- Storage: inside Claude it uses `claude.use("db")` (collections `games/{id}` and doc
  `settings/roster`); outside Claude it falls back to `localStorage` (`pitchTracker.v2`).
- `window.PT_OFFLINE = true` turns it into the iPad offline build (localStorage only,
  copy/paste transfer via `PITCHTRACKER1:` prefixed JSON).
- Google Docs export goes through `claude.use("mcp")` → Google Drive `create_file`
  into the Games folder (`GAMES_FOLDER_ID`), then Google Docs `update_doc` for page breaks.
- Pitch location coords are in a 300x330 SVG (catcher's view); zone box is `ZX0..ZX1`, `ZY0..ZY1`.
- Spray-chart coords are in a 300x240 field SVG (viewBox y from 60), home plate at (150,280).

## Data
Game data lives in the artifact database, not in this repo (the repo is public). Local exports go in `data/`, which is git-ignored.

## Working on it
- Open `index.html` directly in a browser to test (runs in local mode).
- To publish changes back to the artifact, republish `index.html` to the slug above.
- **After any change to `index.html`, run `python3 tools/build_offline.py`** and commit `docs/`. That folder is
  the offline iPad app served by GitHub Pages (main branch, /docs): index.html with `PT_OFFLINE = true`, a
  manifest, icons, and a service worker (cache name = hash of index.html, so iPads pick up updates).
  Never edit `docs/index.html` by hand.
- Colors match the tiger logo (`assets/logo.png`): orange #E8641B, blue #2A4088, white, on deep
  navy grounds (#081029 / #101B45 / #192659). Lighter blue #6F8BE8 is used where blue sits on navy charts.
- The tiger head is embedded as base64 in `LOGO` (header, tab icon) and `LOGO_SM` (Google Doc header),
  so the page stays one self-contained file that also works offline.
