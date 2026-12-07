# Hardware overview

What is connected to what, in the two supported set-ups. Detail for each set-up: [wiring.md](wiring.md) (ESP-Prog) and
[box.md](box.md) (expansion box). Limits and what was measured: [safety.md](safety.md).

## Official sources (Unitree)

- Dex1-1 gripper: <https://support.unitree.com/home/en/dex1-1_gripper> (last updated 2026-11-02 when this was written)
- Dex1-1 SDK tutorial: <https://support.unitree.com/home/en/dex1-1_gripper/dex1_1> (last updated 2026-11-30)
- Vendor service and frame layout (BSD 3-Clause): <https://github.com/unitreerobotics/dex1_1_service>, see [NOTICE](../NOTICE)

The support site refused an automated fetch (access restricted), so the facts below were copied by hand from those pages by the author
on 2026-12-07. Check the pages if a number matters. This package does **not** use Unitree's `serial2dds` service; it speaks the
RS485 frames directly.

## The hand (from the official page)

| Item | Value |
|---|---|
| Type | parallel two-finger gripper, one Unitree M4010 motor |
| Weight / size | 550 g, 143 x 78 x 67 mm |
| Max opening / speed | 90 mm, 150 mm/s |
| Payload | 1 to 5 kg |
| Control modes (motor) | position, velocity, torque, stiffness, damping |

A second official table, pasted by the author on 2026-12-07 (page not named), gives the same size, weight and 90 mm stroke, but different
speed and force figures: **grip force 5 to 120 N (adjustable)** and **speed 50 to 375 mm/s (adjustable)**. The page above says 150 mm/s and a
1 to 5 kg payload. The two disagree and nobody has checked which is current; do not rely on either number for a design decision.

Stated by the author on 2026-12-07 (from memory, not measured or checked against a datasheet by Claude): the hand's connector is **XT30 2+2**,
and the hand runs on **24 V** (the author suggests taking it from the G1's supply; the current is not known). Measured here: 24.0-24.5 V at
the hand while it ran, 6 Mbaud RS485, motor id 7 on every hand tested.

Pin use, stated by the author on 2026-12-07 (inferred from wire thickness, not checked by Claude against the hand): the **XT30 part is power and
ground** (the thick wires), and the **2-pin signal part of the 2+2 is RS485 A and B**.

Supply current, measured on 2026-12-07 on a bench supply at 24 V (one hand, ESP-Prog set-up, read by the author from the supply's display;
the instrument's resolution and whether it caught short peaks are not recorded):

| State | Current |
|---|---|
| Powered, idle | 0.03 A |
| Idle, connected (probe done, GUI open) | 0.04 A |
| Closing (preflight auto zero), no load | 0.05 A |
| Closing, maximum seen (later report; whether anything was gripped was not stated) | 0.2 A |
| Opening (after the preflight passed), no load | 0.05 A |

The author first reported 0.5 A for closing and opening, then corrected both to 0.05 A the same day (the 0.05 A figures are the ones kept here).
The author also says that with no load the current is almost nothing: it only rises when the hand grips something and torque is applied.
Not measured: a finger blocked by an object (that is the case that sets the supply size), and short peaks at the start of a move. Do not size a
supply from these figures alone.

Connector (from the author's bring-up notes, which copy the official page): **XT30PW(2+2)-M**, 24 to 64 V (24 / 48 V recommended), RS485 at
6 Mbaud. Official ratings as noted there (not re-checked today): quiescent current **0.03 A**, **peak current 3.5 A**, grip force 5 to 120 N.
The 0.03 A matches what was measured here at idle; the 3.5 A peak is the figure to size a supply by, and nobody has measured a blocked finger.

Signal pins, as found in the author's notes (measured with the expansion box, 2026-11-06): the hand cable's **recessed-side** signal wire went to
box terminal 1 (B) and the **flat-side** wire to terminal 2 (A). The first attempt had the pair the other way round and the hand did not answer;
after swapping it answered as id 7. Whether the swap alone was what fixed it was not isolated. This is a mapping to the box's terminals, **not**
a label of which pin on the hand's own connector is A. A wrong order does not damage anything (swap the pair if nothing answers); a wrong power
polarity does, so check it with a meter first.

Still **not documented**: the hand connector's own A / B pin labels.

## Set-up A: ESP-Prog + MAX3485 (`--transport espprog`, default)

```mermaid
flowchart LR
    PC["Computer<br/>(Linux or macOS)<br/>runs dex1"] -- USB --> EP["ESP-Prog<br/>FT2232H 0403:6010<br/>channel A + channel B"]
    EP -- "ch A: data + EN (TDI, TMS)" --> MAX["MAX3485 board<br/>(RXD = input, TXD = output)"]
    MAX -- "ch B: received data (ESP_TXD)" --> EP
    MAX -- "RS485 A / B + common ground" --> HAND["Dex1-1 hand<br/>(id 7, 6 Mbaud)"]
    PSU["Hand power 24 V<br/>(24.0-24.5 V read back from the hand;<br/>the author suggests the G1's supply, current unknown)"] --> HAND
```

- Channel A writes the data and the driver-enable line as one clocked stream; channel B is a plain UART used only to receive. Pins: [wiring.md](wiring.md).
- The MAX3485 board's RXD terminal is its **input**, TXD its **output**. Wiring them the other way round is the easy mistake.
- One ESP-Prog serves **one hand** (one bus, one id) with this software. Two hands on one ESP-Prog is not implemented or tested.
- Power (stated by the author, 2026-12-07): the ESP-Prog is powered over USB, its voltage jumper is on **3V3**, and the MAX3485 board is powered **from the ESP-Prog**.
  Not checked by Claude against the actual board, and the MAX3485 board's own supply voltage is not recorded separately.

## Set-up B: Unitree expansion box (`--transport box`)

```mermaid
flowchart LR
    PC["Computer<br/>runs dex1"] -- "USB (two serial ports,<br/>WCH CH343 1a86:55ec)" --> BOX["Expansion box<br/>CH1 and CH2"]
    AC["24 V AC adapter"] --> BOX
    BOX -- "CH1 (RS485)" --> H1["Dex1-1 hand"]
    BOX -- "CH2 (RS485)" --> H2["Dex1-1 hand"]
```

- The box turns the RS485 line around by itself, so the software just writes a frame and reads the reply. Without the AC adapter nothing answers.
- Each channel appears as its own USB serial port, so **two hands** can run side by side (`dex1 gui --transport box`: Hand 1 / Hand 2 / Both).
- Both hands answer as motor id 7, so the port is the only way to tell them apart. Which port is the right hand is **not known to the software**
  and changes between set-ups; a person finds out by watching which hand closes. See [box.md](box.md).
- The box can supply the hand's power (stated by the author, 2026-12-07; not checked by Claude). The box-side connector names are **not documented here**.
- On macOS the box needs one USB vendor request before it answers; the package sends it (needs `pyusb` and `libusb`, `pip install -e ".[box]"`).

## How you know it is wired right

1. `dex1 selftest`: no hardware, proves the install.
2. `dex1 probe` (add `--transport box` for the box): read-only. A good answer looks like
   `id=7 OK  q=-0.100 rad  temp 27/20 C  24.5 V  MError 0x0`. No answer means wiring, power or port, not software.
3. Then the person runs the preflight; see [runbook.md](runbook.md).

## Not covered / unverified

The left hand, ids other than 7, two hands on one ESP-Prog, long or repeated runs (thermal), anything about the box beyond what [box.md](box.md) records, the hand connector's own A / B pin labels, and the current with a blocked finger.
Wire colours: the author said on 2026-12-07 that colours do not matter and gave none; none are recorded.
