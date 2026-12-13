# Architecture

## Agreed baseline

| Component | Responsibility and stack |
| --- | --- |
| Web | React with strict TypeScript, Vite, Tailwind CSS, shadcn/ui, Lucide, React Router, TanStack Query, Zod and React Hook Form where needed |
| Worker | Hono with strict TypeScript, Workers Static Assets, same-origin /api. The Worker enforces database, identity, session and media authorization. |
| Database | Existing Awesome Parents Supabase PostgreSQL with an isolated Gallery schema, scoped integration, version-controlled SQL and RLS as defense in depth |
| Identity and email | Existing eligible Supabase identities with backend-mediated OTP conditional on compatibility, Resend delivery, independent Gallery sessions and explicit admin authorization |
| Storage | Dedicated private R2 Standard buckets for development and production, direct constrained uploads and controlled delivery |
| Processing | Local Python 3.12 or compatible supported version, Pillow, FFmpeg, FFprobe, optional Pillow-HEIF and pytest |
| Quality | npm workspaces, ESLint, Prettier, Vitest, Playwright, pgTAP, pytest and GitHub Actions |

One Worker deployment serves the website and API. The local media worker uses a restricted API credential for queued processing. Approved media playback and parent collection retrieval depend on the deployed services, with the laptop required only for processing. Keep auth, database and storage access behind explicit service boundaries within the modular monolith. Redis, Kubernetes, paid queues and live AI are outside this design.

## Proposed request boundaries

1. The browser calls the same-origin Worker using a Gallery cookie for protected requests. Responses project only fields appropriate for the caller.
2. The Worker checks Supabase identity during sign-in and uses a dedicated least-privilege database identity for Gallery and source queries. The Workers-compatible connection path and role grants require validation.
3. Admin clients and the local processor receive short-lived upload permissions for a single authorized operation. The Worker manages multipart state and checks completion. Delivery goes through an authorization-aware Worker endpoint.
4. Postgres stores metadata, associations, consent, jobs and audit events. R2 stores media files. The streaming and publication checks continue to work with the processor offline.

## Target repository

- apps/web, apps/api and packages/shared hold typed application code and shared validation contracts.
- workers/media-processor holds Python source, tests and pyproject.toml.
- supabase/migrations and supabase/tests hold SQL and database tests. tests/e2e holds browser tests.
- .github/workflows, package.json, lockfiles, .env.example and wrangler.jsonc arrive when executable configuration exists.
- docs and docs/adr hold canonical requirements and decisions. research/ai-evaluation is reserved for separately authorized work on consenting adult or synthetic media.

See [decisions](adr/README.md), [database proposal](DATABASE_SCHEMA.md), [API proposal](API_CONTRACTS.md), and [deployment roadmap](DEPLOYMENT.md).
