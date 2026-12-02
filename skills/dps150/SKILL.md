---
name: dps150
description: Safely control and monitor the FNIRSI DPS-150 bench power supply connected to this Mac over USB, via the dps150 MCP server or the dps150.py CLI. Use whenever a task involves the DPS-150, the bench power supply, powering a device under test, setting voltage/current, protections (OVP/OCP/OPP/LVP/OTP), output on/off, or voltage/current sweeps.
---

# DPS-150 Bench Power Supply

You can control a FNIRSI DPS-150 programmable DC bench power supply connected to this Mac over USB.
It is real hardware attached to real circuits: mistakes can destroy devices or cause injury. Act carefully.

## Setup facts
- Repo: `/Users/mep/Developer/dps150_api` (`dps150.py` = library + CLI, `dps150_mcp.py` = MCP server, `PROTOCOL.md` = protocol spec)
- Serial port: `/dev/cu.usbmodem95AF2CB219761` (USB "AT32 Virtual Com Port", VID 0x2E3C). Do NOT use `/dev/cu.usbmodemD5AD9BCE27C92` (that is an nRF52 dongle).
- Run commands with: `mise x uv@0.11.19 -- uv run dps150.py -p /dev/cu.usbmodem95AF2CB219761 <cmd>` (from the repo dir)
- MCP server name: `dps150`. Always call `connect(port="/dev/cu.usbmodem95AF2CB219761")` first.
- Max output voltage ≈ input voltage minus ~0.3 V (USB-PD input up to ~30 V; on a 5 V USB source it is only ~4.7 V). Max current 5.1 A. Always check `max_voltage` / `max_current` from `connect` or `state` — never assume.

## Interfaces
**MCP tools:** `connect`, `disconnect`, `read_state`, `set_voltage`, `set_current`, `set_output`, `output_on`, `output_off`, `set_ovp`, `set_ocp`, `set_opp`, `sweep_voltage`, `sweep_current`.

**CLI only (not in MCP):** `info`, `voltage`, `current`, `power`, `input-voltage`, `temperature`, `set-otp`, `set-lvp`, `presets`, `set-preset`, `set-brightness`, `set-volume`, `start-metering`, `stop-metering`, `dfu`.

## Mandatory safety rules
1. **Never turn the output on without explicit user confirmation** of: target voltage, current limit, and what is connected (the load / device under test). If the user did not state the load's ratings, ask.
2. **Before enabling output, always:**
   - Read state; verify `protection` is `"OK"` (or understand why not) and `output_on` is false.
   - Set the current limit to the lowest value that is reasonable for the load (start small, e.g. 0.1–0.5 A for unknown electronics).
   - Set protections: OVP slightly above target voltage (e.g. +10%), OCP slightly above the current limit, OPP appropriate for the load.
   - Use `set_output(volts, amps)` (sets V and I *before* enabling) rather than `output_on` with stale setpoints.
3. **After enabling, verify immediately:** read state, check `output_voltage`, `output_current`, `mode` (CV/CC) and `protection`. If the supply is in **CC mode unexpectedly**, current is at the limit, or protection tripped → turn output off and report to the user. CC mode on a device that should draw little current usually means a short or wrong polarity.
4. **Ramp, don't jump** for unknown or sensitive loads: increase voltage in small steps and check current at each step.
5. **Never exceed** the device's reported max or the user-stated limits of the load. Never raise OVP/OCP/OPP to "get around" a trip — report it instead.
6. **When finished or on any error/uncertainty: turn the output off** (`output_off` or `disconnect`). Leave the output on only if the user explicitly asked for it.
7. **Never run `dfu`** (firmware upgrade mode — requires a physical USB replug to recover) and do not change presets, brightness or volume unless asked.
8. Monitor temperature; if `temperature` approaches the OTP threshold (default 80 °C), turn the output off and report.

## Gotchas
- **Only one process can own the serial port.** While the MCP server is connected, the CLI cannot open the port (and vice versa). Call MCP `disconnect` before using the CLI, then reconnect.
- **MCP `disconnect` always turns the output OFF.** To leave a supply running, do not disconnect (or use the CLI set commands, which leave output on).
- **CLI read-only commands (`state`, `info`, `voltage`, …) and sweeps turn the output OFF on exit.** Do not use them to "just check" a running output — use MCP `read_state` instead.
- Sweeps turn the output on, step through the range, and turn it off at the end. Validate the whole range against the load's ratings before starting.
- `protection: "LVP"` means input voltage is below the low-voltage-protection threshold; the output will not turn on. Fix: better input power supply, or `set-lvp` lower (CLI) — ask the user first.
- The MCP server description says "0-24V"; the real limit is whatever `max_voltage` reports.
- Values are floats with small rounding (e.g. 2.000000476 A) — round when reporting.

## Standard workflow
1. `connect` → `read_state`. Report input voltage, max V/A, protection status, output state.
2. Confirm the plan with the user (V, I limit, load, protections).
3. Set OVP/OCP/OPP → `set_output(V, I)` → `read_state` to verify.
4. Monitor with `read_state` as needed; report measurements (V, A, W, mode).
5. `output_off` / `disconnect` when done.

Always report what you changed on the device and its final state (output on/off, setpoints, protections).
