# Wayfar — Requirements
Status: approved scope baseline; acceptance checks below are proposed and untested. Initial audience: college students travelling solo or in groups. Later audiences: employees and families. Problem: fragmented travel research, uncertain costs and coordination across friends. Goal: a personalised, editable, budget-aware plan in one workspace. Initial coverage: approximately 10–15 Indian destinations; exact catalogue pending. Guests explore; login required to create/save/edit/collaborate. External booking only.

## Actors
Guest, registered user, trip owner, editor, contributor, viewer, platform admin, external provider. Trip roles are resource-specific, not account types. Owner alone manages invitations, roles, approvals and deletion. Editor edits allowed itinerary fields; contributor suggests; viewer reads. Admin access is scoped to moderation, not blanket private-trip access.

## Functional requirements
Must = release-critical; Should = planned if time permits; Could = optional. Actor column is a broad grouping; business rules override it.

| ID | Requirement | Actor | Priority | Acceptance check |
|---|---|---|---|---|
| FR-01 | Register | Registered user | Must | A valid registration creates an account; duplicate or invalid input is rejected. |
| FR-02 | Login | Registered user | Must | Valid credentials establish a session; invalid credentials do not. |
| FR-03 | Logout | Registered user | Must | The current session is invalidated and protected requests fail. |
| FR-04 | Recover access | Registered user | Must | A valid expiring single-use recovery token permits reset; invalid tokens fail. |
| FR-05 | Manage profile | Registered user | Should | Authenticated users can update their own allowed fields only. |
| FR-06 | Guest exploration | Guest / user | Must | Guests can browse public travel information without registering; protected actions require login. |
| FR-07 | Browse destinations | Guest / user | Must | Return supported catalogue entries with pagination. |
| FR-08 | Search destinations | Guest / user | Must | Matching destinations are returned; no matches produce an empty result. |
| FR-09 | Filter destinations | Guest / user | Must | Results satisfy selected supported filters. |
| FR-10 | Destination details | Guest / user | Must | Show available description, source and travel information; unknown IDs return not found. |
| FR-11 | Recommended destinations | Guest / user | Must | Rank supported destinations against supplied preferences and explain estimates. |
| FR-12 | Bookmark destinations | Registered user | Could | Users can save and remove their own bookmarks without duplicates. |
| FR-13 | Discover accommodation | Guest / user | Must | Return available catalogue or provider options for the destination. |
| FR-14 | Compare accommodation | Guest / user | Must | Compare selected options on consistent price basis and available attributes. |
| FR-15 | Discover transport | Guest / user | Must | Return options for the requested origin and destination, or explain missing coverage. |
| FR-16 | Compare transport | Guest / user | Must | Show comparable estimated cost and duration with source and assumptions. |
| FR-17 | Recommend food | Guest / user | Must | Return relevant food options and disclose missing data. |
| FR-18 | Recommend activities | Guest / user | Must | Return relevant activities with available duration and cost information. |
| FR-19 | External booking links | Guest / user | Must | Open valid external provider links; no booking or payment occurs in Wayfar. |
| FR-20 | Sources and price status | Guest / user | Must | Each price shows source, estimate/verified status and observation date where available. |
| FR-21 | Create trip | Owner / authorised member | Must | Authenticated user supplies valid dates, origin, destination, traveller count and preferences; becomes owner. |
| FR-22 | Automatic itinerary | Owner / authorised member | Must | Generate an editable plan from supported options; fallback works when AI is unavailable. |
| FR-23 | Manual itinerary | Owner / authorised member | Must | User can create a trip plan without invoking AI. |
| FR-24 | Organise by day | Owner / authorised member | Must | Items are grouped and ordered within valid trip dates. |
| FR-25 | Modify items | Owner / authorised member | Must | Authorised users can add, remove or replace items; invalid or stale updates fail. |
| FR-26 | Modify dates/preferences | Owner / authorised member | Must | Valid changes persist; incompatible existing items are flagged for review. |
| FR-27 | Save trip | Owner / authorised member | Must | A valid draft can be persisted without duplicate creation on retry. |
| FR-28 | View saved trips | Owner / authorised member | Must | Return only trips owned by or shared with the authenticated user. |
| FR-29 | Edit saved trip | Owner / authorised member | Must | Authorised changes persist and unauthorised changes fail. |
| FR-30 | Delete owned trip | Owner / authorised member | Must | Only owner can delete; dependent records follow defined deletion policy. |
| FR-31 | Set budget | Owner / authorised member | Must | Accept a nonnegative INR budget with valid precision. |
| FR-32 | Category expenses | Owner / authorised member | Must | Show estimates grouped by category without double counting. |
| FR-33 | Total estimate | Owner / authorised member | Must | Sum canonical estimated expense records accurately. |
| FR-34 | Per traveller estimate | Owner / authorised member | Must | Divide group total by positive traveller count with defined rounding. |
| FR-35 | Remaining budget | Owner / authorised member | Must | Return budget minus total estimate. |
| FR-36 | Budget warnings | Owner / authorised member | Must | Warn when total exceeds budget without blocking save. |
| FR-37 | Cheaper alternatives | Owner / authorised member | Must | Return supported lower-cost comparable options or indicate none available. |
| FR-38 | Recalculate expenses | Owner / authorised member | Must | Item changes update derived totals consistently in the same logical operation. |
| FR-39 | Actual expenses | Owner / authorised member | Should | Authorised users can record actual expenses separately from estimates. |
| FR-40 | Invite collaborators | Owner / authorised member | Should | Owner can issue scoped expiring invitations; invalid invitations fail. |
| FR-41 | Assign permissions | Owner / authorised member | Should | Owner assigns editor, contributor or viewer access; no second owner. |
| FR-42 | Authorised trip view | Owner / authorised member | Should | Only owner and authorised members can view private trip details. |
| FR-43 | Editor modifications | Owner / authorised member | Should | Editor can modify allowed itinerary fields but not membership or ownership. |
| FR-44 | Contributor suggestions | Owner / authorised member | Should | Contributor creates pending suggestions without changing itinerary. |
| FR-45 | Approve/reject suggestions | Owner / authorised member | Should | Only owner can decide pending suggestions; stale approvals fail. |
| FR-46 | Apply approved suggestions | Owner / authorised member | Should | Apply validated changes and budget updates atomically; prevent duplicate application. |
| FR-47 | Modify permissions | Owner / authorised member | Should | Owner can change member roles; subsequent requests enforce new permissions. |
| FR-48 | Remove collaborators | Owner / authorised member | Should | Owner can revoke membership and subsequent access is denied. |
| FR-49 | Controlled access links | Owner / authorised member | Should | Scoped expiring invitation links require authentication and valid acceptance; no public private-trip access. |
| FR-50 | Manage users | Admin | Should | Admin can perform defined account moderation actions with audit records. |
| FR-51 | Add curated destinations | Admin | Should | Admin can create validated catalogue entries. |
| FR-52 | Edit/remove destinations | Admin | Should | Admin can update or retire entries without corrupting saved trips. |
| FR-53 | Manage recommendations | Admin | Should | Admin can maintain curated travel options and source metadata. |
| FR-54 | Review reports | Admin | Should | Admin can review and resolve submitted accuracy reports. |
| FR-55 | Basic statistics | Admin | Should | Admin can view aggregate counts without unnecessary personal data. |
| FR-56 | Report inaccurate information | Registered user | Should | Authenticated user can submit a report tied to a supported catalogue item. |

## Non-functional requirements
All targets are unverified; measurement details are proposed.

| ID | Area | Target | Verification |
|---|---|---|---|
| NFR-01 | Capacity | 1,000 registered users | Seed representative data and exercise core queries. |
| NFR-02 | Concurrency | 50 concurrent users | Run representative load test; record errors and latency. |
| NFR-03 | API latency | Ordinary API target 2 seconds | Measure warm requests; report cold starts separately and against target. |
| NFR-04 | Generation latency | 30 seconds target | Measure end-to-end generation including fallback. |
| NFR-05 | Responsive UI | Mobile and desktop | Check critical flows at mobile and desktop widths. |
| NFR-06 | Passwords | Secure library hashing if password auth | Verify configuration and no plaintext storage. |
| NFR-07 | Authorisation | Backend role and trip checks | Test every role and cross-trip access denial. |
| NFR-08 | Secrets | Outside source code | Scan repository and client bundle. |
| NFR-09 | Validation | Validate and sanitise inputs | Test malformed and unexpected inputs. |
| NFR-10 | Rate limiting | Protect sensitive and expensive endpoints | Exercise configured limits and 429 responses. |
| NFR-11 | Privacy | Private trips and minimal data | Test access and review collected fields. |
| NFR-12 | Resilience | Graceful provider failures | Simulate timeouts and unavailable providers. |
| NFR-13 | Integrity | Consistent transactional writes | Test rollback, stale writes and duplicates. |
| NFR-14 | Maintainability | Modular code | Review module boundaries and dependencies. |
| NFR-15 | Extensibility | Replaceable providers and modules | Demonstrate adapter substitution in tests. |
| NFR-16 | Cost | ₹0 monthly infrastructure/API budget | Review quotas, billing settings and usage before deployment. |
| NFR-17 | Usability | Clear critical workflows | Run representative student usability sessions. |
| NFR-18 | Accessibility | Accessible critical workflows | Keyboard, labels, contrast and automated checks. |
| NFR-19 | Testing | Critical workflows covered | Run CI unit, integration and selected E2E tests. |
| NFR-20 | Logging | No secrets or sensitive payloads | Inspect logs for redaction and correlation IDs. |
| NFR-21 | Documentation | Maintain current project docs | Review docs with each requirement change. |

## Business rules
- BR-01: Guests explore only; protected actions require login.
- BR-02: Exactly one owner per trip.
- BR-03: Only owner deletes trip.
- BR-04: Only owner manages membership and permissions.
- BR-05: Contributors cannot directly edit itinerary.
- BR-06: Owner approval required to apply suggestions.
- BR-07: Rejection leaves itinerary unchanged.
- BR-08: Recalculate estimates on relevant changes.
- BR-09: Distinguish estimates from verified observations; no live price promise.
- BR-10: Over-budget warning does not block saving.
- BR-11: External bookings only; no payment handling.
- BR-12: Private trips require explicit access.
- BR-13: External failure must not corrupt data.
- BR-14: Admin actions require explicit platform privileges.
- BR-15: No secrets in client code.

## Out of scope
Direct bookings/payments, savings, expense splitting/settlement, community, travel companions, messaging, experience sharing, international coverage and real-time co-editing. Safety is a user concern, not a verified safety-rating feature; do not promise safety. Revenue model and demand validation remain open.
