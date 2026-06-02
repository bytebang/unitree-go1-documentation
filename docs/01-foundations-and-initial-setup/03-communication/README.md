# Communication Setup

This section documents how to establish communication between a host PC and the Unitree Go1, including WiFi, Ethernet, SSH access, IP addresses, and known network limitations.

Status: draft, based on laboratory testing and available documentation.

# Basic Operation

## Purpose

This section explains how to safely operate the Unitree Go1 using the included remote controller.

It covers:

* Basic safety checks before operation.
* Battery and startup procedure.
* Remote controller startup.
* Basic movement modes.
* Safe stopping and shutdown.
* Common operation problems.

This section is intended for new users who need a practical first introduction to operating the robot safely.

---

## Relevant References

### Online References

* [Unitree Go1 Edu - Get Started](https://unitree-docs.readthedocs.io/en/latest/get_started/Go1_Edu.html)

  Official Unitree documentation for the Go1 Edu platform. Useful for basic startup, access, and first-use information.

* [Quadruped Go1 Documentation - Operation](https://www.docs.quadruped.de/projects/go1/html/operation.html)

  Practical reseller documentation focused on operating the robot.

* [Trossen Robotics Go1 Getting Started](https://docs.trossenrobotics.com/unitree_go1_docs/getting_started.html)

  Beginner-friendly getting started guide for the Unitree Go1.

### Local Repository References

* [Go1 Quick Guide](../../../references/manuals/go1_quick_guide.pdf)

  Local quick reference used for startup, battery handling, charging, and basic remote control operation.

* [Go1 User Manual](../../../references/manuals/go1_user_manual.pdf)

  Local user manual used for safety warnings, startup and shutdown, joystick behavior, robot modes, and abnormal situation handling.

---

## Safety Notes Before Operating

Before turning on the robot, always check the following:

1. Use the robot in an open and flat area.
2. Keep the robot away from people, obstacles, stairs, water, and fragile objects.
3. Make sure the floor is not slippery.
4. Do not operate the robot on ice, wet surfaces, thick carpet, soft foam, or unstable ground.
5. Do not lift the robot after switching to sport or walking mode.
6. Make sure the robot battery and remote controller are sufficiently charged.
7. Keep the robot within sight at all times.
8. Avoid sudden joystick movements during first use.
9. Do not run custom programs while also controlling the robot manually unless the interaction is understood.
10. When testing developer software, use a safe area and physical protection if available.

> Warning: The robot may fall or move unexpectedly if it is operated incorrectly, if the battery is low, or if software commands conflict with remote controller input.

---

## Pre-Operation Checklist

Before starting the robot:

* [ ] The robot is placed on flat ground.
* [ ] The legs are correctly positioned and not trapped under the body.
* [ ] The battery is inserted correctly.
* [ ] The battery is sufficiently charged.
* [ ] The remote controller is charged.
* [ ] The working area is clear.
* [ ] No cables, tools, or objects are near the robot legs.
* [ ] The user knows how to stop or lock the robot.

---

## Battery Check

The Go1 battery has four LED indicators.

To check the battery level:

1. Make sure the battery is installed or available.
2. Short press the battery power button once.
3. Read the LED indicators.

General interpretation:

| LED Status |                               Approximate Battery Level |
| ---------- | ------------------------------------------------------: |
| 4 LEDs     |                                        High / near full |
| 3 LEDs     |                                             Medium-high |
| 2 LEDs     |                                                  Medium |
| 1 LED      |                                                     Low |
| 0 LEDs     | Empty or charging complete, depending on charging state |

If the battery level is low, charge it before operating the robot.

> Recommendation: Do not begin development or walking tests with a low battery.

---

## Starting Position

Before powering on the robot:

1. Place the robot on a flat surface.
2. Make sure the body is level.
3. Make sure the legs are folded correctly and not blocked.
4. Keep people and objects away from the robot.

The robot should be stable and placed in its correct startup position before pressing the power button.

---

## Powering On the Robot

To power on the Unitree Go1:

1. Locate the power button on the robot battery.
2. Press the button once briefly.
3. Press the button again and hold it for more than 2 seconds.
4. Wait for the robot to boot.

Expected behavior:

* The battery indicator turns on.
* The robot starts its power-on self-test.
* The robot may make fan or startup sounds.
* If the self-test succeeds, the robot stands up.
* After approximately one minute, the robot can be controlled with the remote controller.

If the robot does not stand up, power it off safely and check:

* Body placement.
* Battery charge.
* Leg position.
* Ground conditions.
* Possible cable or mechanical obstruction.

---

## Powering On the Remote Controller

To power on the handheld remote controller:

1. Locate the power button on the controller.
2. Press the button once briefly.
3. Press the button again and hold it for more than 2 seconds.
4. Wait for the controller to turn on.

Expected behavior:

* The controller emits a beep.
* Indicator lights turn on.
* The controller links to the robot automatically if the robot is powered on and within range.

To power off the controller, use the same short press + long press sequence.

---

## Basic Remote Controller Operation

The Go1 remote controller is used to control robot posture, walking, rotation, and operation modes.

### Unlock / Stand Control

Use:

```text
L2 + A
```

This command is used to lock or unlock the robot and switch between standing and lying-related postures depending on the current state.

Use this command before moving or carrying the robot.

### Enter Walking Control

Press:

```text
START
```

Depending on the current state, pressing `START` can unlock the robot or move it into walking control.

In walking control:

* The left joystick controls translation.
* The right joystick controls body orientation or rotation.

### Basic Joystick Behavior

| Control                        | Function                                       |
| ------------------------------ | ---------------------------------------------- |
| Left joystick forward/backward | Move forward/backward                          |
| Left joystick left/right       | Move left/right                                |
| Right joystick left/right      | Rotate left/right                              |
| Right joystick up/down         | Adjust body/head orientation depending on mode |

Move the joysticks slowly at first. Increase speed only after becoming familiar with the robot behavior.

---

## Basic Operation Sequence

Use this sequence for a normal basic operation session.

### 1. Prepare the Area

* Clear the floor.
* Keep people away.
* Make sure the robot has at least a few meters of free space.
* Avoid slopes, stairs, wet floors, and loose objects.

### 2. Insert and Check the Battery

* Insert the battery correctly.
* Check the battery LEDs.
* Do not use the robot if the battery is critically low.

### 3. Power On the Robot

Use:

```text
Short press + long press on the battery power button
```

Wait until the robot finishes booting.

### 4. Power On the Remote Controller

Use:

```text
Short press + long press on the controller power button
```

Wait for the controller to connect.

### 5. Unlock the Robot

Use:

```text
L2 + A
```

The robot should stand or enter a controllable state.

### 6. Enter Walking Mode

Press:

```text
START
```

The robot enters walking control.

### 7. Move Carefully

Use the joysticks gently.

Recommended first tests:

1. Move forward slowly.
2. Stop.
3. Move backward slowly.
4. Stop.
5. Rotate left slowly.
6. Rotate right slowly.
7. Stop.

### 8. Stop the Robot

Return both joysticks to the center position.

If needed, use:

```text
L2 + A
```

to lock or change posture.

---

## Emergency / Low-Power Stop

The combination:

```text
L2 + B
```

can place the robot into a damping or low-power state, depending on the current mode.

Use this carefully. The robot may lower itself or collapse into a safer non-walking state.

> Warning: Avoid using emergency-style stops unless necessary. Sudden loss of support may cause the robot to fall or hit the ground.

---

## Safe Shutdown Procedure

Before shutting down:

1. Stop moving the robot.
2. Make sure the robot is on level ground.
3. Put the robot into a safe prone or low posture.
4. Make sure the robot is stable.
5. Turn off the battery using the short press + long press sequence.

General shutdown sequence:

1. Stop joystick movement.
2. Use the controller to bring the robot into a safe posture.
3. Confirm that the robot is stable and not standing unsupported in an unsafe way.
4. Short press the battery power button once.
5. Long press the battery power button for more than 2 seconds.
6. Confirm that the battery indicators turn off.

---

## Charging Notes

### Robot Battery

To charge the robot battery:

1. Remove the battery from the robot.
2. Connect the charger to AC power.
3. Connect the battery to the dedicated Unitree charger.
4. Wait until charging is complete.
5. Disconnect the battery and charger.

Important notes:

* Use only the Unitree charger.
* Do not charge immediately after heavy robot use if the battery is hot.
* Let the battery cool down first.
* Do not charge near flammable materials.
* Do not use damaged or swollen batteries.
* Do not insert or remove the battery while it is powered on.

### Remote Controller

The remote controller can be charged using a USB-C cable connected to the charger.

---

## Common Problems and Quick Fixes

| Problem                            | Possible Cause                                  | Suggested Action                                        |
| ---------------------------------- | ----------------------------------------------- | ------------------------------------------------------- |
| Robot does not power on            | Battery is empty or not inserted correctly      | Check battery LEDs and reinstall battery                |
| Robot does not stand up            | Startup self-test failed                        | Check body placement and restart                        |
| Controller does not connect        | Controller is off, low battery, or out of range | Charge and restart the controller                       |
| Robot does not respond to joystick | Robot is locked or not in walking mode          | Press `START` or use `L2 + A`                           |
| Robot moves too fast               | Joystick input is too strong                    | Use smaller joystick movements                          |
| Robot becomes unstable             | Slippery floor, obstacle, or too much speed     | Stop, reduce speed, move to flat ground                 |
| Robot battery is low               | Battery near empty                              | Stop operation and charge                               |
| Robot is difficult to stop         | User is unfamiliar with controller mode         | Return joysticks to center and use safe posture command |

---

## Beginner Practice Routine

For first-time users, use this simple routine:

1. Power on the robot.
2. Power on the controller.
3. Unlock the robot.
4. Enter walking mode.
5. Move forward slowly for one second.
6. Stop.
7. Move backward slowly for one second.
8. Stop.
9. Rotate left slowly.
10. Stop.
11. Rotate right slowly.
12. Stop.
13. Put the robot into a safe posture.
14. Shut down the robot.

Do not test fast running or advanced movements during the first session.

---

## Validation Checklist

This section is complete when the user can:

* [ ] Power on the robot safely.
* [ ] Power on the remote controller.
* [ ] Verify that the robot and controller are connected.
* [ ] Unlock the robot.
* [ ] Enter walking mode.
* [ ] Move the robot forward and backward slowly.
* [ ] Rotate the robot slowly.
* [ ] Stop the robot.
* [ ] Place the robot into a safe posture.
* [ ] Shut down the robot safely.
* [ ] Charge the battery and controller correctly.

---

## Open Questions

The following items should be validated or improved during future laboratory sessions:

* Confirm the exact remote controller behavior for the available Go1 version.
* Confirm whether all controller combinations behave the same across firmware versions.
* Add photos or screenshots of the correct startup position.
* Add a short video or image sequence for startup and shutdown.
* Verify the safest emergency stop behavior in the laboratory setup.
* Document any differences between the official manual and the actual robot behavior.
