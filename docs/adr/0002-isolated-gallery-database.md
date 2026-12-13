# ADR 0002 — Isolated Gallery schema in existing Supabase

**Status** — Agreed.

**Context.** The existing PostgreSQL project is the source of parent and enrollment records, including historical admissions. It also contains sensitive production data.

**Decision.** Use a dedicated Gallery schema with version-controlled migrations, least-privilege backend access and RLS. Limit source reads to the identity and approved academic data needed for eligibility. Use stable UUIDs.

**Consequences.** Confirm Workers connectivity and effective grants in an isolated environment before migrations. Require a separately reviewed and explicitly approved minimal integration change wherever production access requires one. A separate Supabase project or D1 requires approval. [Schema proposal](../DATABASE_SCHEMA.md)
