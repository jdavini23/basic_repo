# Claude-BugHunter (vendored install)

Source: https://github.com/elementalsouls/Claude-BugHunter (claude-bughunter v2.1.0, MIT)

Installed manually because `/plugin` is unavailable in cloud sessions. Layout:

- `skills/` — 85 offensive-security skills, auto-loaded by Claude Code in this repo
- `commands/` — 16 slash commands (`/hunt`, `/recon`, `/scope`, `/report`, ...)
- `claude-bughunter/` — support trees the engine-backed commands reference:
  `engine/` (scope, diff, surface, memory), `cbh/` CLI, `mcp/` (HackerOne server),
  `scripts/`, `docs/`, plus the upstream `.claude-plugin/` manifest and license.

Run engine/CLI commands from `.claude/claude-bughunter/`, e.g.
`python3 engine/scope.py api.example.com --md ~/Targets/example/scope.md`.

The HackerOne MCP (`claude-bughunter/mcp/hackerone/server.py`) needs
`HACKERONE_API_USERNAME` / `HACKERONE_API_TOKEN` and is not auto-wired by this
vendored install — add it to your MCP config if you need it.
