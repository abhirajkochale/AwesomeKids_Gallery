# Cost and usage requirements

The dedicated AI server budget is ₹0/month. Use the developer's laptop for processing and target verified applicable Workers, Supabase and Resend free allowances. R2 Standard storage and its operations are the expected usage-based expense. Avoid paid compute, GPUs, recognition APIs, streaming platforms, database upgrades and recurring paid services without approval. Google Drive may serve as an independent manual originals backup. A Drive API integration is outside scope.

## Proposed model and controls

- Estimate monthly storage by cohort and media type. Count retained originals, optimized variants, thumbnails, posters, staged objects, incomplete multipart uploads and previous revisions. Estimate R2 operations separately for part uploads, completions, metadata, ranges, downloads and cleanup. Compare Workers requests/CPU, Supabase connections/queries and Resend OTP demand against verified account limits.
- Benchmark average and high-percentile bytes and processing time against representative test samples before setting upload limits, retention and concurrency. Include an event-day burst case and multi-year retention estimate. Measure current usage and report it to administrators.
- Apply server-side size limits and temp retention, abort abandoned uploads, reconcile orphan files, cap retries and throttle abuse. Set alert thresholds with an owner response plan. Budget alerts may arrive after spending occurs.
- At quota exhaustion, back off or pause affected workloads and surface actionable errors. Keep the application within approved services until an owner approves a change.

Verify pricing and quota details before dependency/provider selection where relevant, and again before deployment. Record account plan, region, billing currency/taxes where applicable and date checked. Phase 0 selected no price figures or plan assumptions. [R2 pricing](https://developers.cloudflare.com/r2/pricing/) · [Workers limits](https://developers.cloudflare.com/workers/platform/limits/) · [Supabase pricing](https://supabase.com/pricing) · [Resend pricing](https://resend.com/pricing)
