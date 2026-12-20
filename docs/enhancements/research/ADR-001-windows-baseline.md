# ADR-001 — Windows Discovery baseline

Status: source inspection complete; Windows execution pending. Tracking: #1.
Upstream main inspected: afa09a2d445245d83550714175d044a185122bea.

## Evidence
- [Windows provider](https://github.com/uber/ADR/blob/afa09a2d445245d83550714175d044a185122bea/Discovery/adr_discovery/world/platform/windows.py): processes uses Win32_Process via CIM; sockets uses Get-NetTCPConnection; applications enumerates HKLM/HKCU uninstall entries, WOW6432Node and AppX. packages() maps these application records to Package("windows", ...); no npm enumeration in this method. package_owner() uses application install path prefix matching. This does not prove the whole pipeline cannot identify npm agents through other evidence.
- [Discovery README](https://github.com/uber/ADR/blob/afa09a2d445245d83550714175d044a185122bea/Discovery/README.md): Python 3.11+, standard-library runtime, bounded read-only discovery, exit 2 means partial coverage. Unit and black-box tests exist.
- Upstream issue searches for npm Windows and Windows discovery returned no results through the connected search interface. This is not an exhaustive duplicate check; review open PRs before implementation.

## Proposed next step
Reproduce global npm package enumeration with a controlled Windows installation and synthetic scoped/unscoped package fixtures. Inspect the complete pipeline and gate contracts before designing a patch. Consider default and custom prefixes, missing metadata, malformed JSON, inaccessible paths, junctions and scan bounds. Do not execute discovered binaries or expose credential values. Keep existing application records and other OS behavior intact.

## Local baseline commands (PowerShell, Discovery directory)
```powershell
uv sync --extra dev
uv run pytest -q
uv run ruff check .
uv run adr-discovery --dry-run --explain
```
Run on an authorized test host; keep raw inventory local. Record versions, exit codes, expected/actual results and sanitized evidence. No tests have been executed in this research step. No production code changed.
