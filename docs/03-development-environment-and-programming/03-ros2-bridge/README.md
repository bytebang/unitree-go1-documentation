# ROS2 Bridge

## Purpose

This section documents the recommended workflow for working with a ROS2 bridge for the Unitree Go1.

The goal of the ROS2 bridge is to connect the Unitree Go1 communication stack with a ROS2-based development workflow, allowing users to inspect robot state, exchange messages, and eventually integrate the robot with ROS2 tools, packages, and applications.

This section covers:

* What a ROS2 bridge is.
* Recommended workspace structure.
* Required setup.
* Build workflow.
* Safe launch strategy.
* Topic inspection.
* Read-only testing.
* Command-topic safety.
* Known limitations.
* Pending live validation steps.

---

## Validation Status

Status: **Documentation-based, pending live robot validation**

The ROS2 bridge was not fully validated against the live robot during laboratory testing.

The following items were supported by previous laboratory work:

* Host computer connection to the robot WiFi was validated.
* Ping to `192.168.12.1` was validated.
* SSH access to the Master node was validated using `pi@192.168.12.1`.
* SSH access to the Head Nano was validated using `unitree@192.168.123.13`.
* SSH access to the Body Nano was validated using `unitree@192.168.123.14`.
* Internal robot network structure was observed.
* ROS/ROS2 availability checks were included in diagnostic procedures.

The following items remain pending:

* Confirming the exact ROS2 bridge repository used by the project.
* Building the ROS2 bridge on the final development machine.
* Running the bridge while connected to the live robot.
* Confirming live ROS2 topics.
* Echoing read-only robot state topics.
* Validating command topics.
* Running motion-related ROS2 examples.

Important limitation:

```text
The robot showed unstable power behavior during later laboratory sessions and powered off unexpectedly.
```

Because of this, live ROS2 bridge testing remains pending.

---

## What Is a ROS2 Bridge?

In this project, a ROS2 bridge refers to a software layer that connects the Unitree Go1 communication interface with ROS2.

The bridge may perform tasks such as:

* Receiving robot state from the Go1.
* Converting robot data into ROS2 messages.
* Publishing robot state to ROS2 topics.
* Receiving ROS2 command messages.
* Converting ROS2 commands into the format expected by the robot SDK.
* Allowing ROS2 tools such as `ros2 topic`, `ros2 node`, and `rviz2` to interact with robot data.

Conceptually:

```text
Unitree Go1
  |
  | Unitree SDK / UDP / robot communication layer
  |
ROS2 Bridge
  |
  | ROS2 topics and messages
  |
ROS2 nodes, tools, visualization, control, logging
```

---

## Recommended Architecture

The recommended initial setup is to run the ROS2 bridge on the host PC, not directly on the robot.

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
```

Recommended approach:

```text
Host PC:
- ROS2 installed
- ROS2 workspace created
- ROS2 bridge built
- Bridge node executed from host PC

Robot:
- No system files modified
- No package updates required
- No services restarted
- Communication tested over network
```

This reduces risk because development changes stay on the host PC.

---

## Safety Rules

Before running any ROS2 bridge program:

* Confirm the robot is stable and powered safely.
* Confirm host PC connection to the robot WiFi.
* Confirm ping to `192.168.12.1`.
* Confirm SSH to the Master node.
* Do not run motion commands first.
* Do not publish to command topics until they are reviewed.
* Do not restart robot services.
* Do not update packages on the robot.
* Do not modify `wlan1`, because it is the robot access point interface.
* Start with read-only topics only.

Do not run these commands during ROS2 bridge testing:

```bash
sudo apt upgrade
sudo apt dist-upgrade
sudo apt full-upgrade
git pull
pip install --upgrade
sudo systemctl restart
sudo systemctl stop
sudo systemctl disable
sudo ip addr flush dev wlan1
sudo ifconfig wlan1 down
```

---

## Required Previous Sections

Before working with the ROS2 bridge, users should complete or review:

```text
docs/01-foundations-and-initial-setup/03-communication/
docs/02-safety-maintenance-and-recovery/01-backups/
docs/02-safety-maintenance-and-recovery/03-safe-updates/
docs/03-development-environment-and-programming/01-sdk-setup/
docs/03-development-environment-and-programming/02-basic-tests/
```

The ROS2 bridge should not be tested until basic network and SSH checks are working.

---

## Recommended Host PC Requirements

Recommended host PC environment:

```text
Ubuntu 20.04 or Ubuntu 22.04
ROS2 Foxy or ROS2 Humble
Python 3
Git
CMake
Colcon
rosdep
Unitree SDK
Go1 ROS2 bridge package
```

Suggested ROS2 version:

| Ubuntu Version | Suggested ROS2 Distribution |
| -------------- | --------------------------- |
| Ubuntu 20.04   | ROS2 Foxy                   |
| Ubuntu 22.04   | ROS2 Humble                 |

The exact ROS2 distribution should match the bridge repository requirements.

---

## Recommended Workspace Structure

Use the development folder created in the SDK setup section.

```bash
mkdir -p ~/go1_development/ros2_ws/src
cd ~/go1_development/ros2_ws
```

Recommended structure:

```text
~/go1_development/
├── sdk/
├── ros2_ws/
│   ├── src/
│   │   └── <go1-ros2-bridge-package>/
│   ├── build/
│   ├── install/
│   └── log/
├── logs/
└── notes/
```

---

## Step 1: Source ROS2

Source the correct ROS2 distribution.

For ROS2 Foxy:

```bash
source /opt/ros/foxy/setup.bash
```

For ROS2 Humble:

```bash
source /opt/ros/humble/setup.bash
```

Verify ROS2:

```bash
ros2 --help
```

Expected result:

```text
ROS2 should print command help information.
```

Check the active ROS2 distribution:

```bash
echo $ROS_DISTRO
```

Expected result:

```text
foxy
```

or:

```text
humble
```

---

## Step 2: Confirm ROS2 Build Tools

Check `colcon`:

```bash
colcon --help
```

Check `rosdep`:

```bash
rosdep --help
```

If these tools are missing:

```bash
sudo apt update
sudo apt install -y python3-colcon-common-extensions python3-rosdep python3-vcstool
```

If `rosdep` has not been initialized:

```bash
sudo rosdep init
rosdep update
```

If `sudo rosdep init` says it already exists, run only:

```bash
rosdep update
```

---

## Step 3: Add the ROS2 Bridge Package

Enter the workspace source folder:

```bash
cd ~/go1_development/ros2_ws/src
```

Clone or copy the ROS2 bridge package provided by the instructor, laboratory, or official project source.

Template:

```bash
git clone <go1-ros2-bridge-repository-url>
```

Then inspect the repository:

```bash
cd <go1-ros2-bridge-folder>

git remote -v
git branch
git rev-parse HEAD
git status
```

Record the repository state:

```bash
mkdir -p ~/go1_development/notes

{
  echo "===== ROS2 BRIDGE REPOSITORY ====="
  date
  echo "===== REMOTE ====="
  git remote -v
  echo "===== BRANCH ====="
  git branch
  echo "===== COMMIT ====="
  git rev-parse HEAD
  echo "===== STATUS ====="
  git status
} | tee ~/go1_development/notes/ros2_bridge_repository_state.txt
```

Important:

```text
Do not run git pull blindly.
Record the current repository state before making changes.
```

---

## Step 4: Inspect the Package Structure

From the bridge repository folder:

```bash
find . -maxdepth 3 -type f | sort | head -100
```

Look for files such as:

```text
package.xml
CMakeLists.txt
setup.py
launch/
src/
include/
config/
msg/
srv/
```

Check package names:

```bash
find . -name package.xml -exec grep -H "<name>" {} \;
```

Expected result:

```text
The command should show the ROS2 package name or package names.
```

Record:

```bash
{
  echo "===== ROS2 BRIDGE PACKAGE STRUCTURE ====="
  date
  find . -maxdepth 3 -type f | sort | head -100
  echo "===== PACKAGE NAMES ====="
  find . -name package.xml -exec grep -H "<name>" {} \;
} | tee ~/go1_development/notes/ros2_bridge_package_structure.txt
```

---

## Step 5: Install Dependencies

Return to the workspace root:

```bash
cd ~/go1_development/ros2_ws
```

Install dependencies:

```bash
rosdep install --from-paths src --ignore-src -r -y
```

Expected result:

```text
rosdep should install missing dependencies or report that all required dependencies are satisfied.
```

If `rosdep` fails:

* Save the error.
* Check which dependency is missing.
* Do not randomly remove packages.
* Document the issue.

Record:

```bash
rosdep install --from-paths src --ignore-src -r -y 2>&1 | tee ~/go1_development/logs/ros2_bridge_rosdep.txt
```

---

## Step 6: Build the ROS2 Workspace

From the workspace root:

```bash
cd ~/go1_development/ros2_ws
colcon build
```

Record the build output:

```bash
colcon build 2>&1 | tee ~/go1_development/logs/ros2_bridge_colcon_build.txt
```

Expected result:

```text
The workspace should build without errors.
```

After building, source the workspace:

```bash
source install/setup.bash
```

Verify that the package appears:

```bash
ros2 pkg list | grep -Ei "unitree|go1|bridge"
```

Expected result:

```text
The bridge package should appear in the ROS2 package list.
```

Status:

```text
Pending validation on the final development machine.
```

---

## Step 7: Identify Bridge Executables

First identify the package name:

```bash
ros2 pkg list | grep -Ei "unitree|go1|bridge"
```

Then list executables.

Template:

```bash
ros2 pkg executables <package-name>
```

Example:

```bash
ros2 pkg executables <go1-bridge-package-name>
```

Expected result:

```text
The package should list bridge nodes or executables.
```

Record:

```bash
{
  echo "===== ROS2 BRIDGE EXECUTABLES ====="
  date
  ros2 pkg list | grep -Ei "unitree|go1|bridge" || true
} | tee ~/go1_development/notes/ros2_bridge_executables.txt
```

After identifying the package name, append executable information:

```bash
ros2 pkg executables <package-name> | tee -a ~/go1_development/notes/ros2_bridge_executables.txt
```

---

## Step 8: Identify Launch Files

From the workspace source folder:

```bash
find ~/go1_development/ros2_ws/src -type f | grep -Ei "launch|\.launch\.py|\.launch\.xml"
```

Expected result:

```text
If the bridge provides launch files, they should appear here.
```

Record:

```bash
find ~/go1_development/ros2_ws/src -type f | grep -Ei "launch|\.launch\.py|\.launch\.xml" \
| tee ~/go1_development/notes/ros2_bridge_launch_files.txt
```

Launch files are useful because they may start multiple bridge nodes with the correct parameters.

---

## Step 9: Check Robot Network Before Running the Bridge

Before launching the bridge, confirm robot communication.

Ping the robot access point:

```bash
ping -c 4 192.168.12.1
```

Check SSH to the Master node:

```bash
ssh -o ConnectTimeout=10 pi@192.168.12.1 "hostname; date; ip -br a; ip route"
```

Expected laboratory observations:

```text
hostname: raspberrypi
wlan1: 192.168.12.1
eth0: 192.168.123.161
```

If this fails, do not run the bridge yet.

---

## Step 10: Check ROS2 Environment Before Running the Bridge

Run:

```bash
source /opt/ros/<ros2-distro>/setup.bash
source ~/go1_development/ros2_ws/install/setup.bash
```

Check ROS2 environment variables:

```bash
printenv | grep -E "ROS|AMENT|COLCON"
```

Check ROS domain:

```bash
echo $ROS_DOMAIN_ID
```

If the project requires a specific ROS domain ID:

```bash
export ROS_DOMAIN_ID=<domain-id>
```

To make it persistent:

```bash
echo "export ROS_DOMAIN_ID=<domain-id>" >> ~/.bashrc
```

Use only the domain ID required by the project or instructor.

---

## Step 11: Run the Bridge in Help or Dry-Run Mode

If the executable supports `--help`, run that first.

Template:

```bash
ros2 run <package-name> <executable-name> --help
```

Expected result:

```text
The executable should print usage information without starting unsafe robot commands.
```

If no help option exists, read the package README, launch files, or source code before starting the node.

Do not run unknown bridge executables blindly.

Status:

```text
Pending validation.
```

---

## Step 12: Start the Bridge

Use this only after confirming:

* The bridge package is built.
* The workspace is sourced.
* The robot is reachable.
* The executable or launch file is understood.
* The robot is physically safe.

Run using `ros2 run`:

```bash
ros2 run <package-name> <executable-name>
```

or using a launch file:

```bash
ros2 launch <package-name> <launch-file>
```

Record the output:

```bash
ros2 run <package-name> <executable-name> 2>&1 | tee ~/go1_development/logs/ros2_bridge_runtime.txt
```

or:

```bash
ros2 launch <package-name> <launch-file> 2>&1 | tee ~/go1_development/logs/ros2_bridge_launch_runtime.txt
```

Expected result:

```text
The bridge should start without crashing.
It may print robot connection status, UDP status, topic publishers, or node startup messages.
```

Status:

```text
Pending live robot validation.
```

---

## Step 13: Inspect ROS2 Nodes

In a second terminal:

```bash
source /opt/ros/<ros2-distro>/setup.bash
source ~/go1_development/ros2_ws/install/setup.bash
ros2 node list
```

Expected result:

```text
At least one bridge-related node should appear if the bridge is running.
```

Inspect a node:

```bash
ros2 node info /<node-name>
```

Expected result:

```text
ROS2 should list publishers, subscribers, services, and parameters for the node.
```

Status:

```text
Pending live validation.
```

---

## Step 14: Inspect ROS2 Topics

With the bridge running:

```bash
ros2 topic list
```

Expected topics may include state, IMU, joint, odometry, or command-related topics.

Possible examples:

```text
/imu
/joint_states
/odom
/robot_state
/cmd_vel
```

Important:

```text
The exact topic names must be confirmed from the actual bridge package.
```

Record:

```bash
ros2 topic list | tee ~/go1_development/logs/ros2_bridge_topic_list.txt
```

For each topic, inspect the type:

```bash
ros2 topic info /<topic-name>
```

Example:

```bash
ros2 topic info /imu
```

Record:

```bash
ros2 topic info /<topic-name> | tee -a ~/go1_development/logs/ros2_bridge_topic_info.txt
```

---

## Step 15: Echo Read-Only Topics First

Only echo state or sensor topics first.

Template:

```bash
ros2 topic echo /<state-topic>
```

Examples of safer topic types:

```text
IMU data
Joint states
Odometry
Robot state
Battery state
Sensor status
```

Avoid publishing to command topics during basic bridge testing.

Expected result:

```text
ROS2 messages should appear continuously if the bridge is receiving data.
```

Record:

```bash
ros2 topic echo /<state-topic> 2>&1 | tee ~/go1_development/logs/ros2_bridge_state_topic_echo.txt
```

Status:

```text
Pending live validation.
```

---

## Step 16: Check Message Frequency

For a read-only topic:

```bash
ros2 topic hz /<topic-name>
```

Expected result:

```text
ROS2 should report the message frequency.
```

Example:

```bash
ros2 topic hz /imu
```

This helps confirm that the bridge is publishing data consistently.

Status:

```text
Pending live validation.
```

---

## Step 17: Do Not Publish Command Topics Initially

Do not publish to topics such as:

```text
/cmd_vel
/command
/sport_mode
/move
/joint_command
/body_pose
/velocity
```

until the following are confirmed:

* Topic purpose.
* Message type.
* Expected robot behavior.
* Safety procedure.
* Emergency stop method.
* Physical test space.
* Supervisor or lab partner presence.

A command topic can cause the robot to move.

Status:

```text
Motion-related ROS2 commands were not tested by design for safety.
```

---

## Step 18: Safe Command Topic Review Template

Before publishing any command topic, complete this review.

```markdown
# ROS2 Command Topic Review

Date:
Operator:
Robot:
Bridge package:
Command topic:
Message type:
Command purpose:

## Safety

- [ ] Robot is in a safe area
- [ ] Robot is stable
- [ ] Emergency stop / remote controller available
- [ ] Supervisor or lab partner present
- [ ] Command has been reviewed
- [ ] Expected movement is known
- [ ] Rollback / stop method is known

## Command

Topic:
Message type:
Command:

## Expected Result

## Actual Result

## Notes
```

Do not publish the command until this review is complete.

---

## Example: Inspect a Command Topic Without Publishing

If a command topic exists, inspect it safely:

```bash
ros2 topic info /cmd_vel
```

Check message type:

```bash
ros2 interface show <message-type>
```

Example:

```bash
ros2 interface show geometry_msgs/msg/Twist
```

This is safe because it only inspects the interface.

---

## Example: Safe Stop Command Policy

Some robots use zero velocity commands as a stop command, but this must be confirmed before use.

Example template only:

```bash
ros2 topic pub /cmd_vel geometry_msgs/msg/Twist "{linear: {x: 0.0, y: 0.0, z: 0.0}, angular: {x: 0.0, y: 0.0, z: 0.0}}"
```

Status:

```text
Template only. Not tested on the Unitree Go1 during laboratory work.
```

Do not run this command until the bridge command interface has been confirmed.

---

## Logging Bridge Test Results

Create a test log:

```bash
mkdir -p ~/go1_development/logs/ros2_bridge_tests
```

Use this template:

```markdown
# ROS2 Bridge Test Log

Date:
Operator:
Host PC:
ROS2 distribution:
Workspace path:
Bridge repository:
Bridge commit:
Robot IP:
Connection method:

## Pre-Test Checks

- [ ] Host connected to robot WiFi
- [ ] Ping to 192.168.12.1 works
- [ ] SSH to pi@192.168.12.1 works
- [ ] Robot is stable
- [ ] Robot is in safe physical position
- [ ] No motion commands planned

## Build Result

Command:
Result:

## Runtime Result

Command:
Result:

## ROS2 Nodes

## ROS2 Topics

## Read-Only Topics Tested

## Command Topics Observed But Not Used

## Problems Found

## Pending Work

## Final Decision

Ready for read-only ROS2 development:
Ready for command-topic testing:
Ready for motion testing:
```

Save it as:

```bash
nano ~/go1_development/logs/ros2_bridge_tests/ros2_bridge_test_log.md
```

---

## Troubleshooting

| Problem                                   | Possible Cause                                                         | Suggested Action                                     |
| ----------------------------------------- | ---------------------------------------------------------------------- | ---------------------------------------------------- |
| `ros2: command not found`                 | ROS2 environment not sourced                                           | Source `/opt/ros/<distro>/setup.bash`                |
| Bridge package does not appear            | Workspace not built or sourced                                         | Run `colcon build` and source `install/setup.bash`   |
| `colcon build` fails                      | Missing dependency                                                     | Run `rosdep install` and inspect first error         |
| `rosdep` fails                            | Missing source, unsupported package, or internet issue                 | Save log and install dependency manually if reviewed |
| `ros2 node list` is empty                 | Bridge not running or ROS2 environment mismatch                        | Start bridge and source correct workspace            |
| `ros2 topic list` is empty                | No active ROS2 publishers                                              | Confirm bridge started correctly                     |
| Bridge starts but no robot data appears   | Robot not reachable, wrong IP, wrong interface, or bridge config issue | Test ping and SSH first                              |
| `ping 192.168.12.1` fails                 | Host not connected to robot WiFi                                       | Reconnect to robot WiFi                              |
| Robot powers off during test              | Power instability                                                      | Stop testing and document limitation                 |
| Command topic exists but behavior unknown | Unsafe to publish                                                      | Inspect only; do not publish                         |
| `ROS_DOMAIN_ID` mismatch                  | Nodes are on different domains                                         | Set matching ROS domain ID                           |

---

## Known Limitations

The following limitations affected ROS2 bridge validation:

* The exact ROS2 bridge repository used by the final project must be confirmed.
* The bridge was not built on the final development machine during laboratory testing.
* The bridge was not run against the live robot.
* Live ROS2 topics were not confirmed.
* Command topics were not tested.
* Motion-related ROS2 commands were not tested by design for safety.
* The robot showed unstable power behavior and powered off unexpectedly during later sessions.
* External internet access from the robot was not validated.
* Abdomen Nano SSH access remained pending due to unavailable credentials.

---

## Final ROS2 Bridge Validation Summary

| Item                           | Status                  |
| ------------------------------ | ----------------------- |
| Host PC to robot WiFi          | Validated               |
| Ping to `192.168.12.1`         | Validated               |
| SSH to Master node             | Validated               |
| ROS2 installation workflow     | Documented              |
| ROS2 workspace workflow        | Documented              |
| Bridge repository confirmation | Pending                 |
| Bridge build                   | Pending                 |
| Bridge runtime                 | Pending live validation |
| ROS2 topic list from bridge    | Pending live validation |
| Read-only topic echo           | Pending live validation |
| Command topic publishing       | Not tested by design    |
| Motion commands                | Not tested by design    |

---

## Recommended Live Validation Plan

When the robot is stable, validate the bridge in this order:

1. Connect host PC to robot WiFi.
2. Ping `192.168.12.1`.
3. SSH to `pi@192.168.12.1`.
4. Confirm robot is not moving.
5. Source ROS2.
6. Source the bridge workspace.
7. Start the bridge.
8. Run `ros2 node list`.
9. Run `ros2 topic list`.
10. Echo only read-only topics.
11. Measure topic frequency with `ros2 topic hz`.
12. Document observed topics and message types.
13. Do not publish command topics until reviewed.

---

## Open Questions

The following items remain pending:

* Which ROS2 bridge repository will be used as the official project reference?
* Which ROS2 distribution should the project standardize on?
* Which ROS domain ID should be used?
* Which topics are published by the bridge?
* Which topics are command topics?
* Which topics are safe to echo?
* Which message types are used for robot state?
* Which message types are used for robot commands?
* Does the bridge support camera data, or is camera integration separate?
* What is the safest first live robot test?
* What is the correct emergency stop procedure during ROS2 command testing?
