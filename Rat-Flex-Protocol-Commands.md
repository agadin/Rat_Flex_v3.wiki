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

---

For any questions or further clarifications, please contact the development team.

