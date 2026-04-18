# Cloud agent: run and test mini-support-queue

Use this skill when you need to install dependencies, run the Vite app, exercise the ticket UI, or verify changes with tests and builds. It is scoped to this repository (React 18 + TypeScript + Vite + MSW + Vitest).

## Prerequisites

- Node.js 18 or newer (CI uses Node 20).
- From the repo root: `npm ci` (or `npm install`).

## Auth, secrets, and feature flags

- There is no login flow, API keys, or `.env` usage in this codebase. The UI shows a fixed agent label (`agent-1` in `App.tsx`; assignee sent to the API comes from `AGENT_ID` in `useTickets.ts`).
- There are no feature flags or remote config. Behavior toggles live in code (for example MSW handler logic in `src/mocks/handlers.ts`).

## First-time MSW setup

The browser build expects `public/mockServiceWorker.js`. If it is missing (fresh clone):

```bash
npx msw init public/ --save
```

`package.json` already sets `"msw": { "workerDirectory": ["public"] }` so repeat init is rarely needed unless `public/` was cleaned.

## Run the app (all areas)

```bash
npm run dev
```

Open the URL Vite prints (typically `http://localhost:5173`). The app bootstraps MSW in `src/main.tsx` before rendering (`onUnhandledRequest: 'bypass'`).

**Production-style preview (GitHub Pages base path):** `vite.config.ts` sets `base: '/mini-support-queue/'`. After `npm run build`, use:

```bash
npm run preview
```

and open the preview URL with that path prefix so asset and worker URLs resolve like production.

## Mock API and “backend” behavior (`src/mocks/`)

Handlers in `handlers.ts` intercept same-origin `fetch` to `/tickets`, `/tickets/:id/assign`, and `/tickets/:id/resolve`. In-memory ticket data resets on full page reload.

**Manual checks in the browser**

1. Load the app: list should populate after MSW delay.
2. Create ticket: sidebar form → new row, toast on success.
3. Filter chips: `StatusFilter` narrows the list; counts in header reflect `allTickets`.
4. Assign / assign next / resolve: expect loading state on the row (`actionTicketId`); assign may randomly fail (~10%) with an error toast—retry to verify recovery.

**Adjusting mocks (not flags):** edit `src/mocks/handlers.ts` (delays, failure rate, seed data). Restart dev server if hot reload does not pick up worker changes reliably.

## API client (`src/services/ticket-service.ts`)

Thin `fetch` wrappers with `API_BASE = ''` (relative URLs, MSW-compatible).

**Workflow:** change service → verify in browser network tab (still mocked) or temporarily point `API_BASE` at a real host (not default in repo). Prefer keeping MSW for automated/manual parity unless you add integration tests.

## State and queue rules (`src/hooks/`)

`useTickets` owns fetch/create/assign/resolve, filtering, and errors. Exported helpers `sortTickets` and `getNextEligibleTicket` implement VIP-before-Regular and FIFO-by-`createdAt`.

**Workflow:** read `src/hooks/README.md` for the reducer/action model. After edits, run unit tests (below) and smoke the assign-next and filter flows in the UI.

## UI (`src/components/`, `src/App.tsx`)

Presentational pieces plus `App` wiring. CSS colocated as `*.css`.

**Workflow:** visual pass in `npm run dev`; exercise toasts (success + error paths), spinner states, and disabled buttons when `hasOpenTickets` is false.

## Types (`src/types/`)

Shared shapes for tickets and payloads. Keep in sync with `handlers.ts` and `ticket-service.ts`.

**Workflow:** `npm run build` catches type drift across layers.

## Tests (`src/__tests/`, `vitest.config.ts`)

Vitest runs in Node (`environment: 'node'`). Tests match `src/**/*.test.ts(x)`.

```bash
npm test -- --run
```

Omit `--run` for watch mode during iteration.

**Current focus:** `ticketOrdering.test.ts` covers ordering and “assign next” selection via exported helpers from `useTickets.ts`.

**Adding tests:** place files under `src/` with `.test.ts` or `.test.tsx`; prefer testing pure helpers/reducers without a JSDOM harness unless you add `happy-dom`/`jsdom` to Vitest.

## CI and quality gates (repo root, `.github/workflows/`)

- **Deploy workflow:** `npm ci` then `npm run build` on pushes to `main` (GitHub Pages artifact). It does not run `npm test` today.
- **Lint:** `npm run lint` is defined but **currently fails** because ESLint 9 expects `eslint.config.*` and this repo has no flat config yet. Do not assume lint passes until that is fixed.

**Agent workflow before pushing:** run `npm test -- --run` and `npm run build` at minimum.

## Docs (`docs/`)

Product/requirements context (PDF + markdown). Use for expected behavior; not executed in tests.

---

## Updating this skill

When you discover new setup steps, scripts, env vars, mock tricks, or test commands:

1. Edit this file: `.cursor/skills/cloud-agent-runbook/SKILL.md`.
2. Keep instructions **actionable** (exact commands, paths, and “if X then Y” branches).
3. Note **non-obvious failures** (for example missing `mockServiceWorker.js`, preview base path, flaky assign mock).
4. If CI or scripts change, update the **CI and quality gates** and **Run the app** sections in the same commit as the workflow or `package.json` change.

Prefer one short paragraph per workflow over duplicating README content; link to `README.md` only for general background.
