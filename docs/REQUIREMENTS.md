# Agreed Version 1.0 requirements

## Public galleries

- List published event albums on the homepage. Support academic-year and event filters.
- Provide event pages, photo and video tabs, responsive grids, a keyboard-accessible fullscreen photo viewer, browser-native video playback, and per-item downloads when allowed.
- Allow anonymous browsing only of media explicitly cleared for public publication. Serve optimized media and support video range requests.

## Find My Child

- Verify the registered Awesome Parents email through OTP. Reuse eligible existing identities without separate registration, passwords or permanent access codes.
- Display only children the verified parent is authorized to see. Support multiple children, name search within the authorized list, and direct continuation for a single child.
- Return only approved photos and videos for the selected child. Support event, academic-year and media-type filters and approved video appearance ranges. Preserve historical enrollment context through admission IDs and year IDs.
- Use a secure, expiring, revocable Gallery session. Recheck current identity eligibility, ownership, admission, consent and visibility during protected access.

## Staff tools

- Require strong administrator authentication and explicit Gallery authorization. Evaluate MFA before production.
- Create, edit and delete albums, assign event years, bulk upload photos and videos, and support resumable and multipart upload where appropriate.
- Report processing progress and failures. Retry failed items and review optimized media before publication.
- Support batch and multi-student assignment, review or correction of individual associations, reviewed whole-video associations and multiple timestamp ranges.
- Manage public and private visibility, consent, publication and downloads. Support individual removal or unpublishing, and monitor storage usage.

## Operational requirements

- Serve the public gallery and approved parent collections while the processing laptop is off. Isolate development from production, enforce authorization at the Worker, and keep private R2 files inaccessible outside approved flows.
- Make the experience mobile-first, photography-led, accessible and fast, with clear loading, empty and failure states.
- Use synthetic data and non-sensitive media in development. Apply upload limits, storage monitoring, bounded concurrency, cleanup and metadata stripping. Dedicated AI hosting budget is ₹0/month. [Security](SECURITY.md) and [cost requirements](COST_AND_LIMITS.md)

## Explicit exclusions

Universal photo-based identity search, unrestricted facial recognition, public student search or directories, production biometric indexing, live AI servers, paid AI APIs, native Gallery applications, social features, payments, advanced analytics and unnecessary microservices are outside Version 1.0. Any later automated identification involving children needs separate consent, privacy and legal review, deployment-specific evaluation and human oversight.
