# Database design proposal

Phase 3 must validate exact constraints and migrations against a local PostgreSQL/Supabase environment with synthetic data. Use Gallery UUIDs and validated source UUID references. Preserve nullable legacy values and use admitted-year class and batch for historical displays.

| Entity | Proposed shape and invariants |
| --- | --- |
| gallery.events | Stable UUID, unique slug, source academic-year UUID, title, optional description and date, publication status, cover media, timestamps. Cover must belong to the event and qualify for its visibility. |
| gallery.media | UUID, event ID, media kind, staging reference, processing state, publication state, visibility and download permission. Keep public clearance and private eligibility independent. |
| gallery.media_variants | Media ID, variant kind, internal object key, byte length, checksum, content type and applicable dimensions or duration. Enforce unique current variant per media and kind. Keep old versions inaccessible when retired. |
| gallery.student_media | Media ID, stable source student ID, source admission ID, review status, assignment provenance and assigned/reviewed actor and time. Enforce one association per media and student. Require the admission to refer to that student and the event year. Index approved lookups by student and admission. |
| gallery.video_moments | Association ID, start/end milliseconds, review status and actor. Require a video association, a nonnegative start strictly before end, and an end within processed video duration. Reject exact duplicates and support merge and correction. |
| gallery.processing_jobs | Media ID, processing revision, job state, attempt counter, lease owner/token and expiry, progress, sanitized failure and retry schedule. Enforce one job per media and revision, with atomic lease acquisition and completion. |
| gallery.consents | Permission purpose, scope/subject, evidence reference, decision, actor and effective/revoked time. Model separate public-item clearance and student-specific permission, with explicit precedence and transactionally consistent withdrawal. |
| gallery.admins | Explicit source auth UUID allowlist, active/revoked state and actor/timestamps. A source role alone grants no Gallery privileges. |
| gallery.sessions | Opaque token digest, source auth UUID, session type, expiry, last activity and revoked timestamp. Index token lookup and subject revocation. |
| gallery.audit_logs | Actor reference, action, target UUID, outcome, time and allowlisted metadata. Restrict writes and reads. Retain only evidence needed for operations. |

Evaluate persistence for OTP challenges, upload resumability and distributed rate limits as part of the exact migration design. Favor small records and explicit expiry. Do not write media bytes or base64 into PostgreSQL.

## Proposed integration and revocation

- Accept only the authenticated source UUID on protected calls. Scope the student list and media lookups by matching both student and admission ownership, approved admission, active verified parent identity and applicable consent. Require the matching admission year for the event. Treat conflicting ownership or missing required relationship IDs as ineligible until resolved.
- Use source account email only for scoped OTP eligibility. Project student UUID, display name, approved enrollment UUID and academic year plus historical class/batch metadata only when needed. Keep any email challenge lookup private and database access parameterized.
- Use narrowly granted operations for the Worker. Keep schema private, restrict routine execution to intended roles, and review controlled function ownership, privileges and search paths. Test RLS and grants with actual deployment-equivalent role privileges. Compare Workers-compatible connection options within the cost budget before choosing one.
- A revoked account, admission, ownership link, admin grant, association, consent, or publication blocks subsequent affected access. Recheck source references at request time and define reconciler behavior for source deletion, audit retention and cleanup before migration. Keep only required evidence and eliminate dependent delivery access immediately.
- Unpublish or tombstone metadata before asynchronous object deletion. Reconcile failed object cleanup independently. Enforce transaction boundaries for approval, publication and revocation decisions.
