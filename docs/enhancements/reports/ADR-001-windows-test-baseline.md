# ADR-001 Windows test baseline

User-reported results from an authorized Windows host, E:\code\ADR\Discovery. uv 0.14.0 installed via Python 3.11 pip. Exact local commit and Windows build not yet recorded.

| Command | Run 1 | Run 2 |
|---|---|---|
| uv sync --extra dev | success, 8 dependencies | exit 0, checked 8 packages |
| uv run pytest -q | 122 failed, 436 passed, 2 skipped (31.68s) | same counts (28.44s), exit 1 |
| uv run ruff check . | passed | exit 0 |
| uv run adr-discovery --dry-run --explain | exit 0 | exit 0 |

Reported suspected failure groups: POSIX fixture paths and Gate root handling; directory os.open in cli.py _write_private (PermissionError); test_cursor_plugins.py long paths (WinError 206); POSIX symlink and permission assumptions. Full tracebacks and exact root causes remain to be verified. Explain mode success does not prove actual endpoint scan coverage. No code changes reported.

## Next steps
Capture exact commit, OS/Python versions and sanitized pytest failure details. Separate fixture defects from production defects. Prioritize path handling, then private output semantics, long paths and symlink/permission differences. Preserve containment, no-follow and private-output guarantees; do not blanket-skip Windows tests. Run Linux/macOS regression checks where available. Defer npm enhancements until a reliable baseline exists. No upstream PR yet.
