# Rat Flex Protocol Commands

Rat Flex reads commands line by line out of a .txt file specified by the user. The inputs are order sensitive. Below is an explanation of each available command as of version 2.0 .

---

## Command: `calibrate`
The `calibrate` command initializes and resets the system to a baseline state. The motor must be calibrated before any other commands can be sent, but does not have to be calculated for each protocol (but can be if user desires). The motor will always use the most recent calibration data unless the load_calibration command is ran (see [Load_calibration](##load_calibration) section for more details).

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
Moves the arm to 170°. Automatically calculates the direction. After moving calculated the minimum force (calibrated) and stores that value 

### Additional Notes
- The command is case-sensitive and must be written as `Move_to_angle`.
- Angle can be a String which calls the value stored in that variable name (See User Variables Wiki Page and [Wait_for_user_input](##Wait_for_user_input) Section for more details on how to set and use variable names.


---

## Command: `wait`

### Description
Pauses the protocol for a specified number of seconds.

### Inputs
- **Duration** (Required): The time in seconds to wait.
  - **Type**: Integer or Float
  - **Example**: `wait:5`

### Additional Notes
- This command allows the system to stabilize or perform external actions during the wait period.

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

