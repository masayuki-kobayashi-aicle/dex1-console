# Safety

The hand can pinch and break things. Keep fingers clear, keep a hand on the power, and run `dex1 preflight` first.

## Defaults (examples/dex1.toml)

| Limit | Value | Meaning |
|---|---|---|
| position_min_rad / open_limit_rad | -0.2 / 5.2 | targets outside are refused before anything is sent |
| closed_target_rad / open_target_rad | 0.1 / 5.1 | the closed target stays off the stop; no pressing |
| max_track_err_rad | 0.6 | abort when the hand is this far from the command |
| max_temp_c | 60 | abort above this case/coil temperature |
| max_missed_replies | 3 | abort after this many silent frames in a row |
| max_speed_rad_s | 1.5 | peak speed of the cosine ramp; shorter times are stretched |

Every move ends with a brake, also after Ctrl-C and after any error. "Brake" (status 0) **locks** the finger where it is; it is not
torque-off. The preflight is stricter than the config: it refuses a case/coil temperature above 50 C (`max_temp_c` 60 aborts a move that is
already running). `dex1 move` / `dex1 cycle` run the preflight first on a real transport; the visual check passes only on an explicit `y` / yes.
Stop with Ctrl-C, `Esc` or the red STOP button in the GUI; the last resort is pulling the power (the box's 24 V AC adapter, or the hand supply).

## Strength, speed and auto zero

| Item | Rule |
|---|---|
| Speed (rad/s) | the peak speed of the cosine ramp; above `max_speed_rad_s` it is refused, not silently clamped; time and speed together are refused |
| Strength (%) | position gain as a share of `kp_raw`, 10-100 %; **not a torque** (the unit of the reply's torque field is not known) |
| Auto zero | starts without a question (you check by eye afterwards; Stop brakes at once); closes at `zero_speed_rad_s` with the target at most `zero_lead_rad` ahead of the finger, so the push on the stop stays bounded; gain `zero_kp_raw`; stops when the position moves less than `zero_stall_move_rad` for `zero_stall_s`; refuses a stop more than `zero_tolerance_rad` from `expected_closed_rad` when the hand started in range; always brakes; keeps the old zero on failure |
| The zero offset | software only, this session only: not written to the hand. Moves need a new preflight after it changes |

All `zero_*` values are choices, not measurements on the hand. Stall detection uses position only, so a finger that is
blocked by an object looks the same as the closed stop; the confirmation question asks the operator to check.


## What was measured, and what was not

Every real-hardware run on record, in one table. Anything not in the table was **not** run on a real hand.

| Date | Host | Transport | Version | Hand | What was observed |
|---|---|---|---|---|---|
| date not recorded | Linux | espprog | version not recorded | one hand, id 7 | full stroke, no missed replies, 33/29 C at 24.5 V. Raw closed/open readings of that time (about -0.06 / 5.35 rad) are not comparable with the auto-zeroed values below |
| 2026-11-19 | Mac | espprog | pre-0.2 | one hand, id 7 | probe, preflight, console full stroke 0.122 to 5.083 to 0.120 rad |
| 2026-11-20 | Linux (evo-x2) | box | pre-0.2 | right on CH1, left on CH2 | read-only: probe `id=7 OK` on both, GUI connect, live state, move before preflight refused. Nothing moved |
| 2026-11-20 | Mac | box | pre-0.2 | one hand on usbmodem11603 | preflight 5/5 with auto zero (from q 0.098), person looked at the hand; open 0.121 to 5.081, close back. Sent as HTTP requests by a script, not clicked |
| 2026-11-20 | Mac | box | pre-0.2 | two hands | two-hand page: preflight passed on both (auto zero offsets -0.107 / -0.135 rad), Open with Both started. How it ended and Close are not recorded |
| 2026-12-07 | Mac | espprog | 0.2.0 (main after #10) | one hand, id 7 | `dex1 gui`: probe `id=7 OK`, 24.5 V, MError 0x0; preflight 5/5 (auto zero offset -0.107 rad, calibration q 0.000, test move 0.003 to 0.457 to 0.112, a person answered Yes); open 0.112 to 5.070, close 5.069 to 0.108; 28-30 C |

Details of the box runs: [box.md](box.md).

**Not verified on a real hand:** the left hand (and which hand any run used: right/left was not recorded on 2026-12-07), ids other than 7,
two hands on one ESP-Prog, the box path after the port to this repository (#9), `dex1 move` / `dex1 cycle` with the preflight added in 0.2.1,
the motor-error banner on a real error, how two-hand Open ended, strength and speed settings, what the strength means in torque, the unit of
the torque field, other firmware, long or repeated runs (thermal), Windows. Calibration tolerance
is loose (+-0.2 rad). The mock's motion model is a simple first-order lag and says nothing about real dynamics.
