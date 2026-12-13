# Awesome Kids Gallery agent instructions

- Inspect the checkout and read [requirements](docs/REQUIREMENTS.md), [architecture decisions](docs/adr/README.md), and [progress](docs/PROGRESS.md) before editing. Work within the assigned phase and preserve the locked Version 1.0 scope.
- Use the existing Git repository. Preserve its remote and unrelated files. Obtain approval for destructive operations. Push or deploy only when instructed.
- One coding agent edits a file at a time. Coordinate Codex and Antigravity work and prefer independent review after implementation.
- Use the agreed modular monolith and target layout. Keep changes small, typed and maintainable. Reuse existing logic, verify official API documentation and tool compatibility before integrating, and lock resolved dependencies.
- Keep environment credentials and media isolated. Use fictional identities and non-sensitive test media. Exclude production identities, documents, media, secrets and sensitive logs from development and Git.
- Keep raw production audits, nonpublic deployment identifiers and security findings in access-controlled records. Include only integration requirements and approved summaries in the repository.
- Access only approved source data via least-privilege backend operations. Treat publication, consent, parent access, and admin privileges as independent checks. Follow the [security requirements](docs/SECURITY.md).
- Obtain explicit approval for production migrations, auth settings, storage permissions, deployment and paid resources. Keep Awesome Parents operational. Follow the approved data boundary during read-only audits.
- Record significant decisions as ADRs and obtain owner approval for changes to the agreed architecture. Report blockers with evidence, options and a recommended resolution.
- Run applicable quality gates and record actual outcomes, risks and pending work in [PROGRESS.md](docs/PROGRESS.md) after each phase.
