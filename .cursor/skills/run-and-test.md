# Skill: Run & Test — Mini Support Queue

Use this skill whenever you need to set up, run, or test this codebase.  
It covers the full lifecycle from a clean clone to running the dev server,  
executing automated tests, and doing manual verification.

---

## 1. First-Time Setup

```bash
cd /workspace
npm install
npx msw init public/ --save   # copies mockServiceWorker.js into public/
```

There are no environment variables, `.env` files, credentials, or external  
services to configure. The app is entirely self-contained: all HTTP is  
intercepted by Mock Service Worker (MSW) running in the browser.

---

## 2. Running the App

### Development server
```bash
npm run dev
# Opens on http://localhost:5173
```

The dev server starts Vite and MSW automatically. No separate backend process  
is needed. MSW intercepts every fetch to `/tickets`, `/tickets/:id/assign`, and  
`/tickets/:id/resolve` at runtime.

### Production preview (optional)
```bash
npm run build          # tsc -b && vite build → dist/
npm run preview        # serves dist/ on http://localhost:4173
```

> **Note:** `vite.config.ts` sets `base: '/mini-support-queue/'`, which matters  
> for the GitHub Pages deploy but not for local development or preview.

---

## 3. Area Map

| Area | Key files | What it does |
|------|-----------|--------------|
| Entry | `src/main.tsx`, `index.html` | Bootstraps MSW then mounts React |
| UI shell | `src/App.tsx` | Composes all panels, owns top-level handlers |
| State | `src/hooks/useTickets.ts` | All ticket state via `useReducer`; exports `sortTickets`, `getNextEligibleTicket` |
| API layer | `src/services/ticket-service.ts` | Thin `fetch` wrappers — no auth, base URL is `''` |
| Mock API | `src/mocks/handlers.ts` | MSW handlers; in-memory array, 300–800 ms delay, 10% failure on assign |
| Types | `src/types/ticket.ts` | `Priority`, `TicketStatus`, `Ticket`, `CreateTicketData` |
| Components | `src/components/` | `CreateTicketForm`, `TicketList`, `TicketCard`, `StatusFilter`, `Toast`, `LoadingSpinner` |
| Tests | `src/__tests__/ticketOrdering.test.ts` | Vitest unit tests for sorting and next-ticket logic |

---

## 4. Automated Tests

```bash
npm test                      # runs Vitest in watch mode
npm test -- --run             # single pass (CI-friendly)
npm test -- --reporter=verbose
```

**What's tested:** `src/__tests__/ticketOrdering.test.ts` covers:
- `sortTickets()` — VIP before Regular, FIFO within each priority
- `getNextEligibleTicket()` — returns first Open VIP, falls back to Regular, null when none

Both functions are named exports from `src/hooks/useTickets.ts` and are pure,  
so tests run in a `node` environment with no DOM setup needed.

**Adding tests:** drop a `*.test.ts` or `*.test.tsx` file anywhere under `src/`  
and Vitest will pick it up automatically (see `vitest.config.ts`).

---

## 5. Linting & Type-Checking

```bash
npm run build         # tsc -b catches all type errors before bundling
```

> **Known issue:** `npm run lint` currently fails with  
> `ESLint couldn't find an eslint.config.(js|mjs|cjs) file.`  
> The repo ships ESLint 9 but no flat config file. Until an  
> `eslint.config.js` is added, rely on `npm run build` (tsc) for  
> static analysis. There is no Prettier config — formatting is not  
> enforced automatically.

---

## 6. Mock API Behavior & How to Override It

The MSW handlers in `src/mocks/handlers.ts` have two behaviours to know:

| Behaviour | Where it lives | How to change it for testing |
|-----------|---------------|------------------------------|
| 300–800 ms random delay on every route | `getRandomDelay()` | Replace with `delay(0)` or `delay(100)` |
| 10% random failure on `POST /tickets/:id/assign` | `shouldFail()` | Force `return true` to always fail, or `return false` to always succeed |

Because MSW runs in the browser, you can also override specific handlers at  
runtime from the DevTools console:

```js
// Force every assign to fail (paste in DevTools console while app is running)
window.__mswWorker.use(
  msw.http.post('/tickets/:id/assign', () =>
    msw.HttpResponse.json({ error: 'forced failure' }, { status: 500 })
  )
)
```

Initial seed data (3 pre-loaded tickets) lives at the top of `handlers.ts`.  
Edit it to test specific queue states without clicking through the UI.

---

## 7. Manual Testing Workflows

### Happy path — create, assign, resolve
1. Start dev server (`npm run dev`), open `http://localhost:5173`
2. Fill in **Title**, **Description**, select **Priority**, click **Create Ticket**
3. Toast: "Ticket created successfully!"  New card appears in the list
4. Click **Assign** on a card (or **Assign Next** in the header)
5. Toast: "Ticket assigned successfully!" — card status becomes **Assigned**
6. Click **Resolve** on the assigned card
7. Toast: "Ticket resolved successfully!" — card status becomes **Resolved**

### Status filter
- Click **Open / Assigned / Resolved / All** tabs in the filter bar
- Confirm counts in the badges match visible cards

### Error handling (assignment)
- The assign endpoint fails ~10% of the time
- On failure a red Toast appears: "Assignment failed. Please try again."
- Click the dismiss X or wait 5 s — Toast clears automatically

### Forced-error testing
1. Open `src/mocks/handlers.ts`
2. Change `const shouldFail = () => Math.random() < 0.1` to `const shouldFail = () => true`
3. Hot-reload reloads the page; now every assign attempt shows the error Toast

---

## 8. CI

`.github/workflows/deploy.yml` runs on every push to `main`:
1. `npm ci`
2. `npm run build`
3. Deploys `dist/` to GitHub Pages at `https://ejtx16.github.io/mini-support-queue/`

The CI workflow does **not** run `npm test` or `npm run lint`. Run those locally  
or add them to the workflow if you want gate-kept PRs.

---

## 9. Updating This Skill

Whenever you discover a new trick, runbook step, or useful override, add it here  
following the existing section structure:

- **New environment steps** → Section 1 (First-Time Setup) or Section 2 (Running the App)
- **New test patterns or test files** → Section 4 (Automated Tests)
- **New mock overrides or seed data tricks** → Section 6 (Mock API Behavior)
- **New manual test flows** → Section 7 (Manual Testing Workflows)
- **CI changes** → Section 8

Commit updates to this file on the feature branch that introduced the change  
so the skill stays in sync with the code.
