# Ghostlight Node firmware brief: DMX bias control

For Claude Code. From Will. Written 1 December 2026. Product: **Ghostlight Node**, board firmware name `ESP-NODE-2RDM`.

## 1. Goal

Make the firmware drive the two DMX bias switches that the board already has, so each port's bias can be turned on or off from the web page, the saved settings and the config API. Nothing in the firmware uses these pins today.

Small job: one config field per port, one GPIO per port, one web control. Do it in one stage and report.

## 2. Hardware facts (from the rev1 board file)

| Item | Port 1 | Port 2 |
|---|---|---|
| Bias control GPIO | **GPIO1** (`BIAS1`) | **GPIO2** (`BIAS2`) |
| Switch | Q1 2N7002, gate = BIASn, active high | Q2 |
| Gate pull-down | R33 100 k to GND | R43 100 k to GND |
| Pull-up leg | R31 240 Ω, +3V3 to A (**always connected**) | R41 |
| Pull-down leg | R32 240 Ω, B to the switch drain | R42 |
| Termination | R34 120 Ω across A and B only when the J2T shunt is fitted | R44 / J3T |

How it works:

- The bias is one chain: +3V3, R31, line A, the line itself (and the 120 Ω terminator if its shunt is fitted), line B, R32, Q1, GND.
- GPIO high closes the chain, so current flows and the line idles at a defined differential. With a terminator fitted, expect about 0.6 V idle and about 5.5 mA.
- GPIO low (and anything at reset, because of the 100 k pull-down) opens the chain. Bias is off. The pull-up resistor stays connected to A, so A rests at 3.3 V through 240 Ω, but there is no current.
- **Termination is not firmware-controllable.** It is a jumper. Do not add a termination setting.
- A third bias line, `BIAS3` (GPIO14), exists only on expansion header J5 for a future daughterboard. Out of scope.

Nothing here has been run on hardware. Rev1 has not been built yet. The values come from the schematic and the board file. Tell Will if something looks wrong.

## 3. What exists in the code

The firmware lives in its own repository, https://github.com/DefeatedWarrior/ghostlight-node-firmware (moved out of this repository). Paths below are relative to that repo. Check the code on its current `main` before relying on this list.

- `components/board/include/board.h` already defines `BOARD_DMX_BIAS_GPIO { 1, 2 }`. No other code uses it. Use `-1` to mean "not fitted", as `BOARD_PORT_LED_GPIO` does.
- `dmx_handler.c` reads per-port pins from `BOARD_*` arrays (`k_dir_pin[]`). Follow that pattern.
- `config_manager` holds a `port_config_t` per port. Add the bias setting there, map it in `config_sanitize()`, and add it to the JSON import and export (`ports[n]` keys).
- The web UI sources are embedded with `python3 tools/gen_web_files.py`. Regenerate after editing.
- Keep the project's conventions: warnings fail the build, `make -C tests/host test` must pass, run `tools/check_compile.sh`.

## 4. Behaviour

**Setting (per port):** `off`, `on`, `auto`.

- `off`: GPIO low.
- `on`: GPIO high.
- `auto`: high when the port is an output (or an RDM controller), low when the port is a DMX input or an RDM responder. Reason: the device that transmits normally supplies the bias. A listener should not add a second bias.

**Default: `off`.** This matches the hardware default and the earlier advice that bias should only be enabled when no other device on the line provides it. Ask Will whether `auto` should be the default instead.

**Rules**

- Set each pin as an output and drive it low before anything else uses the port. Apply the saved setting only after config is loaded and the port mode is known.
- Pins must stay low through boot, reset, crash, safe mode and firmware update. Do not enable bias in the boot-loop guard's safe mode.
- Changing the setting applies immediately and takes effect on the next DMX frame boundary where practical. It must not restart the DMX driver and must not drop output frames.
- If the board has no bias pin (`-1`), the setting is ignored, forced to `off` in `config_sanitize()`, and hidden in the web page.
- A mode change in `auto` (for example output to input) re-evaluates the pin.
- Do not use the pins for anything else. GPIO1 and GPIO2 are ordinary GPIOs on the ESP32-S3 and are not strapping pins. Check nothing else claims them.

**Web page and API:** a three-way control per port beside the port mode, showing the current pin state. Add the field to the status JSON so it can be read back.

**Docs:** add a line to `docs/DEVELOPING.md` and the README feature list.

## 5. Tests

**Host tests**
- Sanitising: unknown value becomes `off`; board with no pin forces `off`.
- JSON round trip and defaults (an old config without the field loads as `off`).
- `auto` resolves correctly for each port mode.

**Bench checklist for Will** (rev1 hardware, expected results in brackets)
1. Scope GPIO1 and GPIO2 through power-up, reset and a flash. [Stay low the whole time.]
2. Set bias `on`, terminator shunt fitted, idle line. [A-B about 0.6 V, A above B; bias current about 5.5 mA.]
3. Set bias `off`, same setup. [No bias current; A-B near 0 V.]
4. Fixture connected, bias `on` and `off` in turn. [No flicker or dropped frames either way.]
5. Run RDM discovery on an idle line with bias `off` and `on`. [Compare phantom responses and discovery time. Bias `on` should be quieter.]
6. Two nodes on one cable, both with bias `on`. [Check for loading; this is the reason `auto` exists.]

State clearly what was compiled, what was host-tested and what still needs the bench. Do not report anything as working on hardware unless it was run on hardware.

## 6. Questions for Will

1. Default `off` (proposed) or `auto`?
2. Should `auto` treat an RDM-responder port as listener (proposed) or as transmitter, because it replies?
3. Does he want the pin state in the RDM `DEVICE_INFO` or manufacturer-specific parameters? Proposed: no, web page only.

## 7. Out of scope

Termination control, bias on the expansion header, any hardware change. A software-switched terminator would need a board revision (see the roadmap).
