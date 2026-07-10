Every trial RatFlex runs is saved as its own folder inside `data/`. This page explains the
**folder naming scheme**, the **files inside each trial**, and the **CSV column format**, with
real examples.

---

## Where it lives

All trials are written under the repo's `data/` directory:

```
Rat_Flex_v3/
└── data/
    ├── 20250131_6548_01/        ← one trial
    ├── 20250131_6548_02/        ← another trial (same animal, same day)
    ├── 20250328_6449_01/
    ├── imported/                ← holds the last CSV opened via "Upload CSV"
    └── custom_data.csv          ← detailed-stats table, rewritten each render
```

When you view a trial in the [Data Inspector](Using-the-Data-Inspector), it reads from here.

---

## Folder naming scheme

Each trial folder is named:

```
YYYYMMDD_ANIMAL_TT
```

| Part | Meaning | Example |
| --- | --- | --- |
| `YYYYMMDD` | Date the trial was run | `20250328` → 28 Mar 2025 |
| `ANIMAL` | Animal ID | `6449` |
| `TT` | Trial number **for that animal on that day** (zero-padded, starts at 01) | `01`, `02`, `03` … |

**Example:** `20250328_6449_01` = animal **6449**, sampled on **2025-03-28**, **trial 1** of that session.

### Reading a session vs. a trial

- A **trial** = one folder = one run of a protocol.
- A **session** = all the trials for the same `(date, animal)`. Multiple trials on the same day
  are separate folders that share the `DATE_ANIMAL` prefix and differ only in `TT`:

  ```
  20250328_6449_01     ┐
  20250328_6449_02     ┘  → one session for animal 6449 on 2025-03-28 (2 trials)
  ```

So to count "how often an animal was sampled," group by `DATE_ANIMAL` and ignore `TT`.

### Optional variants you may see

| Variant | What it means |
| --- | --- |
| `YYYYMMDD_NAME_ANIMAL_TT` | A **provided name** was entered when the trial was created (extra token before the animal ID). Most trials have no name, so this token is often absent. |
| `..._ANIMAL_2_TT` (e.g. `20250425_6450_2_01`) | A **same-day re-test**: a second session for the same animal on the same date. Treat the animal as the base ID (`6450`) — the `_2` is a re-test marker. |
| `imported/` | Not a trial. Created by **Upload CSV**; holds the single CSV you last opened manually. |

> Folders are sorted in the Inspector by date → animal → trial number.

---

## What's inside a trial folder

A typical trial (`20250131_6548_01/`):

```
20250131_6548_01/
├── 20250131_None_6548_01.csv     ← the raw log (main data)
├── information.txt               ← human-readable trial metadata
├── variables.txt                 ← timestamped variable log
└── screenshots/                  ← only if you clicked "Save All Figures"
    ├── figure_1.png              (Angle vs. Force)
    ├── figure_2.png              (Force distribution by step)
    ├── figure_3.png              (Force & direction over time)
    ├── general_stats.png
    └── protocol_stats.png
```

> **Note on the CSV filename:** it follows `DATE_NAME_ANIMAL_TT.csv`. When no provided name was
> entered, the name slot is literally `None` — e.g. `20250131_None_6548_01.csv`. The folder name
> omits the `None`; the CSV filename keeps it.

> A stray `.DS_Store` may appear in folders touched on macOS — it's a Finder artifact, safe to
> ignore.

---

### `information.txt` — trial metadata

Plain-text summary shown at the top of the Data Inspector. Example:

```
Created on: 2025-01-31 09:35
Total time: 142.77000000000464
Total steps: 20
Animal ID: 6548
Selected arm: Right Arm
```

| Field | Meaning |
| --- | --- |
| `Created on` | Timestamp the trial started. |
| `Total time` | Duration of the run, in seconds. |
| `Total steps` | Number of protocol steps executed. |
| `Animal ID` | The animal sampled. |
| `Selected arm` | Which arm/side was tested (`Left Arm` / `Right Arm`). |

---

### `variables.txt` — variable log

A timestamped, comma-separated log of variables entered for the trial. One line per variable:

```
2025-01-31 09:35:06, animal_id, 6548
```

Format: `TIMESTAMP, VARIABLE_NAME, VALUE`. If you entered optional metadata (weight, treatment
group, etc.), each appears on its own line here.

---

### The CSV — the actual measurements

The main data file. It has **no header row**; columns are, in order:

| # | Column | Meaning | Example |
| --- | --- | --- | --- |
| 1 | `Time` | Seconds since the trial started | `0.03` |
| 2 | `Angle` | Joint angle in degrees | `120.62` |
| 3 | `Force` | Load-cell force in **Newtons** (idle-zeroed) | `-0.0063` |
| 4 | `raw_Force` | Raw load-cell reading before zeroing | `0.1496` |
| 5 | `Motor_State` | `moving` or `idle` | `moving` |
| 6 | `Direction` | `forward`, `backward`, or `idle` | `backward` |
| 7 | `Protocol_Step` | Which protocol step this row belongs to | `1` |

**First rows of `20250131_None_6548_01.csv`:**

```
0.03,120.62176165803143,-0.0062749999999999195,0.149625,moving,backward,1
0.06,120.31088082901589,0.013538999999999968,0.16367999999999994,moving,backward,1
0.09,120.00000000000034,-0.0010179999999999634,0.15476,moving,backward,1
```

> **Force, not torque.** Columns 3–4 are **force in Newtons**. RatFlex does **not** compute
> torque anywhere — there is no moment-arm conversion in the software or the saved data. To get
> torque, multiply `Force` by your fixture's moment-arm length in your own analysis.

> **Odd vs. even `Protocol_Step`.** Odd steps are typically active motion; even steps are
> wait/hold periods. The Inspector's **Remove Wait** checkbox drops the even steps.

---

## Quick reference

```
data/<YYYYMMDD>_<ANIMAL>_<TT>/
   <YYYYMMDD>_<NAME|None>_<ANIMAL>_<TT>.csv   Time,Angle,Force,raw_Force,Motor_State,Direction,Protocol_Step
   information.txt                            Created on / Total time / Total steps / Animal ID / Selected arm
   variables.txt                              TIMESTAMP, VARIABLE_NAME, VALUE  (one per line)
   screenshots/                               PNGs, only if "Save All Figures" was used
```

- **Group by `DATE_ANIMAL`** (ignore trailing trial number) to count sampling sessions.
- **`_2` before the trial number** = a same-day re-test of that animal.
- **`imported/`** and **`custom_data.csv`** are Inspector working files, not trials.

See also: [Using the Data Inspector](Using-the-Data-Inspector) ·
[Quick Start — Mac / Windows (Detached Mode)](Quick-Start-Mac-Windows-Detached-Mode).
</content>