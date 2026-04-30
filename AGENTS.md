# Mini Support Queue

## Cursor Cloud specific instructions

**App overview:** Single-page React 18 + TypeScript support ticket app using Vite. All API calls are mocked in-browser via MSW (Mock Service Worker) — no backend or database needed.

**Dev server:**
```
npm run dev
```
Runs on `http://localhost:5173/mini-support-queue/` (note the base path).

**Testing:** `npm test -- --run` runs Vitest (10 unit tests for queue ordering/assign logic).

**Build:** `npm run build` runs `tsc -b && vite build`.

**Lint:** `npm run lint` — note that the ESLint config file (`eslint.config.js`) is missing from the repo. This command will fail until the config is added.

**Key gotchas:**
- The Vite base path is `/mini-support-queue/` (configured for GitHub Pages deployment). When accessing the dev server, use `http://localhost:5173/mini-support-queue/` not just `http://localhost:5173/`.
- MSW service worker file is at `public/mockServiceWorker.js` and auto-initializes on page load; no separate server process needed.
- All ticket data is in-memory (resets on page refresh).
