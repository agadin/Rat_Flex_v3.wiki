# Rat Flex Protocol Commands

Rat Flex reads commands line by line out of a .txt file specified by the user. The inputs are order sensitive. Below is an explanation of each available command as of version 2.0 .

---

## Command: `calibrate`
The `calibrate` command initializes and resets the system to a baseline state. The motor must be calibrated before any other commands can be sent, but does not have to be calculated for each protocol (but can be if user desires). The motor will always use the most recent calibration data unless the load_calibration command is ran (see [Load_calibration](## Command: `Load_calibration`) section for more details).

### Inputs
- **None**

**Example:**
```
calibrate
```

### Additional Notes
- This command can be ran at any time during the protocol. All commands after a calibrate command will use that calibration data until calibrate is ran again.

---

## Command: `Move_to_angle`

### Description
Moves a specified component to the given angle in degrees.

### Inputs
- **Angle** (Required): The target angle in degrees 
  - **Type**: Integer or Float
  - **Value**: [0 180]
- **Metric** : type of metric to calculate   
  - **Type**: String
  - **Value**: min_force, max_force, final_force, min_angle, max_angle, final_angle, final_time, start_time, or total_time
- **variable_name** (Required if Metric present): name to store calculated metric in.   
  - **Type**: String
  - **Value**: User's choice (case sensitive, no commas)

**Format**:
```
Move_to_angle: Angle, Metric, variable_name
```
**Examples**: 
```
Move_to_angle:45
```
Moves the arm to 45°. Automatically calculates the direction.

```
Move_to_angle: 170, min_force, variable_1
```
Moves the arm to 170°. Automatically calculates the direction. After moving calculated the minimum force (calibrated) and stores that value to the name that the user specifies. This string can be used in place of an input in later steps to retrieve the stored value.

### Additional Notes
- The command is case-sensitive and must be written as `Move_to_angle`.
- Angle can be a String which calls the value stored in that variable name (See User Variables Wiki Page and [Wait_for_user_input](##Wait_for_user_input) Section for more details on how to set and use variable names.
- This command will always go to the target angle regardless of the read force.


---

## Command: `wait`
Pauses the protocol for a specified number of seconds.

### Inputs
- **Duration** (Required): The time in seconds to wait.
  - **Type**: Integer or Float

**Format**:
```
wait: Duration
```

**Examples**: 
```
wait: 5
```
Waits 5 seconds.

```
wait: variable_2
```
Waits for variable_2 seconds.


### Additional Notes
- This will wait for the designated time specific by the integer or string.
- Data will be recorded at 30Hz in the .csv file.
- The force is calibrated by using an averaged zero force value taken during calibration when no movement is occuring.

---

## Command: `Load_calibration`
Loads a calibration file specified.

### Inputs
- **file_path** (Required): The time in seconds to wait.
  - **Type**: Integer or Float

**Format**:
```
Load_calibration: file_path
```

**Examples**: 
```
Load_calibration: ./calibration.txt
```
Loads the calibration.txt in the current working directory. Usually in the `Rat_Flex_V3` folder.

```
Load_calibration: /users/documents/
```
Loads the calibration.txt in the user's document's folder.


### Additional Notes
- `calibration.txt` is optional. If not provided at end of path, `calibration.txt` will be added automatically.
- All successive steps will use this calibration file going forward until `Load_calibration` or the `calibrate` command.
- This command is useful if the user wants a protocol to run on a calibration file made from a previous test.

---

## Command: `no_save`
Disables saving of the file to its own folder. Can be called at any time in the protocol.

### Inputs
- None

**Format**:
```
no_save:
```

### Additional Notes
- Used in the jog protocols
- Can be useful when testing new protocols and saving the data is not wanted

---
## Command: `Move_to_angle_jog`

Quick positioning move that **does not** record data.

### Inputs

* **Angle** (Required): Target angle in degrees.

  * **Type**: Integer, Float, or String (variable/expression)
* **Metric** (Optional): Metric to calculate after completing the move.

  * **Type**: String
  * **Value**: `min_force`, `max_force`, `final_force`, `min_angle`, `max_angle`, `final_angle`, `final_time`, `start_time`, or `total_time`
* **variable\_name** (Required if *Metric* present): Name to store the calculated metric.

  * **Type**: String (case‑sensitive, no commas)

**Format**:

```text
Move_to_angle_jog: Angle [, Metric , variable_name]
```

**Examples**:

```text
Move_to_angle_jog: 30
```

Positions the limb at 30 ° without creating a CSV or folder.

```text
Move_to_angle_jog: 45, final_force, align_force
```

Jog to 45 °, then capture the final calibrated force and store it under the variable name `align_force` (this one **will** write a single snapshot row).

### Additional Notes

* Uses the same step delay as `Move_to_angle` for precise control.
* Internally toggles `no_save`; the run re‑enables saving on the next command that writes data.
* Ideal for limb alignment, surgeon hand‑offs, or UI jogging between trials.

---

## Command: `Move_to_angle_fast`

High‑speed sweep with minimal overhead.

### Inputs

* **Angle** (Required): Target angle in degrees.

  * **Type**: Integer, Float, or String
* **MaxForce** (Optional): Abort threshold; motion stops if `force ≥ MaxForce` before reaching the angle.

  * **Type**: Float

**Format**:

```text
Move_to_angle_fast: Angle [, MaxForce]
```

**Examples**:

```text
Move_to_angle_fast: 90
```

Moves rapidly to 90 ° (≈ 1 ms per step).

```text
Move_to_angle_fast: 120, 0.4
```

Sweeps toward 120 ° but aborts early if force hits 0.4 N.

### Additional Notes

* Continuous force polling is disabled, reducing per‑step delay to **≈ 1 ms** (vs 7–10 ms in standard moves).
* Best for high‑speed cyclic loading when live force feedback is not essential.

---

## Command: `Move_to_angle_refast`

Configurable fast move giving control over **when** force is sampled and how long the sweep takes.

### Inputs

* **Angle** (Required): Target angle in degrees.

  * **Type**: Integer, Float, or String
* **Mode** (Optional): Sampling/timing strategy.

  * **Type**: String
  * **Value**: *(blank)*, `halfrate`, or `duration`
* **Target** (Required if *Mode = `duration`*): Desired move duration in seconds.

  * **Type**: Float

**Format**:

```text
Move_to_angle_refast: Angle [, Mode] [, Target]
```

**Examples**:

```text
Move_to_angle_refast: 135
```

Fastest possible move to 135 °, no force reads (same as `Move_to_angle_fast`).

```text
Move_to_angle_refast: 90, halfrate
```

Captures force every other step—≈ 2 ms per step—balancing speed and data density.

```text
Move_to_angle_refast: 45, duration, 0.5
```

Completes the sweep to 45 ° in exactly 0.5 s (custom step delay calculated automatically).

### Additional Notes

* **halfrate**: Reads force on odd steps only, doubling the sampling interval.
* **duration**: Calculates a per‑step delay so `total_move_time ≈ Target` (half‑step timing as in code).
* If *Mode* is left blank the command behaves exactly like `Move_to_angle_fast`.
* Use for synchronized recordings (e.g., video, EMG) where timing is critical but you still need a fast sweep.

---

### Example Protocol
```plaintext
calibrate
Move_to_angle:45
wait:5
Move_to_angle:135
wait:5
Move_to_angle:45
wait:5
Move_to_angle:135
wait:5
Move_to_angle:45
wait:5
Move_to_angle:135
wait:5
Move_to_angle:45
wait:5
Move_to_angle:135
wait:5
Move_to_angle:90
```

### Explanation of Example Protocol
1. **calibrate**: Initializes the system.
2. **Move_to_angle:45**: Moves to 45 degrees.
3. **wait:5**: Pauses for 5 seconds.
4. **Move_to_angle:135**: Moves to 135 degrees.
5. **wait:5**: Pauses for 5 seconds.
6. The sequence of movements and waits repeats multiple times.
7. **Move_to_angle:90**: Final movement to 90 degrees.

### Notes for Usage
- Ensure each command is on a new line.
- Maintain proper syntax for successful execution.
- Follow logical sequences for operations to avoid unexpected behavior.






