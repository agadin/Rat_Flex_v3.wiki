# Quick Start — Mac / Windows (Detached Mode)

> **Detached mode** runs the RatFlex GUI as a **hardware‑free data viewer** on a laptop or
> desktop. It loads and plots trials saved by the device (from the `data/` folder) but never
> touches the stepper motor, GPIO, load cell, or serial port. Use it to inspect, plot, crop,
> and export data away from the Raspberry Pi.
>
> On a real Raspberry Pi the app auto‑switches to full hardware mode (--detached flag if needed to manually trigger it)
> device behaviour.

---

## What runs where

| Component | Raspberry Pi (device) | Mac / Windows (detached) |
| --- | --- | --- |
| `main.py` (GUI / viewer) | ✅ full mode | ✅ **viewer‑only** |
| `protocol_runner.py` (motor / GPIO / load cell) | ✅ runs | 🚫 never started |
| Redis (coordination) | ✅ required | ✅ required (local, empty is fine) |

You only ever run **`main.py`** on Mac/Windows. The protocol runner is the hardware side and
is intentionally blocked in detached mode.

---

## 1. Prerequisites

- **Python 3.10+** (3.12 recommended).
- **Redis** (a local server; the GUI coordinates through it even when idle).
- The RatFlex repo cloned locally.

### macOS

```bash
# Homebrew: https://brew.sh
brew install redis
brew services start redis        # starts now and on every login
redis-cli ping                   # -> PONG
```

### Windows

Redis isn't native to Windows; use one of:

- **WSL2 (recommended):** `sudo apt install redis-server && sudo service redis-server start`
- **Memurai** (Redis‑compatible for Windows): <https://www.memurai.com>
- **Docker Desktop:** `docker run -d -p 6379:6379 redis`

Verify it's up: `redis-cli ping` → `PONG`.

---

## 2. Install Python dependencies

From the repo root:

```bash
# (optional) isolate in a virtual environment
python -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate

# Viewer dependencies (these are the ones main.py actually needs)
pip install customtkinter redis seaborn psutil CTkMessagebox \
            opencv-python pillow matplotlib pandas numpy
```

> **Do not** install `lgpio` on Mac/Windows — it is a Raspberry Pi GPIO library and won't
> build. It's only used by the device‑side hardware code, which detached mode never imports.

---

## 3. Launch the viewer

```bash
python main.py
```

On any non‑Pi host this prints:

```
Detached (viewer-only) mode: hardware features disabled.
```

and the window title reads **“RatFlex — Detached Viewer.”**

Want to force detached mode explicitly (e.g. on a Linux dev box that isn't a Pi, or just to be
safe)?

```bash
python main.py --detached
```

`--detached` guarantees the hardware runner is never spawned. On Mac/Windows it's already the
default, so the flag is optional there.

### The window is resizable

Drag any edge or corner to resize. It opens centered and is clamped to fit your screen (handy
on laptops), with a minimum size so the layout never collapses.

---

## 4. Load and view your data

The device saves each trial as a folder under **`data/`**, e.g.
`data/20250131_6412_01/` containing a `.csv`. To view it:

1. Go to the **Inspector** tab.
2. Pick a trial folder from `data/` (or use the manual **CSV upload** to open any `.csv`).
3. The GUI reads the CSV with these columns:

   ```
   Time, Angle, Force, raw_Force, Motor_State, Direction, Protocol_Step
   ```

4. You get:
   - **Angle vs. Force** — plots the `Force` column in **Newtons (N)**.
   - **Force distribution by protocol step** (box plot).
   - **Force & direction over time.**
5. Use the **range slider** at the bottom to crop the displayed window (each notch is a
   protocol step). Save individual figures, or **download cropped data** to a new `.csv`.

> **Note on units:** RatFlex logs and plots **force in Newtons**. It does not compute torque —
> there is no moment‑arm conversion in the software. If you need torque, multiply force by your
> fixture's moment‑arm length in your own analysis.

---

## 5. Getting data from the device onto your laptop

Copy the trial folder(s) from the Pi's `data/` directory into this repo's `data/` directory.
Any standard transfer works:

```bash
# Example: pull everything from the Pi over SSH
scp -r pi@<PI_ADDRESS>:~/Rat_Flex_v3/data/ ./data/
```

Then relaunch (or re‑open the Inspector) and the new trials appear in the list.

---

## Troubleshooting

| Symptom | Cause | Fix |
| --- | --- | --- |
| Window closes instantly / `FileNotFoundError: /shared_data` | Old build without the standalone shared‑memory fix | Pull latest `main.py` — the viewer now creates its own shared‑memory block. |
| `redis.exceptions.ConnectionError` | Redis server not running | Start it (`brew services start redis`, `service redis-server start`, or Docker). |
| `ModuleNotFoundError: lgpio` | You tried to run the **device** code on a laptop | Only run `main.py` on Mac/Windows; never `protocol_runner.py`. |
| Window opens huge / off‑screen | Very small display | It auto‑clamps to your screen; drag it back into view or resize. |
| No trials listed | `data/` is empty | Copy trial folders from the Pi (see §5). |

---

## One‑time setup, recapped

```bash
# macOS
brew install redis && brew services start redis
pip install customtkinter redis seaborn psutil CTkMessagebox opencv-python pillow matplotlib pandas numpy
python main.py            # opens the resizable detached viewer
```

That's it, load a trial from `data/`, crop, and export.
