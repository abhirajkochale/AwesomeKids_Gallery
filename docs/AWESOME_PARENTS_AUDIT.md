# Awesome Parents integration audit

## Repository summary of the supplied read-only audit

The owner supplied a read-only metadata audit of the existing Awesome Parents Supabase project. Keep the original audit and configuration evidence in access-controlled school records.

The integration is scoped to verified identity, student ownership, approved admissions and academic-year information.

| Source area | Information relevant to the Gallery design |
| --- | --- |
| Identity and role | Use a stable authenticated UUID and verified account email for verification. Check current account eligibility and parent role. Gallery staff authorization is independent. |
| Student | Use stable student and parent identifiers to verify ownership. Use the display name only within authorized selection and staff review. |
| Admission | Match student, parent and academic year through the approved admission. Preserve nullable historical class and batch values. |
| Academic year | Use a stable year identifier and an approved display label for filtering and historical collections. |

Confirm effective authorization with isolated end-to-end tests. Keep existing portal storage and functions outside Gallery runtime and deployment. Leave real student records, admission documents, medical information and photographs outside the integration audit and development work.

## Phase 1 read-only checklist

- Identify the owner-designated Awesome Parents checkout and record its branch and commit. Inspect auth call sites and tests, Google OAuth flow, redirects, account linking, session persistence, token refresh and logout. Cite source paths and distinguish code from deployed configuration.
- Verify the actual email provider and template settings through authorized read-only evidence. Determine whether Resend uses SMTP or HTTP, which sender domain is configured, and what quota remains. Record results without collecting secret values or real identity data.
- Inspect source migrations, RLS tests and Edge Function authorization logic without invoking functions. Record test coverage and unresolved differences from the supplied audit.
- Specify exact allowlisted fields, ownership predicates for both source relationships, handling for legacy nulls and conflicting relationships, and connection/grant options. Use auth identity email for OTP and exclude parent contact emails from the identity contract.
- Confirm whether email OTP can re-use existing verified identities, including eligible OAuth-linked accounts, without account creation, unsafe linking or affecting portal sessions. If compatibility cannot be established, document the evidence and approval needed before enabling auth. Use synthetic tests outside production and require separate approval for production sign-in or any change.
