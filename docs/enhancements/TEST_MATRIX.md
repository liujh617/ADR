# Test matrix (planned)

| Case | Expected |
|---|---|
| Windows standard npm global package | Evidence-backed package identity if supported |
| Custom npm prefix / spaces / Unicode | Correct bounded enumeration |
| Missing npm or inaccessible directory | Graceful coverage gap, no crash |
| Same-name unrelated executable | No confirmed identity from name alone |
| Malformed package metadata | Safe skip or diagnostic |
| Duplicate installation evidence | Stable deduplicated inventory |
| Linux/macOS existing fixtures | No regression |
| Secret-bearing environment/config | No credential values in output |

Record OS, Python/uv version, commit, fixture, exact command, expected/actual and pass/fail. All cases are unexecuted until evidence is attached.
