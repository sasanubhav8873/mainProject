# Roadmap
One developer, one-month target from foundation approval; estimates not commitments. Prioritise Must requirements, reduce Should scope if blocked.

| Phase | Target | Deliverables / exit criteria |
|---|---|---|
| Foundation | Days 1–3 | Inspect repo, verify dependencies/hosting, approve setup; workspace builds, lint/typecheck and CI baseline; no business features in foundation-only task |
| Identity + discovery | Days 4–9 | FR-01–04, 06–11, 13–20; auth/recovery, seeded catalogue, search and comparisons, sources; test guest/protected access |
| Core planner + budget | Days 10–19 | FR-21–38; manual and rule-based generation, persistence, editing, accurate costs, fallback; critical integration and E2E tests |
| Collaboration / secondary | Days 20–25 | FR-40–49 if feasible; role checks, atomic suggestions, stale conflicts; FR-05,39,50–56 only as capacity allows |
| Release validation | Days 26–30 | Accessibility, failure tests, load/latency checks, deploy non-commercial test MVP if approved, student feedback, docs |

FR-12 optional. AI enhancement after rule-based planner works and provider verified. Admin and actual expenses can be deferred; catalogue seed tooling is needed regardless. Do not silently downgrade Must scope: raise tradeoff for approval. Live inventory, direct booking, payments, community, savings and international expansion are future work. Revenue requires separate validation and commercial hosting review.

## Release gates
Core acceptance checks pass; private data access tests pass; no exposed secrets; estimates labelled; fallback works; deployment and cost limits verified; measured NFR gaps explicitly accepted before release. Collect student feedback and validate willingness to use/pay before scaling.
