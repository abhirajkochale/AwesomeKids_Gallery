# Deployment roadmap

## Owner-reported existing infrastructure

- GitHub repository AwesomeKids_Gallery. Phase 0 verified the local checkout and its origin configuration. GitHub repository contents and deployment integration remain unchecked.
- Two existing Standard R2 buckets, one per environment, and an existing placeholder Worker. Use the owner's access-controlled infrastructure inventory for deployment identifiers.
- Existing Awesome Parents Supabase project, with relevant metadata summarized from the supplied audit. A Gallery D1 database or separate Supabase project requires explicit architecture approval before provisioning. [Audit summary](AWESOME_PARENTS_AUDIT.md)

## Configuration and verification still open

| Area | Required check or action |
| --- | --- |
| R2 | Verify bucket ownership, Standard class, disabled public access, environment separation, upload CORS, scoped upload credentials and lifecycle policy. Verify limits and cleanup with approved test media. |
| Workers | Confirm the existing Worker and preview/dev approach, add the corresponding bucket bindings, configure static assets, narrow secrets, Turnstile and access policy, and prove dev/prod credentials and data stay isolated. |
| Supabase and email | Resolve the integration and config audit, least-privilege connectivity, release migrations, session compatibility, Resend sender/quota and admin MFA. |
| Domain | Verify DNS ownership and current records for gallery.awesomekids.in, configure custom domain and TLS, and keep parent.awesomekids.in and its routes isolated. |
| Operations | Verify billing alerts, usage thresholds, alert ownership, quota behavior, secrets handling and GitHub Actions integration. Keep deployment steps approval-gated. |

## Proposed release and rollback sequence

1. Complete local and isolated development checks. Review migration scope, grants, test evidence, consent procedures, billing and backup/restore options. Obtain explicit approval for the production activities and record release ownership.
2. Capture the existing Worker version, binding references and applicable DNS state. Validate schema recovery with synthetic data. Use backward-compatible migrations with recovery steps defined for each approved change.
3. Apply approved configuration and migrations, install approved production secrets by reference, and deploy one coherent Worker release. Smoke-test approved public and private paths with test identities, controlled downloads/ranges and consent withdrawal. Connect the custom domain through the approved DNS plan.
4. Verify existing Awesome Parents workflows and monitor early errors. In an incident, disable affected Gallery access, restore the prior approved Worker and DNS/binding configuration where applicable, and execute the migration-specific recovery plan under approval. Confirm withdrawal and credential revocations remain effective after any rollback.
