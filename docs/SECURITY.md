# Security and privacy

## Agreed safeguards

| Boundary | Required behavior |
| --- | --- |
| Anonymous browser | Expose only published event metadata and cleared public variants. Keep student directories and searches private. |
| Parent session | Recheck identity, ownership, approved admission for the relevant year, reviewed association, consent and media eligibility. Protect both metadata and byte streams. |
| Administrator | Require separate Gallery authorization, evaluate MFA and keep identifiable source projections limited to staff work. Audit changes to publication, consent and privileges. |
| Worker credentials | Separate environment and role scopes. Keep all production secrets out of browser bundles, repository, fixtures and logs. Use minimal database privileges, parameterized queries and RLS. |
| Private media | Keep R2 origin private. Enforce staging isolation, upload scopes, media validation, per-request authorization, range handling, download permission and withdrawal. |
| Processing | Use synthetic fixtures, bounded decode and upload resources, revocable credentials, metadata stripping, scoped leases and safe temp cleanup. |

## Proposed controls and operational gates

- Use an explicit same-origin policy and check Origin on browser mutations, with a CSRF token or equivalent validated request-bound proof for protected mutations. Combine host-only cookie attributes with server-side guards, session rotation and revocation. Test sibling-domain origin cases. [OWASP CSRF prevention](https://cheatsheetseries.owasp.org/cheatsheets/Cross-Site_Request_Forgery_Prevention_Cheat_Sheet.html)
- Set CSP and appropriate frame, referrer and MIME safeguards. Encode untrusted output, validate inputs and object ownership, scope CORS to intended origins and upload headers, and test IDOR, XSS and SQL injection defenses.
- Rate-limit public abuse, OTP, uploads and range requests. Use server-verified Turnstile or an approved equivalent. Scrub emails, names, OTPs, tokens and signed URLs from observability. Use opaque identifiers and sanitized failure codes where sufficient.
- Record separate authorization for public publication and private student access. Staff withdrawal updates the decision and immediately disables affected future access at the Worker. Unpublish or hide affected items and associations, purge any affected shared cache entries if applicable, retire URLs where applicable, and schedule R2 cleanup according to retention. Recheck with anonymous and authorized sessions. Preserve access-controlled audit evidence.
- Publication procedures must make clear that people can retain copies of media they downloaded while it was public. Document how school staff receive withdrawal and removal requests, who approves publication, and who can restore an item.
- Obtain explicit owner approval for production migrations, authentication changes, permission changes and deployment. Test the authorization boundaries and regression-check existing portal workflows before production release.
