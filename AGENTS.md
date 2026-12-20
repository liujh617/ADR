# ADR development instructions (fork)

Scope: personal enhancement branch of uber/ADR. Follow upstream CONTRIBUTING.md and component-specific instructions. Preserve LICENSE, NOTICE, attribution and upstream compatibility. Never claim upstream endorsement.

- Read the relevant implementation and tests before editing. Check upstream issues/PRs for duplicates.
- Document requirements, evidence, scope and acceptance criteria before implementation. Do not expand scope without approval.
- Prefer small independent changes, existing Python conventions and minimal dependencies. Keep main aligned with upstream; use feature branches from a clean upstream baseline for upstream PRs.
- Discovery must be read-only by default: never execute discovered binaries, collect credential values, or upload host data without explicit authorization. Distinguish clues, confirmed identity and unknown coverage. Bound scanning time, file sizes and permissions.
- Add positive, negative and regression tests using synthetic fixtures. Never commit real sessions, secrets, employer data or personal paths. Test Windows and relevant Linux/macOS regressions; report untested platforms explicitly.
- Run component-documented lint/test commands; record exact commands and results. Do not claim tests passed unless executed.
- Review security/privacy, performance and compatibility before PR. Follow upstream PR template and CLA; verify contribution rights. Do not automatically publish upstream issues or PRs.

See docs/enhancements/SOP.md and QUALITY_GATES.md for workflow.
