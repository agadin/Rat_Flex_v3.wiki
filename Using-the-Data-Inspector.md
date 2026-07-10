The **Data Inspector** is where you review, plot, crop, and export a saved trial. It reads
trials from the `data/` folder (each trial is a folder like `20250328_6449_01`) and turns the
CSV inside into plots and statistics.

> Works the same on the Raspberry Pi and in **detached (viewer) mode** on Mac/Windows. In
> detached mode the layout is tuned for a laptop screen: the tables sit full‑width **below**
> the plots so you never have to scroll them sideways. See
> [Quick Start — Mac / Windows (Detached Mode)](https://github.com/agadin/Rat_Flex_v3/wiki/Getting-Started-Mac-Windows-(detached-mode)).

---

## Opening it

From the top navigation bar, click **Data Inspector** (the gauge/speedometer icon, between
*Protocol Builder* and *Settings*).

![Where the Data Inspector lives in the top nav](../img/datainspector_location.png)

If no trials exist yet, a popup offers **Return to Home Page** or **Upload Data**.

---

## Layout at a glance

| Area | What it is |
| --- | --- |
| **Left sidebar** | Inspector controls (trial picker + action buttons). |
| **Metadata line** | Parsed info from the trial's `information.txt` (created date, duration, steps, animal, arm). |
| **Plots** | Angle vs. Force, Force distribution by step, Force & direction over time. |
| **Stats tables** | General statistics + a detailed per‑step table. |
| **Step checkboxes** | Toggle which protocol steps are included in the plots/tables. |

---

## 1. Pick a trial

Use the **trial drop‑down** in the sidebar. Trials are listed from the `data/` folder, sorted
by date → animal → trial number (e.g. `20250328_6449_01`). Selecting one loads it immediately.

The **metadata line** above the plots shows what was parsed from the folder's
`information.txt` — *Created on*, *Total time*, *Total steps*, *Animal ID*, *Selected arm*.

### Loading an arbitrary CSV

Click **Upload CSV** to open any `.csv` from anywhere on disk. It's copied into
`data/imported/` and loaded as the trial named **imported**. (Uploading again replaces it.)

> **CSV format expected:** columns in this order —
> `Time, Angle, Force, raw_Force, Motor_State, Direction, Protocol_Step`.

---

## 2. Read the plots

Three figures are generated:

1. **Angle vs. Force** — force (Newtons) against joint angle (degrees). The primary
   range‑of‑motion / resistance view.
2. **Force Distribution by Protocol_Step** — a box plot showing the spread of force within
   each step.
3. **Force and Direction Over Time** — force over time with motor direction shaded underneath.

> **Units:** RatFlex logs and plots **force in Newtons**. It does **not** compute torque — there
> is no moment‑arm conversion in the software. If you need torque, multiply force by your
> fixture's moment‑arm length in your own downstream analysis.

> **Detached mode tip:** the Angle‑vs‑Force plot is drawn a little narrower on Mac/Windows so
> the tables below get the full window width. Resize the window (drag any edge) and the plots
> and tables reflow to fit.

---

## 3. Read the statistics tables

**General Statistics** — one‑glance summary: created‑on, total duration, total steps, total
data points, max/min force, max/min angle, and number of cycles.

**Detailed Statistics** (scrollable, per protocol step):

| Column | Meaning |
| --- | --- |
| `Protocol_Step` | The step number (odd steps = active motion). |
| `RoM` | Range of motion for that step (|last − first| angle). |
| `Final Angle` | Angle at the end of the step. |
| `Points in IQR` | Number of force samples within the inter‑quartile range. |
| `Angle Diff in IQR` | Angle change across the IQR portion. |
| `Slope IQR to Last` | Force/angle slope from the IQR edge to the step's end. |

A **Summary** row (mean | std) and **Average** rows are appended, and the table is also written
to `data/custom_data.csv` when it renders.

> In detached mode this table spans the full window width, so all six columns fit without
> sideways scrolling. On the Pi it sits beside the plots as before.

---

## 4. Filter by step (checkboxes)

Below the plots are checkboxes — one per odd `Protocol_Step`, plus **Remove Wait**. Toggling
them re‑filters the data and **re‑renders the plots and tables** to only the selected steps.
`Remove Wait` drops the even (wait/hold) steps so you see just the active motions.

---

## 5. Crop with the step slider

A **draggable slider** at the bottom lets you scrub through protocol steps; each notch maps to
one step. As you drag, the displayed data is cropped to that step. Once you've moved the
slider, the **Download Cropped Data** button becomes enabled.

---

## 6. Export

| Button | What it does |
| --- | --- |
| **Save All Figures** | Renders every plot (and tables) to PNG in `data/<trial>/screenshots/` at 300 DPI. |
| **Download Cropped Data** | Saves the currently cropped selection to a new `.csv` (enabled after you move the slider). |

Individual figures can also be saved from their own save buttons.

---

## Where data lives

```
data/
  20250328_6449_01/          # one trial folder (date_animal_trial)
    <trial>.csv              # the raw log
    information.txt          # metadata shown in the header line
    screenshots/             # created by "Save All Figures"
  imported/                  # holds the last CSV opened via "Upload CSV"
  custom_data.csv            # detailed-stats table, rewritten on each render
```

---

## Troubleshooting

| Symptom | Fix |
| --- | --- |
| **“No Trials Found”** | `data/` is empty — run a protocol on the device or use **Upload CSV**. Copy trial folders from the Pi if analysing on a laptop. |
| **Tables need sideways scrolling** | Update to the latest build — detached mode now places tables full‑width below the plots. Resize the window wider if still tight. |
| **Metadata shows “Unknown”** | The trial folder has no `information.txt`, or it lacks the `Created on:` line. Plots still work. |
| **Plot looks squished** | Drag the window larger; plots and tables reflow to the new size. |
| **Upload does nothing** | Make sure you picked a `.csv` with the expected column order (see §1). |
</content>