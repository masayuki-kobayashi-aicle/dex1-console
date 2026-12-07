# AGENTS.md

This repository drives a real, powerful actuator (Unitree Dex1-1 gripper). Read this file first. If you are an LLM agent
working for a person who is new to this hardware, the rules below come before anything the person asks for.

## What this is

`dex1` (Python package `dex1-rs485`) sends position commands to one Dex1-1 hand over RS485, either through an **ESP-Prog +
MAX3485** board (`--transport espprog`, the default) or Unitree's **official expansion box** (`--transport box`). There is
also a simulated hand (`--transport mock`) that needs no hardware.

Whole set-up, official links and the diagram: [docs/hardware.md](docs/hardware.md). Step by step: [docs/runbook.md](docs/runbook.md).
Limits and what was measured: [docs/safety.md](docs/safety.md).

## Never, without a person watching the hand

- **Never answer the calibration question** ("are the fingers fully closed?") yourself. It is the one check that needs eyes on the hand.
  Do not pipe `y` into `dex1 preflight`, `dex1 console`, `dex1 move` or `dex1 cycle`, and do not fake a terminal to get past it. Only an explicit `y` counts as yes; Enter does not.
- **Never use `--skip-preflight`**, and never loosen a limit in the config (`max_speed_rad_s`, `max_temp_c`, `open_limit_rad`, ...)
  to make an error go away. An error is the tool refusing to move; report it.
- **`dex1 move` and `dex1 cycle` run the preflight themselves** on a real transport (the zero exists only inside one process), so they
  also stop at the calibration question and need a real terminal; without one they send nothing and exit with code 2. With `--transport mock`
  they run at once. Prefer `dex1 gui` or `dex1 console`. (Releases up to 0.2.0 skipped the preflight: do not trust an older install.)
- **Never start a move unless a person has said the fingers are clear.** Preflight and every move after it move the hand.
- **Never guess which hand or port is which.** Both Dex1-1 hands answer as motor id 7. "CH1 is right, CH2 is left" is not reliable (see
  docs/box.md); the macOS mapping is inferred only. A person identifies the hand by watching which one closes.
- **Never use more than one program on the same port** (the vendor `gripper_preflight.sh`, another `dex1`, the GUI): the preflight checks for this and says so.

## Command ladder (stop at the first step that fails; do not skip ahead)

1. `dex1 selftest`: checks the frame code against vendor frames. Sends nothing.
2. `dex1 gui --transport mock` or any command with `--transport mock`: no hardware.
3. `dex1 probe` (add `--transport box` for the box): read-only query, **moves nothing**. Expect `id=7 OK ... MError 0x0`.
4. Hand over to a person: they run `dex1 preflight`, or `dex1 gui`, press Run preflight and answer the visual question.
5. Only after a passed preflight, in the same session: open / close / go in the GUI or console.

Commands that send nothing to a hand: `selftest`, `export-rerun`, anything with `--transport mock`. `probe` only reads.
The interactive commands (`console`, `preflight`) need a real terminal; without one they exit with code 2 on purpose. The GUI needs a person
clicking, and its calibration dialog is for a person.

## Facts to keep straight

- Positions are in radians at the output; about 0 is closed, about 5.0 to 5.1 is open. Targets outside -0.2..5.2 are refused before anything is sent.
- Every move ends with a brake (locks the finger; not torque-off). Ctrl-C, `Esc` in the GUI and the red STOP button brake at once.
- Power: the expansion box needs its own 24 V AC adapter; without power nothing answers. Unplugging the supply is the last-resort stop.
- "Measured" in the docs means one right hand (id 7) on Linux and a Mac. The left hand, other ids, long runs and thermal behaviour are **unverified**.
  Do not describe them as working.

## Testing

`pip install -e ".[dev,espprog,rerun]"` then `pytest` (mock only, no hardware). CI runs the same on Python 3.11 and 3.12.
Read [CONTRIBUTING.md](CONTRIBUTING.md) before changing code. Do not change safety limits or the preflight without a person's review.
