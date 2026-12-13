# ADR 0004 — Private R2 and local media processing

**Status** — Agreed.

**Context.** Large event uploads need efficient storage and optimization. Published content must serve independently of workstation availability, within school cost limits.

**Decision.** Use the separate private R2 Standard buckets. Keep access controlled through the Worker and use a restricted local Python/Pillow/FFmpeg processor for queued processing. Support resumable uploads, leases, retries and browser range delivery.

**Consequences.** Publishing new files depends on processor availability. Established gallery traffic continues independently. Verify R2 settings, recovery, device compatibility and representative processing profiles before production. [Processing proposal](../MEDIA_PROCESSING.md)
