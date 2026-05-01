# Cloud Agent Runbook: mini-support-queue

Use this skill whenever you are working on the mini-support-queue codebase.
Read it before writing code, before running tests, and after discovering any
new setup trick or testing pattern worth preserving.

---

## 1. Project at a glance

| Item | Value |
|---|---|
| App type | Frontend-only SPA (React 18 + TypeScript) |
| Bundler | Vite 6 |
| Package manager | npm (use `npm`, not `yarn` or `pnpm`) |
| Mock backend | MSW 2 — all HTTP runs in-browser; no server process needed |
| Agent identity | Hardcoded as `agent-1` in `src/hooks/useTickets.ts` (`AGENT_ID`) |
| Dev URL | http://localhost:5173 (Vite default; no path prefix in dev) |
| Prod base path | `/mini-support-queue/` (GitHub Pages) |
| Node requirement | 18+ |

There is no database, no login screen, and no external API. All ticket data
lives in an in-memory array inside `src/mocks/handlers.ts` and resets on
page refresh.

---

## 2. First-time environment setup

```bash
npm install

# Regenerate the MSW service worker if public/mockServiceWorker.js is missing
# or after an msw version bump:
npx msw init public/ --save
```

No `.env` file is needed. There are no secrets or API keys.

---

## 3. Starting the app

```bash
npm run dev
# → http://localhost:5173
```

The dev server uses Vite's defaults. The `base: '/mini-support-queue/'` in
`vite.config.ts` is only applied on production builds (GitHub Pages). In dev,
all routes are at the root.

MSW starts automatically via `src/main.tsx` when `import.meta.env.DEV` is
true. You will see the following in the browser console when it is working:

```
[MSW] Mocking enabled.
```

If MSW is not intercepting requests, the app will show network errors. Fix:
run `npx msw init public/ --save` and hard-reload the browser.

---

## 4. Running automated tests

```bash
# Run all tests once (CI-style)
npm test -- --run

# Run in watch mode (interactive development)
npm test

# Run a single test file
npm test -- --run src/__tests__/ticketOrdering.test.ts

# Run with verbose output to see individual test names
npm test -- --run --reporter=verbose
```

Tests use Vitest with `environment: "node"`. They import pure TypeScript
functions directly — no browser, no MSW, no DOM required.

Current test file: `src/__tests__/ticketOrdering.test.ts`
Covers: `sortTickets` and `getNextEligibleTicket` from `src/hooks/useTickets.ts`

### Adding new unit tests

Place test files under `src/` matching `**/*.test.ts` or `**/*.test.tsx`.
Import from source files directly. Use `vitest`'s `describe/it/expect` — no
Jest globals needed (Vitest is compatible but not configured with globals).

```ts
import { describe, it, expect } from 'vitest'
```

---

## 5. Linting

```bash
npm run lint
# Runs: eslint .
```

ESLint 9 with TypeScript and React-Hooks plugins is declared in
`package.json` devDependencies. If the command errors with "eslint config not
found", check whether `eslint.config.js` (or `.eslintrc.*`) exists; the
config file is not committed and may need to be created.

---

## 6. Building for production

```bash
npm run build
# Runs: tsc -b && vite build
# Output: dist/

npm run preview
# Serves dist/ locally to verify the build
```

The production build sets `base: '/mini-support-queue/'`. Internal links and
the MSW worker URL will be prefixed accordingly. Always verify that
`public/mockServiceWorker.js` is present before building — it is copied into
`dist/` by Vite.

---

## 7. Codebase areas and testing workflows

### 7a. Mock API (`src/mocks/handlers.ts`)

This file is the entire "backend". All ticket state lives in the `tickets`
array at the top of the file.

**Key behaviors to know:**
- `POST /tickets/:id/assign` has a **10% random failure rate** (`shouldFail()`).
  Retrying is expected. If you are testing assignment logic and see a 500,
  try again.
- Every endpoint adds a 300–800 ms artificial delay (`getRandomDelay()`).
- State resets on every page refresh (array is re-initialized at module load).

**Testing MSW handlers:**
- To add a new endpoint, add an `http.get/post/put/delete` entry to the
  `handlers` array in `handlers.ts`. MSW picks up changes via Vite HMR —
  no server restart needed.
- To temporarily disable the random failure in `shouldFail()` for
  deterministic testing, set the threshold to `0`: `Math.random() < 0`.
- To seed different initial data, edit the `tickets` array literal at the top
  of `handlers.ts`.

**Verifying handler changes without the browser:**
There is no dedicated MSW unit-test setup. Test handler logic by converting
it to a pure function and unit-testing it, or by running the app and using
the browser network tab.

### 7b. Queue ordering logic (`src/hooks/useTickets.ts`)

`sortTickets` and `getNextEligibleTicket` are pure functions exported at the
bottom of the file. They are the primary algorithmic surface area and are
covered by unit tests.

**Testing workflow:**
```bash
npm test -- --run --reporter=verbose
```

To test a new ordering rule, add a `describe` block in
`src/__tests__/ticketOrdering.test.ts` using the `createTicket` helper
already defined there.

**Ticket lifecycle:** Open → Assigned (via `assignTicket`) → Resolved (via
`resolveTicket`). Only `Open` tickets are eligible for `assignNextTicket`.

### 7c. UI components (`src/components/`)

Components are standard React functional components with no external state
management library. State lives in `useTickets` (a `useReducer` hook in
`src/hooks/useTickets.ts`).

**Manual UI testing workflow:**
1. `npm run dev`
2. Open http://localhost:5173
3. Verify the browser console shows `[MSW] Mocking enabled.`
4. Test the feature area you changed.

**Component-level patterns:**
- Loading states: `fetchLoading` (initial fetch) and `createLoading` (form
  submit) are separate booleans. `actionTicketId` tracks which ticket is
  currently being assigned/resolved.
- Error display: the `error` field on state surfaces a toast-style message
  via `src/components/Toast.tsx`. Call `clearError()` to dismiss.
- Filter: `StatusFilter` sets `filter` to `"All" | "Open" | "Assigned" |
  "Resolved"`.

**No component test framework** (no Testing Library, no Cypress) is currently
set up. GUI changes must be verified manually.

### 7d. Service layer (`src/services/ticket-service.ts`)

Thin fetch wrapper. `API_BASE` is `''` (empty string), so all requests go to
relative URLs which MSW intercepts. Do not add an absolute URL here — it will
break MSW interception.

Endpoints used:
- `GET /tickets` → `{ tickets: Ticket[] }`
- `POST /tickets` → `Ticket` (201)
- `POST /tickets/:id/assign` → `{ id, status, assignee }`
- `POST /tickets/:id/resolve` → `{ id, status }`

### 7e. Types (`src/types/ticket.ts`)

Single source of truth for `Ticket`, `CreateTicketData`, `Priority`
(`'VIP' | 'Regular'`), and `TicketStatus` (`'Open' | 'Assigned' | 'Resolved'`).
Changing a type here requires updating `handlers.ts`, `useTickets.ts`, and
any component that references the changed field.

---

## 8. Feature flags

There are **no runtime feature flags** in this codebase (no LaunchDarkly,
Unleash, env-var toggles, etc.).

**Simulating a feature flag for testing:**
- Add a module-level constant in the relevant file:
  ```ts
  const ENABLE_MY_FEATURE = true // toggle manually for testing
  ```
- Or use a Vite define in `vite.config.ts`:
  ```ts
  define: { __MY_FLAG__: JSON.stringify(true) }
  ```
  Then reference `__MY_FLAG__` in source. Remember to add a `.d.ts` shim if
  TypeScript complains.
- Remove or revert flag scaffolding before committing unless the flag is
  intentional.

---

## 9. CI/CD

Defined in `.github/workflows/deploy.yml`:
- Triggers: push to `main`, manual dispatch.
- Steps: `npm ci` → `npm run build` → deploy `dist/` to GitHub Pages.
- Node version: 20.

**Local equivalent of CI:**
```bash
npm ci
npm run build
```

There is no test step in CI. If you add one, insert `npm test -- --run`
before the build step.

---

## 10. Common gotchas

| Symptom | Likely cause | Fix |
|---|---|---|
| Network errors in app, no MSW log | `mockServiceWorker.js` missing from `public/` | `npx msw init public/ --save` |
| `POST /assign` returns 500 sometimes | Intentional 10% failure rate in `handlers.ts` | Retry; or set `shouldFail` to always return false for deterministic testing |
| Ticket data unchanged after code edit to `handlers.ts` | Stale in-memory state | Hard-refresh the browser (`Ctrl+Shift+R`) |
| Build fails: `tsc -b` errors | TypeScript strict mode violations | Fix type errors before running `vite build` |
| Test import errors for `sortTickets` | Function not exported | Confirm `export { sortTickets, getNextEligibleTicket }` at bottom of `useTickets.ts` |
| `base` path issues in dev | `vite.config.ts` sets `base: '/mini-support-queue/'` for prod | In dev this prefix is not active; use root-relative paths |

---

## 11. Updating this skill

Update this file whenever you discover:
- A new setup step that was missing or incorrect.
- A new testing pattern, shortcut, or gotcha.
- A change to the tech stack, scripts, or project structure.
- A new codebase area that deserves its own testing workflow section.

**Process:**
1. Edit `.cursor/skills/runbook.md` with the new knowledge.
2. Add a brief note in the commit message: `docs: update runbook with <topic>`.
3. If the change affects how other agents should set up their environment,
   also consider updating `AGENTS.md` (note: `AGENTS.md` is git-ignored in
   this repo, so it lives only in the local workspace).

Keep entries concrete and command-first. Avoid vague advice; if you cannot
write the exact command, describe exactly where to look in the code instead.
