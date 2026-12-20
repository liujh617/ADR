# ADR enhancement roadmap

Independent fork of [uber/ADR](https://github.com/uber/ADR), focused on upstream-compatible endpoint security contributions. All items are proposals, not shipped capabilities.

| Phase | Scope | Exit criteria |
|---|---|---|
| 1 | Windows Discovery baseline, package enumeration, application identity | Reproducible Windows fixtures, negative tests, no regressions, small upstream-ready PR |
| 2 | OpenCode, Trae, Qoder and custom agent discovery | Evidence-backed identities, version/platform matrix, no name-only confirmation |
| 3 | Sensor session adapters and incremental collection | Synthetic fixtures, deduplication, privacy controls |
| 4 | Runtime telemetry research (ETW/eBPF) | Measured prototype, explicit attribution limits |
| 5 | Detection and enterprise integration | Validated rules and documented response boundaries |

Success measures: accepted upstream contributions, reproducible test coverage, documented limitations, useful technical articles. No promised acceptance or release dates.
