# Powering On the Device
1. Locate the RatFlex system on the lab bench, ensuring it is on a stable, level surface to prevent vibration during testing.
2. Find the Waveshare power switch on the side of the unit, labeled “ON/OFF.”
3. Flip the switch to “ON.”

![Image of Waveshare hat with a red arrow showing the power switch](https://raw.githubusercontent.com/agadin/Rat_Flex_v3/refs/heads/main/img/wavesharehat_power.png)
* You should immediately see a red LED indicator light up, confirming the unit has power.
* If the light does not appear, check the power cable connections to the Raspberry Pi and power supply.

4. Wait for the Raspberry Pi to fully boot into the desktop environment.
* This may take 30–45 seconds.
* You should see the Raspberry Pi desktop interface with various icons, including the RatFlex application icon.


# Checking Wiring and Platform Integrity
1. Inspect the limit switch wiring:
* Signal wires should connect to GPIO pins 5 and 6 on the Raspberry Pi (pin 5 is the left limitswitch, pin 6 is the right limit switch when facing the device).
* Ground wires should connect to the appropriate ground pins on the GPIO header.
* Check that jumper wires are firmly seated and are not loose.
2. Confirm that the Waveshare HAT board is securely connected to the Raspberry Pi’s GPIO header with no bent pins.
3. Visually inspect the RatFlex testing platform:
4. Ensure the 3D printed platform is clean.
5. Check that the limit switches and the wheel are properly aligned and unobstructed.
6. Grease up the guide rods and threaded screw before each day of device usage.
[Labeled picture of Rat Flex showing guide rods and threaded screw location]()

# Launching the Software
1. On the Raspberry Pi desktop, locate the RatFlex software icon (often named “RatFlex” or with a test icon).

![Ratflex Icon](https://raw.githubusercontent.com/agadin/Rat_Flex_v3/refs/heads/main/img/ratfav.png)

2. Double-click the icon to open the program.
3. Wait for the software to load to its main interface, displaying:

![Ratflex Home Screen](https://raw.githubusercontent.com/agadin/Rat_Flex_v3/refs/heads/main/img/ratflexhomescreen.png)

# Preparing the Animal
1. Check the iso cart to make sure:
* the iso regulator is completely filled up to the line withb iso (if not completely full, fill to line using provided iso)
* Check the tubing from the oxygen tank to the regulator to the box/nose cone is completely connected
2. Open the valve to the induction chamber (labeled Box) open so that the handle is in line with the tubing (perpendicular =closed).
3. Close the valve to the nose cone (labeled Nose) by tuning the handle perpendicular to the tubing.
* if both valves are closed the tubes will pop off
4. Open the oxygen tank all the way using the key.
5. Set oxygen flow to 2.5 L/min using the and isoflurane concentration to 4% for induction by depressing small tan button to unlock the dial out of the zero position.
6. Place the rat into the isoflurane induction chamber connected to the iso cart.
7. Observe the animal for 10–30 seconds until it shows signs of anesthesia:
* Slowed breathing
* Loss of righting reflex (seen by titling over the box)
* Reduced response to gentle toe pinch.
8. Once anesthetized, perform the next steps quickly:
* 
* Switch the Nose valve to Open
* Switch the Box Valve to Closed
* Turn Iso to 2-3% (**Very Important to turn down ISO, leaving at 4% for >1 min has a great chance of severe injury including death to animal!**
* Gently transfer the animal to the RatFlex platform using proper handling to support the spine and limbs.
* Place the nose cone securely on the animal to maintain anesthesia during the procedure.
9. If animal begans waking up, increase ISO dosage temporally to 4% and turn back down to 2-3% when animal falls back asleep. 
10. Position the animal’s body along the platform on its back, ensuring:
* The spine is straight.
* Limbs are not twisted.
* The shoulder joint aligns with the actuator’s movement path.

# Device Calibration
1. With the animal on the platform but not yet hooked up, navigate to the RatFlex software and click the “Calibrate” button.

![Raflex Calibrate Button](https://raw.githubusercontent.com/agadin/Rat_Flex_v3/refs/heads/main/img/ratflexhomescreencalbirate.png)

2. The device will perform a calibration sequence:
* The actuator will move to its limit positions.
* Limit switches will be triggered to define mechanical limits.
* The device will calculate step speed and angle per step automatically
* calibration data overwrites old calibration (see Wiki on how to load and use old calibration data)
* Calibration will last 20–30 seconds.
* **Ensure the platform is clear during calibration to prevent obstruction.**


# Hooking Up the Animal
1. In the RatFlex software:
* Enter Rat ID, operator initials, and any protocol-specific parameters.
* Select “Left” or “Right” arm as needed (The device will automatically move to the default 90° elbow position for hook-up)
2. Using the candy cane tool:
3. Gently hook under the rat’s forearm (with the long end of the candy cane facing the wheel and the U always facing down).
4. Align the elbow with the actuator’s rotation center and (with the elbow hooked into the upside down U of the candy cane) insert the longer end into correct opening in the ramp.
* The shoulder always goes at the base of the ramp, while the elbow goes at the peak
5. Secure the wrist to the platform using provided Velcro  restraints, ensuring the anterior side of the forearm is facing up and the palm towards the body (not the head/feet).

![Arm Position Simple](https://raw.githubusercontent.com/agadin/Rat_Flex_v3/refs/heads/main/img/armpositionsimple.png)

6. Verify that the limb is not under tension and is at a natural 90° angle.
* If undertension/not at a 90°, slide the platform back and forth until the arm is positioned at 90° relative to itself

![Arm Positioning Overview](https://raw.githubusercontent.com/agadin/Rat_Flex_v3/refs/heads/main/img/RatHookedupsimple.png)

# Running the Protocol
1. In the software, select the desired testing protocol from the dropdown menu located in the left side bar of the home page under the text "Select a Protocol".
* Example: Flexion-Extension Sweep, Cyclical Loading, Static Hold.
2. Click the Run Protocol button
3. While running, confirm that:
* The animal remains stable and under appropriate anesthesia.
* The arm is moving correctly through the desired range.
* Data is logging (data should be populating on graph).
* Observe the procedure, ensuring no unexpected resistance or mechanical noise.

# Completing the Test
1. Once the protocol is complete, the device will remain in the arms final position.
2. Carefully unhook the animal’s wrist by undoing the velco strap.
3. Slide the candy cane tool up and out of teh platform to release the upper arm
4. If additional testing is needed on the opposite limb:
5. Rotate the animal 180° gently (keeping it on its back).
6. Repeat the calibration check if necessary.
7. Hook up the opposite arm following the same steps.
8. Once testing is finished:
* Remove the animal from the platform.
* Return it to the recovery area under warm conditions.
* Monitor until the animal regains sternal recumbency and responds to stimuli.


# Saving Data and Shutting Down
1. The RatFlex software automatically saves data in the data folder located in the RatFlex directory with timestamps and identifiers.
2. Transfer and back up the data (always do before powering off):
* Copy files to a USB drive.
* Or upload to cloud storage for safekeeping and analysis.
3. To power off:
* Navigate to the Raspberry Pi desktop and select “Shutdown.”
* Wait until the green activity light on the Raspberry Pi stops blinking.
* Flip the Waveshare power switch to “OFF.”


## Post-Test Cleanup
1. Wipe down the platform using 70% ethanol or appropriate disinfectant.
2. Check the wheel and limit switches for debris.
3. Verify anesthesia system is turned off (ISO set to 0% and oxygen tank closed by using key), and the induction chamber is cleaned.
4. Document:
* Rat ID
* Protocol performed
* Any complications or observations.