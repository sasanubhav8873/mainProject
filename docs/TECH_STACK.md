# Technology stack
Selections approved; versions and operational feasibility not verified. Do not install until repository inspection and compatibility review.

| Area | Selection | Rationale / tradeoff |
|---|---|---|
| Frontend | React + Vite + TypeScript | Familiar component model and typed contracts; SPA routing setup needed |
| UI | Tailwind CSS + shadcn/ui | Brand control and reusable components; accessibility still needs testing |
| Backend | Node.js + Express + TypeScript | Simple REST modular monolith; explicit middleware needed |
| Data | PostgreSQL + Prisma | Relational constraints, transactions, JSONB; migrations and pooling needed |
| Auth | Better Auth | Established library, own data; email and cross-site sessions unresolved |
| Planning | Rule-based + optional LLM | Predictable costs and fallback; AI provider not selected |
| Travel | Curated + permitted external data | Reliable baseline; maintenance and limited live inventory |
| Server state | TanStack Query | Refetch/invalidation; not real-time |
| Validation | Zod | Shared runtime contracts; server validates independently |
| Tests | Vitest, Supertest, React Testing Library, Playwright | Critical paths first; browser CI resources needed |
| Quality | ESLint, Prettier, TS strict | Consistency and compile checks |
| Workspace | npm workspaces | Shared packages; build/deploy configuration required |
| Hosting | Vercel / Render / Neon | Initial non-commercial testing; quotas, cold starts and commercial terms must be checked |
| CI | GitHub Actions | Automated lint, typecheck, test, build; quotas to verify |

## Verification checklist (pending)
Use official documentation, record date, version, supported Node range, peer dependencies, license, quotas and pricing. Pin compatible versions and lockfile after approval. Check Prisma generation/migrations and pooling; Better Auth Express integration, adapter schema, cookie/origin configuration and recovery email; Tailwind/shadcn Vite compatibility; workspace builds on hosting; CI minutes and browser dependencies. Check free hosting sleep, storage, compute, egress, commercial restrictions and billing controls. Do not enable paid usage automatically.

## Official documentation starting points (not checked in this generation)
- https://vite.dev/guide/ ; https://react.dev/ ; https://tailwindcss.com/docs ; https://ui.shadcn.com/docs
- https://nodejs.org/ ; https://expressjs.com/ ; https://www.prisma.io/docs ; https://www.postgresql.org/docs/ ; https://www.better-auth.com/docs
- https://tanstack.com/query/latest ; https://zod.dev/ ; https://vitest.dev/ ; https://playwright.dev/ ; https://testing-library.com/
- https://vercel.com/docs ; https://render.com/docs/free ; https://neon.com/docs ; https://docs.github.com/actions
- https://operations.osmfoundation.org/policies/tiles/ ; https://open-meteo.com/ ; https://developers.amadeus.com/

## Travel and AI feasibility
Curated catalogue first; proposed destinations Goa, Gokarna, Hampi, Coorg, Chikmagalur, Mysuru, Munnar, Ooty, Puducherry, Kodaikanal, Manali, Rishikesh, Jaipur, Udaipur (not approved individually). Investigate OpenStreetMap/Wikimedia licensing and attribution, Leaflet and compliant tiles, permitted routing and inventory APIs. No scraping or caching against terms. Weather deferred pending commercial terms. Live hotel/transport pricing not promised. Gemini or other LLM only after quota, privacy and terms review; no vector DB or agent framework needed. No provider credentials configured.
