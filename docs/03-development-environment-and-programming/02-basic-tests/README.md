# Basic Tests

## Purpose

This section documents basic tests for verifying that the Unitree Go1 development environment is ready for use.

The goal is to provide a safe checklist that users can follow before running SDK examples, ROS2 nodes, bridge programs, camera tools, or motion-related commands.

These tests are designed to answer the following questions:

* Is the host computer ready for development?
* Can the host computer reach the robot?
* Does SSH access work?
* Are the internal robot nodes reachable?
* Are the SDK and build tools available?
* Is ROS2 available?
* Is the ROS2 workspace correctly configured?
* Is the robot network stable enough for development?
* What should be avoided until the robot is stable?

---

## Validation Status

Status: **Documentation-based with partial laboratory validation**

The following tests were validated or partially validated during laboratory work:

* Host computer connection to the robot WiFi.
* Ping to the robot access point at `192.168.12.1`.
* SSH access to the Master node using `pi@192.168.12.1`.
* SSH access to the Head Nano using `unitree@192.168.123.13`.
* SSH access to the Body Nano using `unitree@192.168.123.14`.
* Ping response from the Abdomen Nano at `192.168.123.15`.
* Identification of robot network interfaces.
* Basic diagnostic commands such as `hostname`, `date`, `ip`, `df`, and process inspection.

The following tests remain pending:

* Running Unitree SDK examples against the live robot.
* Confirming the final SDK build on the final development machine.
* Running ROS2 bridge communication with the live robot.
* Confirming live ROS2 topics from the robot.
* Running camera-related ROS2 workflows.
* Running motion-related examples.

Important limitation:

```text
The robot showed unstable power behavior during later laboratory testing and powered off unexpectedly.
```

Because of this, motion-related tests and update-related tests were intentionally not performed.

---

## Test Categories

The tests are divided into levels.

| Level   | Test Category              |   Risk | Robot Required |
| ------- | -------------------------- | -----: | -------------- |
| Level 0 | Host PC development tools  |    Low | No             |
| Level 1 | Host network checks        |    Low | Yes            |
| Level 2 | SSH access checks          |    Low | Yes            |
| Level 3 | Internal robot node checks |    Low | Yes            |
| Level 4 | SDK build checks           |    Low | No             |
| Level 5 | SDK communication checks   | Medium | Yes            |
| Level 6 | ROS2 environment checks    |    Low | No             |
| Level 7 | ROS2 bridge checks         | Medium | Yes            |
| Level 8 | Motion-related tests       |   High | Yes            |

Recommended rule:

```text
Do not continue to the next level until the previous level works correctly.
```

---

## Safety Rules Before Testing

Before running any test with the robot:

* Make sure the robot is powered safely.
* Make sure the robot is not walking.
* Make sure the robot is placed in a safe position.
* Keep the remote controller or emergency stop method available.
* Avoid motion commands until the communication stack is understood.
* Do not restart robot services during basic testing.
* Do not update packages during basic testing.
* Do not modify `wlan1`, because it is the robot access point interface.
* Document any failure instead of forcing a command.

Do not run these commands during basic tests:

```bash
sudo apt upgrade
sudo apt dist-upgrade
sudo apt full-upgrade
sudo apt autoremove
git pull
pip install --upgrade
sudo systemctl stop
sudo systemctl disable
sudo systemctl restart
sudo ip addr flush dev wlan1
sudo ifconfig wlan1 down
```

---

## Recommended Test Folder

Create a folder to store test logs.

```bash
mkdir -p ~/go1_development/logs/basic_tests
cd ~/go1_development/logs/basic_tests
```

Create a test notes file:

```bash
cat > basic_test_notes.md << 'EOF'
# Go1 Basic Test Notes

Date:
Operator:
Host PC:
Operating system:
Robot:
Robot power state:
Connection method:

## Test Summary

## Problems Found

## Pending Items

EOF
```

---

# Level 0: Host PC Development Tool Checks

These tests verify that the host computer has the basic tools needed for development.

Robot required: **No**

---

## Test 0.1: Check Operating System

```bash
cat /etc/os-release
uname -a
```

Expected result:

```text
The host PC should report a Linux distribution, preferably Ubuntu 20.04 or Ubuntu 22.04.
```

Record the result:

```bash
{
  echo "===== HOST OS ====="
  date
  cat /etc/os-release
  uname -a
} | tee host_os_check.txt
```

Status: **Documentation-based**

---

## Test 0.2: Check Development Tools

```bash
git --version
cmake --version
gcc --version
g++ --version
python3 --version
pip3 --version
```

Expected result:

```text
Each command should return a version number.
```

Record the result:

```bash
{
  echo "===== DEVELOPMENT TOOLS ====="
  date
  git --version
  cmake --version
  gcc --version
  g++ --version
  python3 --version
  pip3 --version
} | tee host_development_tools_check.txt
```

If a command is missing, install the required package before continuing.

---

## Test 0.3: Check SSH Client

```bash
ssh -V
```

Expected result:

```text
OpenSSH version information should be displayed.
```

Status: **Documentation-based**

---

# Level 1: Robot Network Checks

These tests verify that the host computer can reach the robot network.

Robot required: **Yes**

---

## Test 1.1: Connect to Robot WiFi

Connect the host computer to the robot WiFi access point.

The host computer should receive an IP address in the `192.168.12.x` network.

Check host IP information:

```bash
ip a
```

or on macOS:

```bash
ifconfig
```

Expected result:

```text
The host computer should show an address similar to 192.168.12.x.
```

Status: **Partially lab validated**

---

## Test 1.2: Ping Robot Access Point

```bash
ping -c 4 192.168.12.1
```

Expected result:

```text
64 bytes from 192.168.12.1
```

Record the result:

```bash
{
  echo "===== PING ROBOT ACCESS POINT ====="
  date
  ping -c 4 192.168.12.1
} | tee ping_robot_ap_check.txt
```

Laboratory status: **Validated**

If this fails:

* Confirm the host PC is connected to the robot WiFi.
* Confirm the robot is powered on.
* Wait for the robot access point to finish starting.
* Try disconnecting and reconnecting to the robot WiFi.

---

## Test 1.3: Check Robot Internet Access

Internet access should not be assumed.

```bash
ssh pi@192.168.12.1 "
echo '===== ROUTE ====='
ip route
echo '===== DNS ====='
cat /etc/resolv.conf
echo '===== PING PUBLIC IP ====='
ping -c 3 8.8.8.8
echo '===== PING DOMAIN ====='
ping -c 3 google.com
"
```

Expected result if internet works:

```text
ping 8.8.8.8 succeeds
ping google.com succeeds
```

Laboratory observation:

```text
ping 8.8.8.8 failed with Destination Host Unreachable.
```

Laboratory status:

```text
External internet access was not validated.
```

Important:

Do not run online update commands unless this test succeeds.

---

# Level 2: Master Node SSH Checks

These tests verify access to the Master node.

Robot required: **Yes**

---

## Test 2.1: SSH to Master Node

```bash
ssh -o ConnectTimeout=10 pi@192.168.12.1 "hostname; date"
```

Expected result observed in the laboratory:

```text
raspberrypi
<current date>
```

Record the result:

```bash
{
  echo "===== MASTER SSH CHECK ====="
  date
  ssh -o ConnectTimeout=10 pi@192.168.12.1 "hostname; date"
} | tee master_ssh_check.txt
```

Laboratory status: **Validated**

---

## Test 2.2: Master Node System Snapshot

```bash
ssh pi@192.168.12.1 "
echo '===== DATE ====='
date
echo '===== HOSTNAME ====='
hostname
echo '===== KERNEL ====='
uname -a
echo '===== OS RELEASE ====='
cat /etc/os-release 2>/dev/null || true
echo '===== DISK USAGE ====='
df -h
echo '===== IP ADDRESSES ====='
ip -br a
echo '===== ROUTES ====='
ip route
"
```

Record the result:

```bash
ssh pi@192.168.12.1 "
echo '===== DATE ====='
date
echo '===== HOSTNAME ====='
hostname
echo '===== KERNEL ====='
uname -a
echo '===== OS RELEASE ====='
cat /etc/os-release 2>/dev/null || true
echo '===== DISK USAGE ====='
df -h
echo '===== IP ADDRESSES ====='
ip -br a
echo '===== ROUTES ====='
ip route
" | tee master_system_snapshot.txt
```

Expected observations from laboratory testing:

```text
hostname: raspberrypi
wlan1: 192.168.12.1
eth0: 192.168.123.161
```

Laboratory status: **Validated**

---

## Test 2.3: Check Master Robot-Related Processes

```bash
ssh pi@192.168.12.1 "
ps aux | grep -Ei 'ros|unitree|camera|mqtt|sport|udp|go1' | grep -v grep || true
"
```

Expected result:

```text
The output may show robot-related, ROS-related, camera-related, or communication processes.
```

This command is safe because it only reads the process list.

Status: **Diagnostic workflow validated**

---

# Level 3: Internal Robot Node Checks

These tests verify access to internal robot computers.

Robot required: **Yes**

---

## Test 3.1: Ping Internal Nodes from Host PC

```bash
ping -c 3 192.168.123.13
ping -c 3 192.168.123.14
ping -c 3 192.168.123.15
```

Expected result:

```text
Each reachable node should respond to ping.
```

Laboratory status:

| Node         |               IP | Ping Status |
| ------------ | ---------------: | ----------- |
| Head Nano    | `192.168.123.13` | Validated   |
| Body Nano    | `192.168.123.14` | Validated   |
| Abdomen Nano | `192.168.123.15` | Validated   |

---

## Test 3.2: SSH to Head Nano

```bash
ssh -o ConnectTimeout=10 unitree@192.168.123.13 "hostname; date; cat /etc/os-release | head"
```

Expected observations from laboratory testing:

```text
Hostname: unitree-desktop
OS: Ubuntu 18.04.5 LTS
Kernel: 4.9.201-tegra
```

Record the result:

```bash
ssh -o ConnectTimeout=10 unitree@192.168.123.13 "
echo '===== HEAD NANO ====='
hostname
date
cat /etc/os-release 2>/dev/null || true
uname -a
df -h
ip -br a
" | tee head_nano_check.txt
```

Laboratory status: **Validated**

---

## Test 3.3: SSH to Body Nano

```bash
ssh -o ConnectTimeout=10 unitree@192.168.123.14 "hostname; date; cat /etc/os-release | head"
```

Record the result:

```bash
ssh -o ConnectTimeout=10 unitree@192.168.123.14 "
echo '===== BODY NANO ====='
hostname
date
cat /etc/os-release 2>/dev/null || true
uname -a
df -h
ip -br a
" | tee body_nano_check.txt
```

Laboratory status: **Validated**

---

## Test 3.4: Abdomen Nano Status

Ping test:

```bash
ping -c 4 192.168.123.15
```

SSH test:

```bash
ssh -o ConnectTimeout=10 unitree@192.168.123.15 "hostname; date"
```

Laboratory result:

```text
Ping worked.
SSH credentials were not accepted.
```

Current status:

```text
Abdomen Nano network reachability: validated by ping
Abdomen Nano SSH access: pending credentials
```

Important:

Do not attempt to bypass credentials. Document the access limitation and request valid credentials from the laboratory or instructor.

---

## Test 3.5: Camera-Related Processes on Nano Nodes

Head Nano:

```bash
ssh unitree@192.168.123.13 "
ps aux | grep -E 'point_cloud_node|mqttControlNode|live_human_pose|camera|ros' | grep -v grep || true
"
```

Body Nano:

```bash
ssh unitree@192.168.123.14 "
ps aux | grep -E 'point_cloud_node|mqttControlNode|live_human_pose|camera|ros' | grep -v grep || true
"
```

Laboratory observations included:

```text
point_cloud_node
mqttControlNode
```

Status: **Partially lab validated**

---

# Level 4: SDK Build Checks

These tests verify that the SDK can be built on the host PC.

Robot required: **No**

---

## Test 4.1: Confirm SDK Repository

Go to the SDK folder:

```bash
cd ~/go1_development/sdk/<unitree-sdk-folder>
```

Check repository state:

```bash
git remote -v
git branch
git rev-parse HEAD
git status
```

Record the result:

```bash
{
  echo "===== SDK REPOSITORY CHECK ====="
  date
  git remote -v
  git branch
  git rev-parse HEAD
  git status
} | tee ~/go1_development/logs/basic_tests/sdk_repository_check.txt
```

Expected result:

```text
The repository should be clean before testing.
```

Status: **Documentation-based**

---

## Test 4.2: Build SDK

From inside the SDK folder:

```bash
mkdir -p build
cd build
cmake ..
make -j$(nproc)
```

Expected result:

```text
Build completes without errors.
```

Record build output:

```bash
cmake .. 2>&1 | tee ~/go1_development/logs/basic_tests/sdk_cmake_output.txt
make -j$(nproc) 2>&1 | tee ~/go1_development/logs/basic_tests/sdk_make_output.txt
```

If the build fails:

* Do not edit files randomly.
* Read the first compiler error.
* Check missing dependencies.
* Save the full log.
* Document the issue.

Status: **Pending live project validation**

---

## Test 4.3: Locate SDK Executables and Examples

From the SDK build folder:

```bash
find . -maxdepth 3 -type f -perm -111
```

From the SDK root folder:

```bash
find . -maxdepth 4 -type d | grep -Ei 'example|demo|sample|bin|build'
```

Expected result:

```text
Executable files or example folders should be listed.
```

Record:

```bash
{
  echo "===== SDK EXECUTABLES ====="
  find . -maxdepth 3 -type f -perm -111
  echo "===== SDK EXAMPLE FOLDERS ====="
  find .. -maxdepth 4 -type d | grep -Ei 'example|demo|sample|bin|build' || true
} | tee ~/go1_development/logs/basic_tests/sdk_examples_check.txt
```

Status: **Documentation-based**

---

# Level 5: SDK Communication Checks

These tests verify whether SDK examples can communicate with the robot.

Robot required: **Yes**

Risk: **Medium**

Important:

Do not start with motion examples.

---

## Test 5.1: Identify Read-Only SDK Examples

Before running any SDK example, inspect available examples.

```bash
find ~/go1_development/sdk -type f -perm -111 | grep -Ei 'state|read|monitor|receive|udp|example|demo'
```

Safe examples are usually ones that:

* Read robot state.
* Print communication packets.
* Monitor connection.
* Do not send walking or velocity commands.

Avoid examples with names such as:

```text
walk
run
move
velocity
servo
motor
posture
stand
sit
sport
cmd
control
```

unless they have been reviewed.

Status: **Policy documented**

---

## Test 5.2: SDK Read-Only Communication Test Template

Use this template only after identifying a read-only example.

```bash
cd ~/go1_development/sdk/<unitree-sdk-folder>/build

./<read-only-example> 2>&1 | tee ~/go1_development/logs/basic_tests/sdk_read_only_test.txt
```

Expected result:

```text
The program should start without crashing and should print robot state, connection messages, or received data.
```

If the program sends commands to the robot, stop and do not use it as a basic test.

Status:

```text
Pending live robot validation.
```

---

## Test 5.3: SDK Motion Test Policy

Motion tests are not basic tests.

Examples that may command movement must be treated as high risk.

Do not run motion examples unless:

* The example has been reviewed.
* The robot is in a safe physical space.
* A supervisor or lab partner is present.
* The remote controller or emergency stop is available.
* The expected motion is understood.
* Backups and logs are complete.
* The robot is stable and not powering off unexpectedly.

Status:

```text
Not tested by design for safety.
```

---

# Level 6: ROS2 Environment Checks

These tests verify that ROS2 is installed and usable on the host PC.

Robot required: **No**

---

## Test 6.1: Check ROS2 Command

```bash
ros2 --help
```

If the command is not found, source the ROS2 environment.

For ROS2 Foxy:

```bash
source /opt/ros/foxy/setup.bash
```

For ROS2 Humble:

```bash
source /opt/ros/humble/setup.bash
```

Verify again:

```bash
ros2 --help
```

Status: **Documentation-based**

---

## Test 6.2: Check ROS2 Environment Variables

```bash
printenv | grep -E 'ROS|AMENT|COLCON'
```

Expected result:

```text
ROS-related environment variables should be visible after sourcing ROS2.
```

Useful variables may include:

```text
ROS_DISTRO
AMENT_PREFIX_PATH
COLCON_PREFIX_PATH
ROS_DOMAIN_ID
```

Record:

```bash
{
  echo "===== ROS2 ENVIRONMENT ====="
  date
  printenv | grep -E 'ROS|AMENT|COLCON' || true
} | tee ~/go1_development/logs/basic_tests/ros2_environment_check.txt
```

---

## Test 6.3: Check ROS2 Doctor

```bash
ros2 doctor
```

Expected result:

```text
ROS2 should report basic environment information.
```

Some warnings may appear depending on the host setup.

Status: **Documentation-based**

---

## Test 6.4: Create and Build Empty ROS2 Workspace

```bash
mkdir -p ~/go1_development/ros2_ws/src
cd ~/go1_development/ros2_ws
colcon build
source install/setup.bash
```

Expected result:

```text
The empty workspace should build successfully.
```

Record:

```bash
colcon build 2>&1 | tee ~/go1_development/logs/basic_tests/ros2_empty_workspace_build.txt
```

Status: **Documentation-based**

---

## Test 6.5: ROS2 Demo Talker and Listener

This test verifies that ROS2 works locally on the host PC.

Terminal 1:

```bash
source /opt/ros/<ros2-distro>/setup.bash
ros2 run demo_nodes_cpp talker
```

Terminal 2:

```bash
source /opt/ros/<ros2-distro>/setup.bash
ros2 run demo_nodes_cpp listener
```

Expected result:

```text
The listener should receive messages from the talker.
```

This test does not require the robot.

Status: **Documentation-based**

---

# Level 7: ROS2 Bridge Checks

These tests verify whether the ROS2 bridge workspace is available and can be inspected or built.

Robot required:

```text
No for build checks.
Yes for live bridge communication.
```

---

## Test 7.1: Confirm ROS2 Bridge Repository

Go to the ROS2 workspace source folder:

```bash
cd ~/go1_development/ros2_ws/src
ls -la
```

If a ROS2 bridge repository exists, enter it:

```bash
cd <go1-ros2-bridge-folder>
```

Check repository state:

```bash
git remote -v
git branch
git rev-parse HEAD
git status
```

Record:

```bash
{
  echo "===== ROS2 BRIDGE REPOSITORY CHECK ====="
  date
  git remote -v
  git branch
  git rev-parse HEAD
  git status
} | tee ~/go1_development/logs/basic_tests/ros2_bridge_repository_check.txt
```

Status: **Pending final repository confirmation**

---

## Test 7.2: Build ROS2 Workspace With Bridge

Return to the workspace root:

```bash
cd ~/go1_development/ros2_ws
```

Install dependencies:

```bash
rosdep install --from-paths src --ignore-src -r -y
```

Build:

```bash
colcon build
```

Source:

```bash
source install/setup.bash
```

Record output:

```bash
colcon build 2>&1 | tee ~/go1_development/logs/basic_tests/ros2_bridge_build.txt
```

Expected result:

```text
The workspace should build without errors.
```

Status: **Pending validation**

---

## Test 7.3: List ROS2 Packages

```bash
ros2 pkg list | grep -Ei 'unitree|go1|bridge'
```

Expected result:

```text
The Go1 or Unitree bridge package should appear if the workspace was built and sourced correctly.
```

Status: **Pending validation**

---

## Test 7.4: List ROS2 Executables

Replace `<package-name>` with the bridge package name.

```bash
ros2 pkg executables <package-name>
```

Expected result:

```text
The package should list available ROS2 nodes or executables.
```

Status: **Pending validation**

---

## Test 7.5: Run Bridge Help or Dry-Run Command

If the bridge package provides a help option, run it first.

```bash
ros2 run <package-name> <executable-name> --help
```

Expected result:

```text
The executable should print usage information without starting unsafe robot commands.
```

Status: **Pending validation**

---

## Test 7.6: ROS2 Topic List With Bridge Running

After starting a bridge node, run:

```bash
ros2 topic list
```

Expected result may include topics related to:

```text
robot state
imu
joint states
odom
cmd_vel
camera
point cloud
```

Important:

The exact topic names must be confirmed from the actual bridge package and live robot test.

Status:

```text
Pending live robot validation.
```

---

## Test 7.7: Echo a Read-Only Topic

Only echo read-only state topics first.

Example template:

```bash
ros2 topic echo /<state-topic>
```

Expected result:

```text
Messages should appear continuously if the bridge is receiving robot data.
```

Do not publish command topics until the command interface is reviewed.

Status:

```text
Pending live robot validation.
```

---

## Test 7.8: ROS2 Command Topic Safety

Do not publish to command topics such as:

```text
/cmd_vel
/command
/move
/sport_mode
/joint_command
```

unless:

* The topic purpose is confirmed.
* The message type is understood.
* The robot is in a safe test area.
* The command has been reviewed.
* Emergency stop is available.

Status:

```text
Not tested by design for safety.
```

---

# Level 8: Final Safe System Verification

After completing the previous levels, the system can be considered ready for basic non-motion development if the following checklist passes.

---

## Final Checklist

Host PC:

* [ ] OS version recorded.
* [ ] Git installed.
* [ ] CMake installed.
* [ ] GCC/G++ installed.
* [ ] Python 3 installed.
* [ ] ROS2 installed.
* [ ] Colcon installed.
* [ ] Development folder created.

Robot network:

* [ ] Host PC connected to robot WiFi.
* [ ] Ping to `192.168.12.1` works.
* [ ] SSH to `pi@192.168.12.1` works.
* [ ] Master node system snapshot recorded.
* [ ] Head Nano SSH works.
* [ ] Body Nano SSH works.
* [ ] Abdomen Nano status documented.

SDK:

* [ ] SDK repository identified.
* [ ] SDK commit recorded.
* [ ] SDK build attempted.
* [ ] SDK build result saved.
* [ ] Read-only examples identified.
* [ ] Motion examples avoided.

ROS2:

* [ ] ROS2 command works.
* [ ] ROS2 environment sourced.
* [ ] Empty workspace builds.
* [ ] Demo talker/listener test works.
* [ ] Bridge repository identified.
* [ ] Bridge workspace build attempted.
* [ ] Bridge package appears in `ros2 pkg list`.

Safety:

* [ ] No system-wide updates were run.
* [ ] No robot services were restarted.
* [ ] No network AP interface was modified.
* [ ] No motion command was executed.
* [ ] All results were logged.

---

## Test Result Summary Template

Use this template at the end of the test session.

```markdown
# Go1 Basic Test Summary

Date:
Operator:
Host PC:
Robot:
Connection method:

## Level 0 - Host PC Tools

Status:
Notes:

## Level 1 - Robot Network

Status:
Notes:

## Level 2 - Master SSH

Status:
Notes:

## Level 3 - Internal Nodes

Status:
Notes:

## Level 4 - SDK Build

Status:
Notes:

## Level 5 - SDK Communication

Status:
Notes:

## Level 6 - ROS2 Environment

Status:
Notes:

## Level 7 - ROS2 Bridge

Status:
Notes:

## Safety Result

- [ ] No motion commands executed
- [ ] No package updates executed
- [ ] No services restarted
- [ ] No live files overwritten
- [ ] Logs saved

## Problems Found

## Pending Work

## Final Decision

Ready for non-motion development:
Ready for live SDK tests:
Ready for ROS2 bridge tests:
Ready for motion tests:
```

---

## Troubleshooting

| Problem                            | Possible Cause                             | Suggested Action                              |
| ---------------------------------- | ------------------------------------------ | --------------------------------------------- |
| Host has no `192.168.12.x` address | Not connected to robot WiFi                | Reconnect to robot WiFi                       |
| Cannot ping `192.168.12.1`         | Robot off, wrong network, AP not ready     | Wait, reconnect, verify power                 |
| SSH to Master fails                | Wrong user, wrong network, SSH unavailable | Use `ssh pi@192.168.12.1` and test ping first |
| SSH to Head or Body Nano fails     | Internal routing or credentials issue      | Ping node, then retry SSH                     |
| Abdomen Nano rejects password      | Credentials unavailable                    | Document as pending                           |
| `ping 8.8.8.8` fails               | No external internet route                 | Do not run online updates                     |
| SDK does not build                 | Missing dependency or wrong SDK folder     | Save build log and inspect first error        |
| ROS2 command not found             | ROS2 not sourced                           | Source `/opt/ros/<distro>/setup.bash`         |
| Colcon build fails                 | Missing package dependency                 | Run `rosdep install` and inspect log          |
| ROS2 topics are empty              | No nodes or bridge running                 | Start a safe read-only node first             |
| Robot powers off during testing    | Power instability                          | Stop testing and document limitation          |
| Example may move robot             | Unsafe test selection                      | Do not run it until reviewed                  |

---

## Known Limitations

The following limitations affected basic test validation:

* The robot powered off unexpectedly during later laboratory sessions.
* Stable external internet access was not validated.
* The hidden laboratory WiFi test could not be completed.
* Abdomen Nano SSH access remains pending due to unavailable credentials.
* SDK examples were not tested against the live robot.
* ROS2 bridge communication was not validated against the live robot.
* Motion-related tests were not performed by design for safety.

---

## Final Laboratory Status

| Test Area                             | Status               |
| ------------------------------------- | -------------------- |
| Host connection to robot WiFi         | Validated            |
| Ping to `192.168.12.1`                | Validated            |
| SSH to Master `pi@192.168.12.1`       | Validated            |
| SSH to Head Nano `192.168.123.13`     | Validated            |
| SSH to Body Nano `192.168.123.14`     | Validated            |
| Ping to Abdomen Nano `192.168.123.15` | Validated            |
| SSH to Abdomen Nano `192.168.123.15`  | Pending credentials  |
| External internet access              | Not validated        |
| SDK build                             | Pending              |
| SDK read-only examples                | Pending              |
| SDK motion examples                   | Not tested by design |
| ROS2 host environment                 | Documentation-based  |
| ROS2 bridge build                     | Pending              |
| ROS2 bridge live communication        | Pending              |

---

## Recommended Next Step

After completing these basic tests, continue with:

```text
docs/03-development-environment-and-programming/03-ros2-bridge/
```

The ROS2 bridge section should explain how to build, run, inspect, and safely test the bridge between the Unitree Go1 communication stack and ROS2.
