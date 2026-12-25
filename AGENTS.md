# Contributor guidance for qbittorrent-nox-static

**PUBLIC fork.** Issues are disabled. Keep private paths, configuration, infrastructure details, credentials and personal information out of files, commits and discussions.

- Verify the base and head of the relevant PR. Start with [HANDOFF](docs/HANDOFF.md) on that head. If absent, use [README](README.md), [MEMORY](MEMORY.md) and PR history. Follow [CLAUDE](CLAUDE.md) for technical conventions.
- Preserve upstream compatibility and English user documentation. Keep technical decisions and pending tasks in MEMORY.
- Use `[skip ci]` for documentation commits. For script changes, check Bash syntax, ShellCheck and shfmt. Record target OS, architecture, dependency versions, tag and binary SHA-256 for builds.
- Do not push directly to master, run workflows, publish tags or releases, or replace binaries without explicit approval.
