# Project context

Awesome Kids Preschool serves approximately 250–270 students per academic year in Kamothe, Navi Mumbai, India. Staff capture large photo and video collections at events such as Annual Day, Sports Day, festivals, classroom activities and competitions. The Gallery gives visitors access to school-approved albums and lets verified parents find reviewed appearances of their own children across years.

| Item | Baseline |
| --- | --- |
| Repository | AwesomeKids_Gallery |
| Target domain | gallery.awesomekids.in |
| Existing production services | [Awesome Parents web portal](https://parent.awesomekids.in/) and [Android app](https://play.google.com/store/apps/details?id=com.awesomeparents.app) |
| Responsibility | Project owner coordinates Codex and Antigravity and approves major architecture changes and production actions |
| Operational goal | Maintain the Gallery over multiple academic years without disrupting Awesome Parents |

The Gallery has an independent application and authorization boundary. Its baseline reuses a narrow slice of Awesome Parents identity and enrollment data. Staff-reviewed media associations are the source of truth for Find My Child. [Version 1.0 requirements](REQUIREMENTS.md)

## Evidence conventions

**Agreed** denotes an owner-supplied requirement or decision. **Verified in supplied audit** denotes a finding from the owner's 13 December 2026 read-only Supabase audit. **Owner-reported** applies to cloud infrastructure described in the project directive. **Verified locally** denotes a Phase 0 observation from the local checkout or tool checks. **Proposed** denotes a design for validation in a later phase. See the [audit record](AWESOME_PARENTS_AUDIT.md), [infrastructure inventory](DEPLOYMENT.md), and [local observations](PROGRESS.md).
