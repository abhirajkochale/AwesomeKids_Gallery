# ADR 0003 — Backend-mediated authentication and Gallery sessions

**Status** — Agreed subject to compatibility validation.

**Context.** Existing parents need passwordless verification while the production portal continues using its own auth flow and sessions.

**Decision.** Use compatible existing Supabase identities and Resend OTP delivery with account creation disabled. Use verified UUIDs to establish an independent revocable Gallery session via a secure cookie. Keep administrator access explicit and review MFA before production.

**Consequences.** Audit actual templates, provider and identity behavior first. Treat inability to satisfy boundaries as an integration blocker for owner review. Production auth changes require explicit approval. [Authentication proposal](../AUTHENTICATION.md)
