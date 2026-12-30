# AI context — Wayfar
Read AGENTS.md, docs/REQUIREMENTS.md, docs/ARCHITECTURE.md, docs/DECISIONS.md and docs/PROGRESS.md before work. Requirements are the scope authority; decisions are the architecture authority; progress is the implementation evidence. If inconsistent, report the conflict rather than inventing a resolution.

## Product and constraints
Wayfar is a student-first Indian travel planner: discovery, accommodation/transport comparison, food/activity recommendations, personalised or manual itineraries, budget estimates and permission-based collaboration. One developer, one-month MVP target, ₹0 monthly infrastructure/API budget, 1,000 registered users and 50 concurrent target; ordinary APIs 2 seconds and generation 30 seconds, not measured. External bookings only. Initial catalogue 10–15 destinations, exact list pending. No live price or safety guarantee.

## Architecture
npm workspace monorepo; apps/web React/Vite/TS, apps/api Express/TS; packages/shared, validation, config as needed. Modular monolith; PostgreSQL/Prisma, Better Auth, Zod, TanStack Query, versioned REST. Relational core + validated JSONB metadata. Rule-based planner first, optional AI constrained to known options. Optimistic concurrency and atomic approvals. Vercel/Render/Neon/GitHub Actions proposed deployment; free-tier feasibility unresolved.

## Roles
Guest public browse; user creates trips; owner controls deletion, membership and approvals; editor modifies allowed items; contributor suggests; viewer reads; admin moderates catalogue/accounts. Never infer access from frontend state.

## Current state and handoff
Documentation only. No repo inspection, implementation or tests. Next: review docs, inspect repo, verify compatibility and free-tier constraints, propose foundation commands, wait for approval. Work one requirement at a time. On agent handoff report files changed, commands, test results, unresolved risks and next action; never claim unrun tests passed.
