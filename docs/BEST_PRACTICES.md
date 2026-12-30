# Engineering best practices
## Code and architecture
Use strict TypeScript; avoid unchecked any; feature modules with clear interfaces; controllers thin, services own rules, repositories own queries. Share public DTOs and Zod schemas, not database models or secrets. Prefer simple functions and dependency injection where useful. Avoid speculative abstractions and empty folders.

## Data and APIs
Validate all input server-side, enforce access per resource, use decimal money and explicit price basis, time zones and source snapshots. Use migrations, never destructive schema resets against shared data. Use atomic conditional version updates and transactions. Paginate lists, avoid N+1 queries, index measured query paths. Return stable safe errors; do not expose stack traces. Define idempotency for retried create/approval operations.

## Security
Use established auth library; verify session cookies, CSRF/origin and CORS. Rate limit login/recovery/generation. Never log tokens, passwords or private trip contents. Use least privilege, environment variables and secret scanning. Validate external/AI output; no untrusted executable content. Check URL schemes and provider allowlists. Respect licenses and privacy; do not send unnecessary personal data to AI.

## UI and accessibility
Use brand palette with tested contrast, responsive layouts, semantic labels, keyboard navigation, visible focus, loading/empty/error states. Label estimates and unavailable data; no misleading booking or safety claims. Preserve drafts on recoverable failures. Avoid relying on colour alone.

## Testing and CI
Unit: budget arithmetic, scoring, validation and permissions. Integration: auth, CRUD, transactional approval, stale version, cross-trip access, provider fallback. Component: forms and budget warnings. E2E: register/login → plan → save → share/approve (when implemented). Test with isolated database and mock providers; never real paid calls by default. CI lint, typecheck, tests and build; measure capacity and latency separately. Report actual results, not assumed coverage.

## Git and documentation
Small requirement-focused branches and changes; review diffs, keep lockfile, avoid secrets/generated junk. No commit/push without user approval. Update requirements/ADRs when approved scope changes and PROGRESS after work. Record known limitations and migration/rollback plan for risky changes.
