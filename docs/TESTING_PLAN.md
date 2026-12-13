# Testing plan

Use fictional identities and non-sensitive fixtures. Test through normal entry points with local or isolated development services. Make failure cases and the deployment-specific role configuration reproducible. Use owner-approved test identities for the controlled production smoke test.

| Layer | Required coverage |
| --- | --- |
| Vitest | Typed validation, generic OTP responses, challenge expiry and failed attempts, rate limits, idle and absolute expiry, revocation, CSRF, range math, consent and publication policy, sanitized errors. |
| pgTAP | Migrations and constraints, least-privilege grants and effective RLS, private schema permissions, cross-parent isolation, approved enrollment/year eligibility, same-name students, null legacy fields, association uniqueness, withdrawal and source deletion behavior. |
| Worker/storage integration | Unknown or ineligible email and no account creation, UUID binding, expired or replayed challenges, session scope, teacher denied admin, unauthorized or unpublished delivery denied, private caching, download permission, native player range responses, multipart resume and ownership, consent withdrawal and cleanup. |
| pytest | Image orientation and metadata removal, type/size validation, codec and poster verification, checksum mismatch, lease expiry, interrupted jobs, bounded retries, no duplicate records on replay and CPU fallback. |
| Playwright | Mobile layout, filters and accessible viewer, parent and admin flows, student selection and moments, direct URL denial, unauthorized cross-parent access, upload page reload interrupted flow, consent withdrawal and unpublishing. |
| Accuracy evaluation | Compare exact authorized retrieval with approved synthetic fixtures and separately evaluate reviewed associations against labels. [Evaluation design](MEDIA_PROCESSING.md) |
| Release review | Performance, security and quota reviews. Exercise rollback and regressions for existing portal login and normal authorized use after approved changes. |

Record passed and failed commands and evidence per phase. Run relevant automated tests, lint, strict type checking and build, and update documentation, risks and outstanding issues. Phase 0 uses repository inspection, documentation completeness, links and whitespace checks because there is no executable project yet.
