# Architectural decision records
Accepted baseline as of 2026-12-30; acceptance is not implementation or verification. Revisit through a new ADR when evidence changes.

## ADR-001 — Frontend
- Status: Accepted (baseline).
- Decision: React + Vite + TypeScript.
- Rationale / tradeoff: Simple typed SPA; no SSR requirement established.
- Consequence: implement incrementally and verify relevant compatibility, requirements and tests before claiming completion.

## ADR-002 — UI
- Status: Accepted (baseline).
- Decision: Tailwind + shadcn/ui.
- Rationale / tradeoff: Flexible brand and reusable components.
- Consequence: implement incrementally and verify relevant compatibility, requirements and tests before claiming completion.

## ADR-003 — Backend
- Status: Accepted (baseline).
- Decision: Node.js + Express + TypeScript.
- Rationale / tradeoff: Lower complexity than NestJS; no Python service needed.
- Consequence: implement incrementally and verify relevant compatibility, requirements and tests before claiming completion.

## ADR-004 — Database
- Status: Accepted (baseline).
- Decision: PostgreSQL + Prisma.
- Rationale / tradeoff: Relational integrity and typed access over document-first model.
- Consequence: implement incrementally and verify relevant compatibility, requirements and tests before claiming completion.

## ADR-005 — Auth
- Status: Accepted (baseline).
- Decision: Better Auth.
- Rationale / tradeoff: Avoid custom primitives; retain database control.
- Consequence: implement incrementally and verify relevant compatibility, requirements and tests before claiming completion.

## ADR-006 — Planner
- Status: Accepted (baseline).
- Decision: Hybrid rule-based + optional AI.
- Rationale / tradeoff: Fallback and deterministic validation over LLM-only.
- Consequence: implement incrementally and verify relevant compatibility, requirements and tests before claiming completion.

## ADR-007 — Coverage/data
- Status: Accepted (baseline).
- Decision: Selected Indian destinations; curated + permitted providers.
- Rationale / tradeoff: Avoid unreliable nationwide inventory.
- Consequence: implement incrementally and verify relevant compatibility, requirements and tests before claiming completion.

## ADR-008 — Collaboration
- Status: Accepted (baseline).
- Decision: REST + refetching.
- Rationale / tradeoff: Avoid WebSocket infrastructure initially.
- Consequence: implement incrementally and verify relevant compatibility, requirements and tests before claiming completion.

## ADR-009 — Testing
- Status: Accepted (baseline).
- Decision: Balanced production-oriented stack.
- Rationale / tradeoff: Critical workflows over comprehensive early gates.
- Consequence: implement incrementally and verify relevant compatibility, requirements and tests before claiming completion.

## ADR-010 — Deployment
- Status: Accepted (baseline).
- Decision: Vercel + Render + Neon + GitHub Actions.
- Rationale / tradeoff: Separate deployable apps; free-tier constraints.
- Consequence: implement incrementally and verify relevant compatibility, requirements and tests before claiming completion.

## ADR-011 — Architecture
- Status: Accepted (baseline).
- Decision: Modular monolith.
- Rationale / tradeoff: Business boundaries without distributed complexity.
- Consequence: implement incrementally and verify relevant compatibility, requirements and tests before claiming completion.

## ADR-012 — Repository
- Status: Accepted (baseline).
- Decision: npm workspace monorepo.
- Rationale / tradeoff: Shared contracts and unified docs.
- Consequence: implement incrementally and verify relevant compatibility, requirements and tests before claiming completion.

## ADR-013 — Itinerary storage
- Status: Accepted (baseline).
- Decision: Relational + JSONB.
- Rationale / tradeoff: Structured core and flexible validated metadata.
- Consequence: implement incrementally and verify relevant compatibility, requirements and tests before claiming completion.

## ADR-014 — Concurrency
- Status: Accepted (baseline).
- Decision: Optimistic concurrency control.
- Rationale / tradeoff: Prevent silent overwrites without editing locks.
- Consequence: implement incrementally and verify relevant compatibility, requirements and tests before claiming completion.

## ADR-015 — API
- Status: Accepted (baseline).
- Decision: Versioned REST /api/v1.
- Rationale / tradeoff: Stable business contracts.
- Consequence: implement incrementally and verify relevant compatibility, requirements and tests before claiming completion.

## ADR-016 — Contracts
- Status: Accepted (baseline).
- Decision: Shared TypeScript + Zod.
- Rationale / tradeoff: Reduce drift; server remains authoritative.
- Consequence: implement incrementally and verify relevant compatibility, requirements and tests before claiming completion.

## ADR-017 — Sessions
- Status: Accepted (baseline).
- Decision: Session-based auth + backend authorisation.
- Rationale / tradeoff: Resource-level permissions; cookie setup pending.
- Consequence: implement incrementally and verify relevant compatibility, requirements and tests before claiming completion.

## ADR-018 — Transactions
- Status: Accepted (baseline).
- Decision: Atomic critical operations.
- Rationale / tradeoff: Prevent partial approvals and inconsistent budgets.
- Consequence: implement incrementally and verify relevant compatibility, requirements and tests before claiming completion.

## ADR-019 — Providers
- Status: Accepted (baseline).
- Decision: Adapters, timeouts, graceful fallback.
- Rationale / tradeoff: Isolate provider failures and replace sources.
- Consequence: implement incrementally and verify relevant compatibility, requirements and tests before claiming completion.

## ADR-020 — Errors
- Status: Accepted (baseline).
- Decision: Structured errors and safe logs.
- Rationale / tradeoff: Diagnosability without secret exposure.
- Consequence: implement incrementally and verify relevant compatibility, requirements and tests before claiming completion.

## ADR-021 — Workflow
- Status: Accepted (baseline).
- Decision: Requirement-ID driven incremental development.
- Rationale / tradeoff: Scope control and traceability.
- Consequence: implement incrementally and verify relevant compatibility, requirements and tests before claiming completion.
