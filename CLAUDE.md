# Handover Hub

Small web app that manages the handover of a signed client from Sales to Customer Success. Practice project for the Claude Code in Action course. The full functional spec is in `SPEC.md`: read it before changing business logic.

## Stack (assumed, confirm at scaffolding)

- TypeScript, Next.js (App Router)
- SQLite with a simple ORM (Prisma or better-sqlite3)
- Vitest for unit tests, Playwright for end-to-end tests
- No real authentication: seeded users plus a role switcher

## Commands

Fill these in once the project is scaffolded, and keep them accurate.

- Dev server: `npm run dev`
- Unit tests: `npm test`
- E2E tests: `npm run test:e2e`
- Lint and types: `npm run lint` and `npm run typecheck`

## Domain rules (never break these)

- Roles are Sales, CSM and Admin.
- A HandoverPage has two states: DRAFT then SUBMITTED. There is no way back in v1.
- Auto-ingested fields are read-only for everyone, always.
- After submit: Sales fields are locked and ownership moves to the CSM.
- A CSM must never see a page in DRAFT. Return not found, not forbidden.
- Exactly one HandoverPage per Contract. Creation must be idempotent.
- The SuccessPlanDraft is created at submit, inside one function (`createPlanDraft`) so the creation point can move later.

## Architecture conventions

- Business rules live in `src/domain/`, free of UI and database code. Each rule R1 to R9 in SPEC.md maps to a function with a test.
- API routes and UI call the domain layer. They never re-implement a rule.
- Permissions are checked in one place (`src/domain/permissions.ts`).

## How to work in this repo

1. For any non-trivial change, plan first. Propose the approach and wait for approval before editing files.
2. Write or update the test before the implementation. Name tests after the rule they cover, for example `R6 lock after submit`.
3. Keep changes small. One rule or one screen per change.
4. Run unit tests and lint before saying a task is done.
5. Do not touch `.env` files or anything under `prisma/migrations` without asking.
6. If the spec is ambiguous, ask instead of guessing, and add the answer to the "Open questions" section of `SPEC.md`.

## Style

- Plain, descriptive names. No abbreviations in domain code.
- Prefer small pure functions in the domain layer.
- User-facing text in English.
- Do not use em dashes in text, comments or documentation.

## Memory (use `#` during sessions to add notes here)

- Decisions made during the course exercises go below this line.
