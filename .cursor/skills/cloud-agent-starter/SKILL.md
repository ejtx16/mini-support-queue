# Cloud Agent Starter Skill: Run and Test This Repo

Use this skill when you are a fresh Cloud agent in this repository and need to get productive quickly.

## 1) First 5 minutes (do this every time)

1. Confirm you are in the repo root:
   - `pwd`
   - `ls`
2. Install dependencies:
   - `npm install`
3. Validate the baseline before changes:
   - `npm test -- --run`
   - `npm run build`

If baseline fails before your edits, note the failure in your final report and avoid claiming unrelated fixes.

## 2) Runtime prerequisites and environment assumptions

### Authentication / login

- There is currently no app login flow in this codebase.
- The active support agent is hardcoded as `agent-1` in `src/hooks/useTickets.ts`.
- Do not spend time on auth setup unless a task explicitly introduces auth behavior.

### API and backend dependencies

- The app runs against MSW (Mock Service Worker), not a real backend API.
- Mocking is started in `src/main.tsx` via `enableMocking()`.
- Mock handlers live in `src/mocks/handlers.ts`.

### Feature flags

- There are currently no feature-flag env vars or flag SDK integrations in this repo.
- If a task asks for “flags,” implement a simple env-based boolean (for example with `import.meta.env`) and document default values in README + this skill.

## 3) Start and run the app locally

1. Ensure MSW worker exists (already committed here):
   - `ls public/mockServiceWorker.js`
2. Start dev server:
   - `npm run dev`
3. Open the app on:
   - `http://localhost:5173`

Notes:
- The mock handlers include intentional latency and a 10% assignment failure path to simulate retries/errors.
- This means occasional assignment operations failing is expected behavior, not always a regression.

## 4) Codebase areas and concrete test workflows

Use the narrowest workflow that proves your change.

### A) Queue logic and ticket state (`src/hooks`, `src/types`, `src/__tests__`)

Use when changing ordering, assignment eligibility, reducer actions, or filtering behavior.

Run:
- `npm test -- --run src/__tests__/ticketOrdering.test.ts`
- `npm run build`

Manual spot check (recommended for behavior changes):
1. Run `npm run dev`.
2. Click “Assign Next” repeatedly.
3. Confirm VIP tickets are selected before Regular tickets, with FIFO ordering inside each priority.
4. Confirm “no open tickets” and assignment failure toasts appear when appropriate.

### B) Service/API integration layer (`src/services`, `src/mocks`)

Use when changing fetch calls, request/response shape, error handling, or mock behavior.

Run:
- `npm test -- --run`
- `npm run build`

Manual spot check:
1. Run `npm run dev`.
2. Create a ticket and verify it appears in the list.
3. Assign and resolve a ticket and verify status changes immediately in UI.
4. If you changed handler logic, test both success and error branches.

### C) UI components and app composition (`src/components`, `src/App.tsx`, styles)

Use when changing rendering, layout, button states, form validation, toasts, or loading UI.

Run:
- `npm run build`
- `npm test -- --run` (unless your task is strictly visual CSS-only and tests are unaffected)

Manual spot check:
1. Run `npm run dev`.
2. Exercise Create Ticket form (valid + invalid submissions).
3. Exercise filter tabs (`All/Open/Assigned/Resolved`).
4. Verify loading states and action button disabled behavior.
5. Capture screenshot/video artifacts for non-trivial UI changes.

## 5) Common cloud-agent workflow tips

- Keep test scope tight while iterating; run full suite before final handoff.
- Commit only task-relevant changes.
- If mock behavior randomness blocks validation, rerun the action and explain expected stochastic behavior.
- Prefer deterministic unit tests for logic-heavy changes in `src/hooks`.

## 6) How to keep this skill current

Update this file whenever you discover new runbook knowledge that saves future agents time.

Required update checklist:
1. Add the exact command(s) used.
2. Add where the behavior lives (file or folder).
3. Add expected success/failure output cues.
4. Add caveats (for example, flaky paths, random failures, required seed/setup).
5. Remove obsolete instructions in the same commit.

Keep edits minimal and practical: this is a quick-start runbook, not architecture documentation.
