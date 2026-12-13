# Authentication and authorization proposal

## Parent flow

1. Accept registered email and a bot-protection proof through the same-origin Worker. Enforce resend and attempt budgets across challenge replacement, including network and identity-based throttles with privacy-preserving keys. Return a generic accepted response for eligible and ineligible emails. Review timing and errors for enumeration.
2. Use a minimal lookup against verified auth identity, parent role and approved ownership/admission eligibility. Ask Supabase Auth to send a code with shouldCreateUser set to false only after compatibility is verified. Contact addresses from school records cannot establish account identity.
3. Bind verification to a short-lived single-use Gallery challenge and stored expected identity. Reserve attempts atomically, verify the OTP server-side, and compare the authenticated UUID to the eligible candidate. Consume the challenge atomically before creating a Gallery session. Review provider failures, resend races, replay, expiry and verification lockout.
4. Rotate any existing Gallery cookie on sign-in. Issue an opaque token from a platform cryptographic RNG, store its digest server-side, and set a host-only Secure, HttpOnly, SameSite cookie at the application root. Keep provider tokens in the backend sign-in flow. Portal and Gallery session lifecycles require compatibility testing.
5. Resolve the session and current applicable source and Gallery permissions on each protected request. Scope student name search to the result of that lookup. Revoke Gallery sessions on logout and support administrative revocation without signing the user out of the existing portal.

The proposed defaults are a 5-minute challenge/code target where supported, a 60-second resend cooldown, five attempts per challenge and a session maximum of seven days with shorter inactivity expiry. Treat these as Gallery targets, with actual provider configuration verified in Phase 1. Requesting an email OTP and the email content are controlled by the Supabase sign-in flow and templates. [Supabase passwordless sign-in](https://supabase.com/docs/guides/auth/auth-email-passwordless) · [Supabase email templates](https://supabase.com/docs/guides/auth/auth-email-templates)

## Staff and processor

Reuse compatible verified identity for administrators only after reviewing strong authentication, MFA and the source provider's assurance/session behavior. Recheck the Gallery allowlist on each staff operation, use shorter admin session lifetimes, and log security-relevant actions with minimal metadata. Parent and staff sessions are independently scoped. The processing worker uses a separate revocable credential and lease-based object permissions, with no access to parent/student records.

## Approval gate

Phase 1 must verify provider settings, actual template contents, existing sign-in and session behavior, OAuth linking, account creation prevention, Resend configuration and shared email/rate quotas. Resolve TTL, MFA, challenge binding, and session revocation semantics before Phase 4. If shared authentication fails the requirements, report the conflict and options for owner approval. Changes to production SMTP, templates, redirect or OAuth settings require explicit approval.
