# Development SOP

1. Sync and inspect upstream; record commit, component docs and existing issues/PRs.
2. Reproduce on an authorized test host; use synthetic data and record actual vs expected behavior.
3. Write a scoped requirement with acceptance criteria, exclusions and privacy impact.
4. Design the smallest compatible change and negative tests; review before implementation.
5. Implement on a dedicated feature branch; run documented tests/lint and record results.
6. Review diff, security, privacy, resource bounds and regressions using QUALITY_GATES.md.
7. Prepare an English PR draft with reproduction, rationale, tests and limitations. Obtain owner approval before upstream submission; follow CLA and contribution rules.
8. Record outcome and update backlog. Publish technical notes only with sanitized evidence.
