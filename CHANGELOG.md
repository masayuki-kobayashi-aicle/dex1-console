# Changelog

## 0.2.2 (2026-12-07, pre-release)

Documentation only; no code change.

- `docs/safety.md`: one dated table of every real-hardware run, replacing the contradictory verified / unverified statements.
- `docs/hardware.md`: power of the ESP-Prog and MAX3485, XT30PW(2+2) connector, 24 V supply, the box can power the hand, current measured at 24 V (idle 0.03-0.04 A, free close / open 0.05 A, gripping an object 0.2 A; official peak 3.5 A), the official spec table (grip force 5-120 N, speed 50-375 mm/s), and the measured A/B mapping to the box terminals. Each item says who stated or measured it.

## 0.2.1 (2026-12-07, pre-release)

- Safety: `dex1 move` and `dex1 cycle` on a real transport now run the preflight first (the zero and the visual check live in one process only); without a terminal they send nothing and exit 2. `--transport mock` is unchanged.
- Safety: the visual check passes only on an explicit `y` / yes (it used to treat Enter as yes). The GUI's Yes button still works.
- The preflight failure message no longer suggests `--skip-preflight`; the flag's help says development only.
- Docs: `AGENTS.md`, `docs/hardware.md`, `docs/runbook.md`.

## 0.2.0 (2026-12-07, pre-release)

- Official expansion box: `--transport box` (CH1 / CH2, `pip install -e ".[box]"`; on macOS one WCH vendor request is sent so the box answers), with port auto-detect and `--box-port`. See docs/box.md for what has and has not been measured.
- `dex1 gui --transport box` manages both hands in one page (Hand 1 / Hand 2 / Both), each on its own port, with the steps (connect, setup, move) shown and the reason a button is locked.
- `dex1 gui` with two hands: a Stop pressed while a Both move is starting now wins (nothing moves); a double click starts one sequence, not two; a failed connect no longer leaves its port in the config; the pyserial-missing error is translated; every box on the USB bus is switched on, not the first one.

## 0.1.1 (2026-11-24, pre-release)

- Fix: `dex1 gui --no-log` was accepted but ignored, and the GUI always wrote a JSONL log. It now writes none (the log view and
  the Save button still work). Found after 0.1.0, which has this bug.
- Rerun export: the `rerun` extra is now `rerun-sdk==0.43.2` (was 0.37.1). Rerun 0.43 rewrites an application id that contains
  `.`, `|` or `+` and warns, so `export-rerun` now uses a safe id (`.|+` become `-`) and shows `--label` as the recording name.
  Checked with `rerun rrd verify` and a mock log, with and without `--video`; not checked by looking at the Viewer.
- CI installs the `rerun` extra and has an export test, so a Rerun bump is now tested.

## 0.1.0 (2026-11-23, pre-release)

- GUI: English / Japanese switch; position, speed and strength sliders; motor id at connect; auto zero (close until the finger
  stops, call that 0; session only; console `z`); raw torque; a log grouped by job with colours, a filter and a Save button.
- GUI layout: connection, live hand state and STOP sit in a top band that stays in view; Setup (preflight, auto zero) and Move are below, the log beside them. The preflight card lists what the five steps do (folded once it has passed), and the visual-check dialog explains what the step did and what yes / no mean.
- Speed (peak rad/s) can be requested instead of a time. Strength (position gain, 10-100 %) can be set per move.
- The preflight has five stages: the hand closes itself for the calibration and the operator only checks by eye that it is closed; the safety question was removed, and so was the confirmation before auto zero.
- `dex1 gui`: local web GUI (standard library only): buttons, live log view, preflight dialogs, STOP; loopback only, per-run token.
- First version: protocol, ESP-Prog transport, mock hand, controller with safety checks, preflight, console, JSONL log, Rerun export.
