# Cloud Agent Starter Skill: Mini Support Queue

Use this skill when a Cloud agent needs to run, debug, or test this repository quickly.

## 1) Fast boot checklist (do this first)

1. Install deps:
   - `npm install`
2. Ensure MSW worker exists (required by app startup):
   - `npx msw init public/ --save`
3. Start app:
   - `npm run dev -- --host 0.0.0.0 --port 5173`
4. Open `http://127.0.0.1:5173` in browser.

### Login / auth reality for this codebase

- There is no interactive login flow.
- Assignment uses a hardcoded agent id (`agent-1`) from product requirements and service calls.
- If you are debugging "login" issues in this repo, focus on ticket data/state, not auth providers.

### Feature flags reality for this codebase

- There is no feature flag framework wired in.
- Mock behavior is controlled in `src/mocks/handlers.ts` (for example assignment failure rate).
- Treat handler constants and helper functions as the temporary "flags" during local testing, then revert any test-only edits.

## 2) Codebase area workflows

### A. UI components and page flow (`src/components`, `src/App.tsx`)

Use this when changing form, list, filtering, ticket card actions, or loading/error UX.

**Run**
- `npm run dev -- --host 0.0.0.0 --port 5173`

**Concrete manual workflow**
1. Create one VIP ticket and one Regular ticket from the form.
2. Verify both appear in list and ordering stays VIP-first.
3. Switch filter: `All -> Open -> Assigned -> Resolved`.
4. Click **Assign Next** and confirm first eligible Open ticket is assigned.
5. Click **Resolve** on an assigned ticket and confirm status transition to Resolved.

**High-signal checks**
- Buttons disable while actions are in progress.
- Toast/banner appears when assignment fails.
- Empty-state text appears when filter has no tickets.

### B. Hook and queue logic (`src/hooks/useTickets.ts`)

Use this when changing reducer/actions/sorting or "Assign Next" behavior.

**Run targeted tests**
- `npm test -- --run ticketOrdering`

**Concrete workflow**
1. Run tests before edits (baseline).
2. Implement hook/reducer change.
3. Re-run `npm test -- --run ticketOrdering`.
4. Sanity-check in UI by creating mixed VIP/Regular tickets and clicking **Assign Next**.

**What success looks like**
- VIP tickets are always considered before Regular.
- FIFO order is preserved inside each priority bucket.
- `Assign Next` skips non-Open tickets.

### C. Mock API + service layer (`src/mocks`, `src/services`)

Use this when changing API contract, delays, errors, or request/response mapping.

**Run**
- `npm run dev -- --host 0.0.0.0 --port 5173`

**Concrete workflow**
1. Load app and confirm initial tickets are returned.
2. Create a ticket and confirm new item appears without reload.
3. Assign/resolve a ticket and confirm status + assignee updates.
4. Exercise failure path:
   - Natural path: repeat assignment until 10% failure triggers.
   - Deterministic path (faster): temporarily set `shouldFail` to always return `true`, verify error handling, then revert.

**MSW gotchas**
- App startup depends on `public/mockServiceWorker.js`.
- If mocks look stale, hard-refresh the page.
- On unknown requests, behavior is `onUnhandledRequest: 'bypass'` (real network call may happen).

### D. Quality gates (`src/**` + config)

Use for any branch before opening/updating PR.

**Run**
- `npm run lint`
- `npm test -- --run ticketOrdering`
- `npm run build`

If one command is too slow for quick iteration, keep targeted checks during development and run all three before final handoff.

## 3) Common Cloud-agent execution patterns

- Prefer targeted tests over full suites while iterating (`npm test -- --run ticketOrdering`).
- Keep one dev server terminal/session alive and run tests in another.
- For UI changes, record a short demo video after the app is already on the relevant page.
- Never commit temporary mock edits used only to force failure paths.

## 4) How to update this skill when new runbook knowledge appears

When you discover a useful testing trick or setup fix, update this file in the same PR (or immediately after) using this template:

- **Context:** which area (`UI`, `hooks`, `mocks/services`, `quality gates`)
- **Trigger:** what symptom tells an agent to use the trick
- **Steps:** exact commands/click path
- **Expected result:** what "fixed/working" looks like
- **Cleanup:** what to revert (if any)

Keep additions short and operational. If a step is not reproducible by another agent in one pass, refine it before documenting.
