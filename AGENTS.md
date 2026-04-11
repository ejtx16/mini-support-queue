# AGENTS.md

## Cursor Cloud specific instructions

This is a React + TypeScript SPA (no backend). All API calls are intercepted in-browser by MSW (Mock Service Worker). There are no external services, databases, or Docker dependencies.

### Quick reference

| Action | Command |
|--------|---------|
| Install deps | `npm install` |
| Dev server | `npm run dev` (serves at `http://localhost:5173/mini-support-queue/`) |
| Tests | `npx vitest run` |
| Build | `npm run build` |
| Lint | `npm run lint` |

### Gotchas

- **ESLint config missing:** The repo declares `eslint` as a devDependency and has an `npm run lint` script, but ships no `eslint.config.js` (required by ESLint 9). Running `npm run lint` will error until a config file is added.
- **Vite `base` path:** `vite.config.ts` sets `base: '/mini-support-queue/'`, so the local dev URL is `http://localhost:5173/mini-support-queue/` (not just `/`).
- **MSW service worker:** `public/mockServiceWorker.js` is already committed. If it ever goes missing, regenerate with `npx msw init public/ --save`.
