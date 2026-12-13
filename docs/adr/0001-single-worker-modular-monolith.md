# ADR 0001 — Single Worker deployment and modular monolith

**Status** — Agreed.

**Context.** A small school needs long-lived mobile web access and maintainable operations. The site must work while the processing laptop is offline.

**Decision.** Deploy Workers Static Assets and a same-origin Hono API from a single Worker. Use strict TypeScript and npm workspaces, retaining clear identity, persistence and media boundaries within the application.

**Consequences.** Releases have one website/API deployment and server-enforced access controls. Use isolated development configuration. Select compatible tool versions and prove the build in Phase 2. [Architecture](../ARCHITECTURE.md)
