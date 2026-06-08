# Development Environment and Programming

## Purpose

This module documents the development environment and programming workflow for the Unitree Go1.

The goal is to help users prepare a host computer for development, understand the role of the Unitree SDK, run basic verification tests, and prepare a ROS2-based workflow through a communication bridge.

This module covers:

1. SDK and development environment setup.
2. Basic system verification tests.
3. ROS2 bridge concepts and examples.

---

## Validation Status

Status: **Documentation-based, partially supported by laboratory observations**

The development environment procedures in this module were not fully validated on the robot because the robot showed unstable power behavior and powered off unexpectedly during later laboratory sessions.

The following items were supported by laboratory observations:

* The host computer was able to connect to the robot network.
* SSH access to the Master node was validated using `pi@192.168.12.1`.
* SSH access to the Head Nano was validated using `unitree@192.168.123.13`.
* SSH access to the Body Nano was validated using `unitree@192.168.123.14`.
* Internal robot communication over the `192.168.123.x` network was observed.
* ROS/ROS2 availability checks were included in the pre-update diagnostic workflow.

The following items remain pending:

* Full SDK installation validation on the host PC.
* Running SDK examples against the live robot.
* Confirming ROS2 workspace build on the final development machine.
* Validating ROS2 bridge communication with the live robot.
* Confirming live robot topics, messages, and command interfaces.
* Testing motion-related examples on hardware.

Because of these limitations, all examples in this module should be treated as setup and validation templates until they are tested on a stable robot.

---

## Development Architecture Overview

The recommended development workflow uses a host computer connected to the Unitree Go1 network.

```text
Host PC
  |
  | Robot WiFi network
  |
192.168.12.x
  |
Robot Access Point
192.168.12.1
  |
Master Node
192.168.123.161
  |
Internal Robot Network
  |
Head Nano: 192.168.123.13
Body Nano: 192.168.123.14
Abdomen Nano: 192.168.123.15
```

The host computer is used to:

* Install development tools.
* Build SDKs and workspaces.
* Run test programs.
* Communicate with the robot over the network.
* Run ROS2 tools or bridge nodes.
* Collect logs and debugging output.

The robot should not be modified directly unless backups exist and the procedure has been reviewed.

---

## Recommended Host PC Environment

A Linux-based development environment is recommended.

Suggested environment:

```text
Ubuntu 20.04 or Ubuntu 22.04
Python 3
CMake
Git
GCC / G++
ROS2
Unitree SDK
Colcon workspace
```

If using macOS or Windows, users should consider:

* A Linux virtual machine.
* Docker container.
* Remote Ubuntu workstation.
* Dual boot Linux installation.

For robot development, Linux is preferred because ROS2, CMake, networking tools, and SDK dependencies are easier to configure and debug.

---

## Recommended Folder Structure on Host PC

Create a dedicated development folder:

```bash
mkdir -p ~/go1_development
cd ~/go1_development
```

Recommended structure:

```text
~/go1_development/
├── sdk/
├── ros2_ws/
├── tests/
├── logs/
└── notes/
```

Purpose of each folder:

| Folder     | Purpose                                         |
| ---------- | ----------------------------------------------- |
| `sdk/`     | Unitree SDK repositories and low-level examples |
| `ros2_ws/` | ROS2 workspace                                  |
| `tests/`   | Basic scripts and verification examples         |
| `logs/`    | Output from test runs                           |
| `notes/`   | Setup notes and troubleshooting records         |

---

## Required Safety Preparation

Before running examples against the robot:

1. Read the communication setup documentation.
2. Confirm the host computer can ping the robot.
3. Confirm SSH access to the Master node.
4. Confirm the robot is safely positioned.
5. Make sure the robot is not walking unexpectedly.
6. Make sure backups exist.
7. Do not run motion examples until the command behavior is understood.
8. Start with read-only or state-reading examples first.

Relevant previous sections:

```text
docs/01-foundations-and-initial-setup/03-communication/
docs/02-safety-maintenance-and-recovery/01-backups/
docs/02-safety-maintenance-and-recovery/03-safe-updates/
```

---

## Section 1: SDK Setup

The SDK setup section documents how to prepare the host PC for Unitree Go1 development.

It should include:

* Installing required Linux packages.
* Creating a development folder.
* Cloning or copying the Unitree SDK.
* Building the SDK with CMake.
* Understanding where example programs are located.
* Recording the installed version or commit.
* Avoiding untracked changes to SDK code.

Location:

```text
docs/03-development-environment-and-programming/01-sdk-setup/
```

Validation status:

```text
Documentation-based.
Not fully validated on the live robot because of robot instability.
```

---

## Section 2: Basic Tests

The basic tests section documents simple checks to verify that the system is ready for development.

It should include:

* Host network checks.
* Ping tests.
* SSH tests.
* SDK build checks.
* ROS2 command availability checks.
* Safe read-only tests.
* Logging test results.

Location:

```text
docs/03-development-environment-and-programming/02-basic-tests/
```

Recommended test order:

1. Test host network.
2. Test ping to `192.168.12.1`.
3. Test SSH to the Master node.
4. Test internal node visibility.
5. Test SDK build.
6. Test ROS2 installation.
7. Only then attempt robot communication examples.

Validation status:

```text
Network and SSH tests were partially validated.
SDK and ROS2 runtime tests remain pending.
```

---

## Section 3: ROS2 Bridge

The ROS2 bridge section documents how to prepare a ROS2 workflow for the Unitree Go1.

It should include:

* Purpose of the ROS2 bridge.
* ROS2 workspace structure.
* Required dependencies.
* Build process with `colcon`.
* Example launch or run commands.
* Expected topics.
* Safe testing strategy.
* Known limitations.

Location:

```text
docs/03-development-environment-and-programming/03-ros2-bridge/
```

Important note:

```text
The ROS2 bridge was not validated against the live robot during laboratory testing.
```

The documentation should clearly separate:

* Documentation-based setup.
* Expected behavior.
* Pending live robot validation.

---

## Basic Development Workflow

Recommended workflow for development:

```text
1. Connect host PC to robot WiFi.
2. Verify ping to 192.168.12.1.
3. Verify SSH access to pi@192.168.12.1.
4. Confirm robot is safe and stable.
5. Build SDK or ROS2 workspace on the host PC.
6. Run non-motion tests first.
7. Record logs and outputs.
8. Only run motion-related examples after review.
```

---

## Commands Commonly Used During Development

Network checks:

```bash
ping -c 4 192.168.12.1
ssh pi@192.168.12.1 "hostname; date; ip -br a"
```

Check ROS2 installation:

```bash
ros2 --help
ros2 topic list
```

Check build tools:

```bash
git --version
cmake --version
gcc --version
g++ --version
python3 --version
```

Create a ROS2 workspace:

```bash
mkdir -p ~/go1_development/ros2_ws/src
cd ~/go1_development/ros2_ws
colcon build
```

Source a ROS2 workspace:

```bash
source install/setup.bash
```

---

## Testing Philosophy

Start with safe tests.

Preferred first tests:

* Build checks.
* Version checks.
* Network checks.
* Read-only state checks.
* Topic listing.
* Message echoing.
* Logging.

Avoid as first tests:

* Walking commands.
* Velocity commands.
* Posture commands.
* Service restarts.
* Firmware updates.
* System-wide package updates.

---

## Documentation Notes

Every development setup should record:

```text
Date:
Host PC:
Operating system:
ROS2 distribution:
SDK source:
SDK commit:
Workspace path:
Robot IP:
Test performed:
Result:
Known issues:
```

This makes the setup reproducible for future users.

---

## Known Limitations

The following limitations affected this module:

* The robot powered off unexpectedly during later laboratory testing.
* Full SDK examples were not validated on live hardware.
* ROS2 bridge communication was not validated on live hardware.
* Stable external internet access from the robot was not available.
* Abdomen Nano SSH access remained pending due to unavailable credentials.
* Camera integration with ROS2 remains conceptual at this stage.

---

## Current Module Status

```text
SDK setup: documentation-based, pending live validation.
Basic tests: network and SSH partially validated; SDK/ROS2 tests pending.
ROS2 bridge: documentation-based, pending live validation.
Motion examples: not tested by design for safety.
```

---

## Recommended Next Step

After creating this module, continue with:

```text
docs/03-development-environment-and-programming/01-sdk-setup/
```

That section should provide the detailed setup commands for preparing the development environment.
