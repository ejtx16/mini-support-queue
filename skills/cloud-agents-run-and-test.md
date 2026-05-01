# Cloud agents: run and test (mini-support-queue)

Minimal runbook for autonomous agents working in this repo. **Stack:** React 18, Vite 6, TypeScript, Vitest, MSW (browser mocks). **No backend service** in-repo; the browser talks to relative URLs like `/tickets`, which MSW intercepts in development.

---

## One-time setup

1. **Node.js** 18+ (CI uses 20; match that when possible).
2. **Install dependencies** (from repo root):

   ```bash
   npm ci
   ```

   Use `npm install` only if there is no lockfile sync requirement.

3. **MSW service worker** must exist at `public/mockServiceWorker.js`. It is committed in this repo. If it is missing or MSW warns on startup, regenerate:

   ```bash
   npx msw init public/ --save
   ```

   `package.json` already lists `"msw": { "workerDirectory": ["public"] }`.

---

## Commands (run from repository root)

| Command | Purpose |
|--------|---------|
| `npm run dev` | Dev server (Vite). |
| `npm run build` | `tsc -b` then production bundle to `dist/`. |
| `npm run preview` | Serve the production build locally (after `build`). |
| `npm test` | Vitest (watch mode by default). |
| `npm test -- --run` | Vitest **single run** (preferred in CI or agents). |
| `npm run lint` | ESLint on the project. |

---

## Run the app locally

1. `npm run dev`
2. Open the app at the URL Vite prints (typically `http://localhost:5173`).
3. **`base` path:** `vite.config.ts` sets `base: '/mini-support-queue/'` for GitHub Pages. In dev, Vite still serves under that base path, so use:

   `http://localhost:5173/mini-support-queue/`

   If assets or MSW fail to load, confirm you are not opening only the origin root without the base segment.

4. **Production-like check:** `npm run build && npm run preview`, then open the preview URL with the same `/mini-support-queue/` path if applicable.

---

## Login, agents, and feature flags

### Login / sessions

There is **no authentication flow** in this codebase. The UI shows a fixed label **Agent: agent-1** (`src/App.tsx`). The assignee sent to the API is the constant **`agent-1`** in `src/hooks/useTickets.ts` (`AGENT_ID`). Nothing to “log in” for local testing.

### Feature flags / env vars

There are **no feature flags** and no `VITE_*` usage beyond Vite’s defaults. **`import.meta.env.BASE_URL`** is used in `src/main.tsx` so the MSW worker script path matches the configured `base`.

To **simulate** future flags later: add variables in `.env` / `.env.local` with the `VITE_` prefix and read them in app code; document them here when introduced.

---

## By codebase area

### Tooling and entry (`package.json`, `vite.config.ts`, `vitest.config.ts`, `tsconfig.json`, `index.html`)

- **Dev/build:** Vite + React plugin; test runner is Vitest with **`environment: "node"`** (see `vitest.config.ts`).
- **Workflow:** After substantive changes, run `npm test -- --run`, `npm run lint`, and `npm run build` before finishing a task.

### API mocks (`src/mocks/`)

- **`handlers.ts`:** MSW handlers for `GET /tickets`, `POST /tickets`, `POST /tickets/:id/assign`, `POST /tickets/:id/resolve`. Uses in-memory arrays, random delay (~300–800 ms), and **~10% random failure** on assign.
- **`browser.ts`:** Wires handlers into `setupWorker`.

**Testing workflow**

- Change handler behavior here to reproduce bugs (errors, empty lists, slow responses).
- Restart **`npm run dev`** after editing handlers so behavior is obvious (HMR may pick up changes, but a refresh confirms).
- Use browser DevTools **Network** tab; requests should show as handled by the worker when MSW is active.

### Service layer (`src/services/ticket-service.ts`)

- **`API_BASE` is `''`:** requests are same-origin relative paths (`/tickets`, etc.), which MSW intercepts in the browser.

**Testing workflow**

- **Unit:** Prefer importing functions and using **`fetch` mocks** in Vitest if you add tests that call the service directly (today most coverage is via hooks helpers).
- **Integration:** Exercise through the UI with MSW running.

### Hooks and queue logic (`src/hooks/useTickets.ts`)

- Contains **`sortTickets`**, **`getNextEligibleTicket`**, reducer state, and API orchestration.
- Exported helpers **`sortTickets`** and **`getNextEligibleTicket`** are covered by **`src/__tests__/ticketOrdering.test.ts`**.

**Testing workflow**

```bash
npm test -- --run src/__tests__/ticketOrdering.test.ts
```

Edit **`ticketOrdering.test.ts`** when changing VIP/FIFO rules or “assign next” selection.

### UI (`src/components/`, `src/App.tsx`)

- Forms, list, filters, toasts, loading states.

**Testing workflow**

- **Manual:** Run `npm run dev`, exercise create / filter / assign / assign next / resolve; expect delays and occasional assign failures from MSW.
- **Automated:** There are no component tests in-repo yet; adding `*.test.tsx` under `src/` is supported by Vitest’s `include` glob once `environment` supports DOM (e.g. `happy-dom` or `jsdom`) if you extend `vitest.config.ts`.

### Types (`src/types/`)

Shared TypeScript models for tickets and payloads.

**Testing workflow**

- Typecheck is part of **`npm run build`** (`tsc -b`). Keep types aligned when changing handlers or services.

---

## Updating this skill

When you discover a new routine (env vars, test command flags, MSW quirks, preview URLs, CI steps), **append or tighten this file** so the next agent does not rediscover it.

Suggested triggers:

- New **`npm` scripts** or **Vitest** options.
- New **`.env` / `VITE_`** variables or **feature flags**.
- Changes to **`vite.config.ts` `base`** or **static hosting** (affects local URL and MSW worker URL).
- New **test folders** or **required** linters/checks.
- **Handlers** gains new endpoints or failure modes worth a one-line note.

Keep entries **short and actionable**; link to files by path instead of duplicating large blocks of code.
