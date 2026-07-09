# kbd-input-fx

**Input-driven keyboard backlight effects for Linux.**

Type or move the mouse → your keyboard lights react. Works on plain mono
backlights (ASUS, ThinkPad, Dell, …) and on RGB multicolor LEDs when the
kernel exposes them under `/sys/class/leds`.

Pure **Python 3**. No pip packages. Needs **root** to write LED brightness
and read `/dev/input/event*`.

```
/home/user/kbd-input-fx/
├── kbd-input-fx      # main script (executable)
└── README.md         # this file
```

A symlink is also available: `~/.local/bin/kbd-input-fx`

---

## Quick start

```bash
cd /home/user/kbd-input-fx

# see LEDs, input devices, and effect list
sudo ./kbd-input-fx --list

# default “daily driver” — no flags needed
sudo ./kbd-input-fx

# stop
sudo kill $(cat /run/kbd-input-fx.pid)
```

**Default effect is `pulse` (hybrid mode):**

| Input   | Effect |
|---------|--------|
| **Keys**  | Short full-bright **blip** on each press/repeat (`--flash-ms`, default 80 ms) |
| **Mouse** | Soft triangle **breathe only while the pointer is moving**; faster motion → faster pulse |

Snappy keys + calm speed-linked mouse. All of the tuning below is already the built-in default — bare `sudo ./kbd-input-fx` is enough.

---

## Requirements

| Need | Notes |
|------|--------|
| Linux + sysfs LEDs | `/sys/class/leds/*kbd*` or similar |
| Root | LED brightness write + `/dev/input` read |
| Python 3.8+ | stdlib only |
| Keyboard backlight | Auto-detected; override with `--led` / `--led-path` |

Portable across laptops — copy the script anywhere:

```bash
scp -r kbd-input-fx/ otherbox:~/
ssh otherbox 'sudo ~/kbd-input-fx/kbd-input-fx --list'
```

---

## Effects

| Effect | Feel |
|--------|------|
| `flash` | Classic short blip on every event |
| `pulse` | **Key blip + mouse speed-scaled breathe** (**default**) |
| `breathe` | Smooth sine breathe while active |
| `spark` | Tiny decaying spark (nice with mouse) |
| `strobe` | Hard flicker while active |
| `ramp` | Climbs with activity, drains when idle |
| `hold` | Solid while active, then fade |
| `heartbeat` | Double-thump |
| `rainbow` | HSV color cycle (best on RGB) |
| `police` | Red/blue blink (RGB) / blink (mono) |
| `fire` | Warm flicker |
| `ripple` | Stacked decaying waves |
| `random` | Chaos sparks |

```bash
sudo ./kbd-input-fx -e spark --mouse-only
sudo ./kbd-input-fx -e rainbow --idle-pulse
sudo ./kbd-input-fx -e fire
sudo ./kbd-input-fx -e flash --keys-only --flash-ms 120
```

---

## RGB vs mono

- **Mono** (e.g. this ASUS Vivobook: `asus::kbd_backlight`, levels `0–3`):
  brightness only. Colorful effects fall back to luminance patterns.
- **RGB** (kernel multicolor class with `multi_intensity` / `multi_index`):
  full color for `rainbow`, `police`, `fire`, and `--color`.

```bash
# named colors or raw RGB
sudo ./kbd-input-fx -e hold --color cyan
sudo ./kbd-input-fx -e flash --color 255,80,20
sudo ./kbd-input-fx -e pulse --color '#00ff88' --led 'rgb:kbd_backlight'
```

---

## Input selection

By default the script listens to **keyboard + mouse/touchpad** discovered
from `/proc/bus/input/devices`.

```bash
sudo ./kbd-input-fx -e pulse --keys-only
sudo ./kbd-input-fx -e spark --mouse-only
sudo ./kbd-input-fx -e flash --device event3 --device event5
```

---

## Mouse speed pulse (tuning)

Used by `-e pulse` (and related timing knobs):

| Flag | Default | Meaning |
|------|---------|---------|
| `--period-mouse-slow` | `2.6` | Pulse period (seconds) for slow motion |
| `--period-mouse-fast` | `0.55` | Pulse period at max speed |
| `--mouse-speed-idle` | `1800` | Speed treated as “slow” |
| `--mouse-speed-busy` | `120000` | Speed treated as “max fast” |
| `--mouse-idle-ms` | `90` | Stop mouse pulse this many ms after last motion |
| `--flash-ms` | `80` | Key blip on-time (ms) in `pulse` / `flash` / `spark` |

Example — even calmer mouse, snappier keys:

```bash
sudo ./kbd-input-fx -e pulse \
  --flash-ms 70 \
  --period-mouse-slow 3.2 \
  --period-mouse-fast 0.6 \
  --mouse-speed-idle 2000 \
  --mouse-speed-busy 140000
```

Speed mapping uses an ease-in curve so everyday motion stays on the slow
side; only real flicks push toward the fast period.

---

## Status / PID / stop

| Path | Purpose |
|------|---------|
| `/run/kbd-input-fx.pid` | PID file |
| `/tmp/kbd-input-fx/status` | Live one-liner (effect, level, mouse_speed, pulse period/source) |
| `/tmp/kbd-input-fx.log` | Optional log if started with `nohup` |

```bash
# live status
watch -n0.2 cat /tmp/kbd-input-fx/status

# stop
sudo kill $(cat /run/kbd-input-fx.pid)

# foreground (Ctrl+C stops and restores LED)
sudo ./kbd-input-fx -e pulse
```

On exit the LED trigger is set to `none` and brightness restored
(`--restore-brightness`, default `0` = off).

---

## This machine (ASUS Vivobook X1605VA)

| Item | Value |
|------|--------|
| LED | `asus::kbd_backlight` (mono, max `3`) |
| Keyboard | `/dev/input/event3` (AT Translated Set 2) |
| Mouse | `/dev/input/event4` |
| Touchpad | `/dev/input/event5` |

**Default config (built into the script — no flags required):**

| Flag | Default |
|------|---------|
| effect | `pulse` |
| `--flash-ms` | `80` |
| `--period-mouse-slow` | `2.6` |
| `--period-mouse-fast` | `0.55` |
| `--mouse-speed-idle` | `1800` |
| `--mouse-speed-busy` | `120000` |
| `--mouse-idle-ms` | `90` |

```bash
# foreground
sudo /home/user/kbd-input-fx/kbd-input-fx

# background
echo '<password>' | sudo -S bash -c \
  'nohup /home/user/kbd-input-fx/kbd-input-fx \
   > /tmp/kbd-input-fx.log 2>&1 & echo $! > /run/kbd-input-fx.pid'
```

---

## Other useful flags

```text
--list                  LEDs + inputs + effects, then exit
--led NAME              force LED under /sys/class/leds
--led-path PATH         full sysfs LED directory
--idle-pulse            keep a slow pulse/rainbow with no input
--decay SEC             fade-out after activity (some effects)
--activity-window SEC   how long keys stay “active” after last key
--strobe-hz N           strobe frequency
--rainbow-speed N       hue cycles per second
--mouse-throttle SEC    min gap between mouse samples (default 0.008)
-n / --dry-run          resolve devices, print plan, don’t run
```

Full help:

```bash
./kbd-input-fx --help
```

---

## Safety / notes

- Needs root; only touches the chosen LED brightness/trigger and reads
  input event devices.
- Stops other brightness controllers on the same LED (sets trigger `none`).
- Don’t run two writers on the same LED at once (e.g. this + `kbd-net-pulse`).
- RGB quality depends on your kernel driver; some “RGB” boards only expose mono.

---

## License / credit

Personal utility script for Linux keyboard backlights. Copy freely, tweak
the defaults for your laptop, and keep the README next to the binary when
you ship it to another machine.
