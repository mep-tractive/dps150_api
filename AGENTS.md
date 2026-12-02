# AGENTS.md

Python library, CLI and MCP server for the FNIRSI DPS-150 bench power supply.

## Operating the power supply
Before controlling the real device (MCP tools or CLI), read and follow
[`skills/dps150/SKILL.md`](skills/dps150/SKILL.md) — it contains the safety rules,
port, gotchas and standard workflow. It is also installed as the global `dps150` skill.

## Repo layout
- `dps150.py` — single-file `DPS150` library + CLI (PEP 723 inline deps, run with `uv run`)
- `dps150_mcp.py` — FastMCP server wrapping the library
- `PROTOCOL.md` — serial protocol spec; code comments reference its sections
- `tests/` — pytest suite, serial I/O mocked (no device needed)

## Development
- Run tests: `mise x uv@0.11.19 -- uv run --with pytest --with fastmcp pytest tests/`
- Tests must never require or touch the real device.
- Keep new MCP tools consistent with existing ones: validate against device maximums,
  set values before enabling output, return JSON strings.
- Do not run hardware commands (`on`, `set-output`, sweeps, `dfu`) as part of development
  without explicit user approval.
