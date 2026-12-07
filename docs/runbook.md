# Runbook: from power-on to a first open / close

For a person (or an LLM agent working with one). Steps marked **PERSON** need a human looking at the hand; an agent must stop there.
Hardware picture: [hardware.md](hardware.md). Limits: [safety.md](safety.md).

## 0. Before you touch anything

- Fingers and objects clear of the hand. It can pinch and break things. Know where the power is (the box's 24 V AC adapter, or the hand supply) and how to pull it.
- Python 3.11 or newer (macOS: `brew install libusb`; Linux: USB permission via a udev rule or sudo).
- Install: `pip install -e ".[espprog]"` (ESP-Prog) or `pip install -e ".[box]"` (expansion box); add `,dev` for tests. Run from the repository root.

## 1. No hardware needed

```sh
dex1 selftest                     # expect: frames match the vendor SDK output
dex1 gui --transport mock         # click through: connect, preflight, open, close. Nothing moves.
```

## 2. Power and connect

- ESP-Prog: USB to the computer, MAX3485 wired as in [wiring.md](wiring.md), hand powered.
- Box: 24 V AC adapter on, hand on CH1 or CH2, USB to the computer.
- If the computer does not list the adapter, try another USB **data** cable (a charge-only cable shows no device) and a port without a hub.

## 3. Read-only check (agent may run this)

```sh
dex1 probe                        # ESP-Prog
dex1 probe --transport box        # box (asks each port; with two hands it asks you to name one, --box-port)
```

Good: `id=7 OK  q=...  temp .../... C  ... V  MError 0x0`. Nothing moved.

| Result | Meaning / what to do |
|---|---|
| `No USB device matches ftdi://...` | the ESP-Prog is not seen: cable, port, power. Software is fine. |
| no answer / `no hand answered as id 7` | wiring, hand power, box power, wrong `--transport`, or on a Mac with the box: libusb / `[box]` extra missing |
| `MError` not 0x0 | stop. On the box, `0x8`: unplug the box's AC adapter, wait 5 s, plug it in again. Other codes: meaning not known here; do not move the hand |

## 4. First move: **PERSON**

Use the GUI (or `dex1 console`). `dex1 move` and `dex1 cycle` also run the preflight first (releases up to 0.2.0 skipped it), so they stop at the same question and need a terminal.

```sh
dex1 gui                          # ESP-Prog
dex1 gui --transport box          # box: Hand 1 / Hand 2 / Both page
dex1 gui --transport box --box-port /dev/cu.usbmodemXXXX   # box, one hand on a port you name
```

1. **Connect** (motor id 7).
2. **Run preflight.** Five stages. In stage 4 **the hand closes by itself**, slowly, until the finger stops. A question appears: look at the hand and answer.
   - fingers fully closed: **Yes** (terminal: type `y`; Enter is *no*) (the zero is kept; a small test move follows)
   - something in the way or not closed: **No** (the old zero is restored, the preflight fails; clear the hand and rerun)
   - box with two hands: the question names the hand and its port. "No, the other hand closed" means the ports are swapped; pick the other port.
3. **Move**: Open, Close, or an angle with Go. STOP (or `Esc`) brakes at once. The buttons stay locked until the preflight passed.

Expected (one right hand, measured): Open about 5.07 rad, Close about 0.11 rad, MError 0x0, about 28-30 C, about 24.5 V.

## 5. If something goes wrong

| Situation | Do |
|---|---|
| any doubt, hand does something unexpected | STOP / `Esc` / Ctrl-C (brakes), then pull the power |
| tool stops with "tracking error", "over temperature", "missed replies" | it braked on purpose; wait, check the cause, rerun the preflight. Do not raise limits |
| preflight fails | read the stage that failed in the log; fix the cause. Do **not** use `--skip-preflight` |
| unsure which port is which hand | a person watches which hand closes during the preflight question |

## 6. After

Disconnect in the GUI (or `q` in the console). Logs are in `~/.local/share/dex1-rs485/logs` (JSONL).
`dex1 export-rerun LOG.jsonl -o demo.rrd` makes a Rerun file for review.
