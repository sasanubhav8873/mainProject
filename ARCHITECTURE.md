# Architecture
Approved baseline; detailed schema and contracts are proposed, not implemented.

## System context
Browser (React/Vite on Vercel) → HTTPS REST API (Express on Render) → Prisma → PostgreSQL (Neon). Backend provider adapters call permitted travel/AI services. Better Auth manages identity; backend enforces trip permissions. GitHub Actions checks builds and tests. One deployable modular monolith, not microservices.

## Repository
```text
wayfar/
  apps/web/src/{components,features,hooks,layouts,pages,routes,lib,styles}
  apps/api/src/{config,middleware,modules,integrations,lib,utils}
  apps/api/prisma/{schema.prisma,migrations,seed.ts}
  packages/{shared,validation,config}
  docs/
  .github/workflows/
  README.md
  AI_CONTEXT.md
  AGENTS.md
  package.json
  package-lock.json
  .env.example
  .gitignore
```
Use npm workspaces; create folders as needed. Shared packages must not expose server internals. Separate web/API deployment build roots and workspace builds need verification.

## Modules
| Module | Responsibility | FRs |
|---|---|---|
| Auth | Better Auth lifecycle | 01–04 |
| Users | Profiles | 05 |
| Destinations | Public discovery and bookmarks | 06–12 |
| Travel providers | Options, comparisons, sources | 13–20 |
| Trips | Ownership, preferences, persistence | 21,26–30 |
| Itinerary | Generation, daily items | 22–25 |
| Budget | Estimates and actual expenses | 31–39 |
| Collaboration | Invitations, roles, suggestions | 40–49 |
| Admin | Moderation, catalogue, reports | 50–56 |
Controllers handle HTTP; services enforce rules; repositories handle persistence. Use explicit service interfaces and avoid circular dependencies. Admin delegates catalogue writes to owning modules. Authorisation is shared policy logic, not a frontend check.

## Logical data model
- Better Auth: User, Session, Account, Verification (actual fields follow verified adapter requirements).
- Catalogue: Destination, Accommodation, TransportOption, FoodPlace, Activity, Bookmark. Destination has many stay/food/activity options; transport has origin/destination; bookmarks unique per user/destination.
- Trip: one owner User, one initial Destination, dates, origin, travellers, preferences, budget, version. User owns many trips.
- ItineraryDay: belongs to Trip, unique day/date within trip. ItineraryItem: belongs to day; type, title, time, order, source snapshot, estimated cost, validated JSONB metadata. Provider references may be optional; retain historical snapshots.
- Expense: belongs to Trip, category, amount, estimate/actual status, optional item reference. Proposed canonical model: estimate records linked to items are the source of totals, not a second sum of item costs. Actual expenses separate. Define quantity, per-person/group basis, nights and rounding before implementation.
- TripMember: unique trip/user, editor/contributor/viewer; owner stored on Trip. TripInvitation: scoped, expiring, revocable token (store hash). TripSuggestion: target, proposed change, base version, status, decision metadata. Report: reporter, catalogue target, status.

## Integrity rules
DB-01 one owner; DB-02 unique membership; DB-03 valid trip/day; DB-04 valid day/item; DB-05 decimal money; DB-06 valid dates; DB-07 suggestions do not edit directly; DB-08 atomic approval; DB-09 no silent overwrite; DB-10 source/price snapshots; DB-11 type-specific JSONB validation; DB-12 indexes for actual query patterns; DB-13 separate estimates/actuals; DB-14 no double counting; DB-15 consistent timestamps and local travel time zones. Define deletion/retention and indexes before migrations.

## API conventions
Better Auth GET/POST /api/auth/*; business APIs /api/v1. Proposed endpoints:
- GET/PATCH /users/me; GET /destinations and /destinations/:id; GET /destinations/:id/{accommodations,activities,food}; GET /transport-options.
- POST/GET /trips; GET/PATCH/DELETE /trips/:id; POST /trips/:id/generate; GET /trips/:id/itinerary; POST /trips/:id/items; PATCH/DELETE /trips/:id/items/:itemId.
- GET/PATCH /trips/:id/budget; POST /trips/:id/expenses.
- POST /trips/:id/invitations; GET /trips/:id/members; PATCH/DELETE /trips/:id/members/:userId; GET/POST /trips/:id/suggestions; POST /trips/:id/suggestions/:sid/{approve,reject}.
- Remaining admin, bookmark, invitation acceptance and expense endpoints to be specified per FR.
Use 200/201/204 success; 400 malformed, 401 unauthenticated, 403 forbidden (or 404 to conceal private resources), 404 missing, 409 stale/conflict, 422 business validation, 429 rate limit, 500 unexpected, 503 unavailable. Proposed error shape: code, message, optional safe details, requestId. Paginate lists and validate filters.

## Critical flows
Auth: credentials → Better Auth → secure session → backend resource policy. Cross-site cookie viability is unresolved; investigate same-site proxy/custom domain or other supported configuration before implementation.
Generation: validate preferences → retrieve known options → rank/filter → rule-based planner (optional AI organisation) → validate IDs, dates, times and constraints → deterministic costs → editable draft → explicit save. AI must not invent verified prices or write directly to database. Timeouts and fallback within generation budget; no guaranteed SLA.
Budget: item mutation → canonical estimate update → derived total/category/per-person/remaining → warning if exceeded. Save allowed. Use transactions for related writes.
Collaboration: owner invites → authenticated acceptance → role enforcement → contributor submits pending suggestion with base version → owner reviews → atomic conditional version check, apply, recalc, mark approved; rejection leaves plan unchanged. Stale version returns 409. Proposed trip-level version initially; refine granularity if needed. Refetch via TanStack Query; no live co-editing.

## Permissions
Owner: view/edit/delete/invite/remove/change roles/approve/reject. Editor: view and allowed itinerary edits. Contributor: view and suggest. Viewer: view only. Owner/editor may suggest if supported. Budget/preferences/actual-expense permissions beyond itinerary editing need explicit policy before implementation; default deny. Admin moderation is not automatic private-trip access.

## Security and resilience
Secure HttpOnly session cookies, appropriate SameSite and CSRF/origin checks; explicit CORS; server-side access checks on every protected resource; Zod validation; parameterised queries; rate limits; safe rendering; secrets in server environment; structured redacted logs. Provider timeout, bounded retries where safe, permitted caching, curated fallback; unavailable data labelled. Transactions roll back failures. No arbitrary provider URLs or AI-generated executable actions. Preserve unsaved input on recoverable errors where practical. Test cold starts and cross-origin sessions; free tiers may violate latency targets.
