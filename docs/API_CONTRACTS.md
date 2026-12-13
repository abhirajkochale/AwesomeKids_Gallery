# API contracts proposal

All routes are relative to /api. Validate requests at the Worker with typed schemas and bounded pagination. Example paths and fields are for review before implementation.

| Method and path | Authorization and proposed contract |
| --- | --- |
| GET /academic-years | Public. List year IDs and display labels available for published albums. |
| GET /events | Public. Filter by yearId and event slug. Return published album summaries with slug, title, year, event date and optional approved cover. |
| GET /events/:slug/media | Public. Filter by kind and cursor. Return approved media descriptors with public IDs, dimensions, poster and app-relative delivery URLs. |
| POST /auth/otp/request | Same-origin and bot-protected. Accept email and bot proof. Return generic 202 and a challenge ID with the same response shape for ineligible identities. |
| POST /auth/otp/verify | Same-origin and rate-limited. Accept challengeId and code. On success set a Gallery cookie. Use generic errors for invalid or expired challenges. |
| GET /session, DELETE /session | Get minimal session state or revoke the current Gallery session. Deletion requires same-origin CSRF protection. |
| GET /me/students | Parent. Optional name query within authorized students. Return stable IDs and display names. |
| GET /me/students/:studentId/media | Parent. Authorize student and admission scope, then filter by yearId, eventId and kind. Return approved item descriptors and reviewed video moment ranges in milliseconds. |
| GET/HEAD /media/:id/:variant | Public, parent or staff as applicable to the requested variant. Recheck policy for each request. Accept an explicit download disposition when authorized. |
| POST /admin/auth/* | Proposed staff sign-in flow after provider compatibility and strong authentication review. |
| POST /admin/events, PATCH/DELETE /admin/events/:id | Admin. Manage event metadata and lifecycle, validating year references and publication prerequisites. |
| POST /admin/uploads, GET /admin/uploads/:id | Admin. Initialize or resume a bounded upload using media metadata and approved parts. Return opaque upload ID, expiry and completed parts. |
| POST /admin/uploads/:id/parts, POST /admin/uploads/:id/complete, DELETE /admin/uploads/:id | Admin. Authorize specific parts, verify completion manifest and object properties, or abort. Completion is idempotent and schedules processing once. |
| GET /admin/processing-jobs, POST /admin/processing-jobs/:id/retry | Admin. Read progress or retry an eligible failure. |
| GET /admin/events/:id/eligible-students | Admin. Search minimal student details scoped to the event year for assignment. |
| PATCH /admin/media/:id, PATCH /admin/media/:id/assignments | Admin. Update publication/visibility/download status or apply validated batch changes and review decisions. |
| POST /admin/media/:id/video-moments, PATCH/DELETE /admin/video-moments/:id | Admin. Manage separately reviewed appearance ranges. |
| POST /admin/consents, PATCH /admin/consents/:id, GET /admin/storage | Admin. Record or withdraw consent and inspect storage totals. |
| POST /processor/jobs/claim, POST /processor/jobs/:id/{heartbeat,complete,fail} | Processor credential and active job lease where applicable. Return scoped staging-read/variant-upload capability and validate the completion manifest before accepting it. |

List responses use items and an opaque nextCursor. Expected errors use a stable code and safe message. Use 401 for a missing authenticated session on protected routes, 404 for inaccessible record IDs where enumeration is possible, 409 for state conflicts and 429 for caller-level throttles. Exclude R2 keys from JSON descriptors, and keep provider tokens, OTPs and protected session tokens out of URLs. Upload capabilities are restricted bearer URLs issued only to authorized callers.

The delivery endpoint proposes 200 for a full authorized stream, 206 for a supported satisfiable byte range and 416 for an unsatisfiable supported range, with correct length and range headers. Define unsupported ranges, validators, buffering limits and HEAD behavior during Phase 5. Avoid shared caching for private media and honor withdrawal and unpublishing on the next request.
