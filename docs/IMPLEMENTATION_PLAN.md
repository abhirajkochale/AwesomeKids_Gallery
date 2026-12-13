# Implementation plan

The phases below are the agreed sequence. Each acceptance gate is in addition to applicable [quality checks](TESTING_PLAN.md), security review and progress updates.

| Phase | Deliverable and acceptance gate |
| --- | --- |
| 0. Initialization | Inspect repo and tools, compile requirements, proposals and ADRs, and document infrastructure and blockers. Verify documentation and Git scope. |
| 1. Integration audit | Read-only source audit with paths and deployment evidence for auth, OAuth, Resend, migrations and tests. Produce the minimum integration contract and compatibility decision. Escalate any required changes for owner approval. |
| 2. Foundation | npm workspaces, React/TypeScript and Hono shells, shared validation, environment separation, CI and design tokens. Verify reproducible setup, checks and build after selecting compatible dependency versions. |
| 3. Database | Exact versioned local SQL, synthetic data, constraints, indexing, grants and RLS. Prove clean migration reproducibility and actual authorization boundaries. |
| 4. Authentication | Parent eligibility and OTP, Gallery session, scoped student access and admin sign-in. Verify failure, concurrency, cross-identity and revocation cases. |
| 5. R2 | Private development bucket, upload limits and multipart recovery, metadata, authorized range/download delivery, storage accounting and cleanup. Verify representative dev upload, playback and withdrawal. |
| 6. Processor | Local Python worker, photos and videos, retries, launcher, crash recovery and benchmarks. Verify idempotency and CPU fallback. |
| 7. Admin | Event, upload, processing, association/moment review and publication workflows. Verify staff role boundaries and withdrawal. |
| 8. Public gallery | Home, albums, filters, grids, photo viewer, playback and downloads. Verify keyboard, mobile and public visibility. |
| 9. Find My Child | Verified parent workflow, child selection, filters and reviewed media/moments. Verify multiple students, no cross-parent access and historical retrieval. |
| 10. Readiness | Pass unit, database, integration, browser and processor checks. Validate privacy, authorization, mobile, performance, recovery, accuracy, infrastructure quotas and costs. |
| 11. Controlled production | Owner approval, migrations, secrets, Worker and R2, DNS, smoke tests and portal regression checks. Document and verify practical rollback. |
| 12. Maintenance | Monitor health, repair confirmed issues and maintain dependencies. Independently approve any future exploratory AI work. |

The Phase 0 scope ends with the documented baseline. [Current progress](PROGRESS.md)
