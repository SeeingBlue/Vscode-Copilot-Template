# MCP Configuration Templates

This folder contains MCP starter templates for this stack-neutral repository.

## Files

- `mcp.template.json`: baseline MCP config template with scoped toolsets.
- `read-only.example.json`: concrete read-only-first example for safe initial rollout.
- `write-enabled.example.json`: phase-2 example with limited write tools after validation.

## How to use

1. Copy `mcp.template.json` and adapt it for your target environment.
	- For a conservative starting point, begin from `read-only.example.json`.
	- Only move to `write-enabled.example.json` after documenting read-only validation in `DECISIONS.md`.
2. Replace `example-server` values with real server settings.
3. Keep tool exposure minimal and route high-impact operations through orchestrated workflows.
4. Store credentials using repository/environment secrets (for example, `COPILOT_MCP_*`).
5. Log integration decisions in `DECISIONS.md`.

## Important

Do not commit real credentials or production-only endpoints to this repository.
Do not enable write-capable tools broadly; scope them to orchestrated or explicitly approved specialist workflows.
