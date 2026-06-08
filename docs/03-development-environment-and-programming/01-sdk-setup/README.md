# SDK Setup

## Purpose

This section documents how to prepare a host computer for Unitree Go1 development.

The goal is to set up a safe development environment that can be used to build SDKs, prepare ROS2 workspaces, and run basic communication tests with the robot.

This section focuses on the host PC environment first. Direct changes on the robot should only be made after backups and restore dry-runs have been completed.

---

## Validation Status

Status: **Documentation-based, pending full live robot validation**

The following items were supported by laboratory work:

* Host PC connection to the robot WiFi was validated.
* SSH access to the Master node was validated using `pi@192.168.12.1`.
* Internal robot network addresses were observed.
* Head Nano and Body Nano SSH access were validated.
* ROS/ROS2 availability checks were included in the diagnostic workflow.

The following items remain pending:

* Full SDK installation validation on the final host PC.
* Running SDK examples against the live robot.
* Confirming live robot communication through SDK examples.
* Confirming ROS2 bridge build and runtime behavior.
* Testing motion-related examples on hardware.

Reason:

```text
The robot showed unstable power behavior during later laboratory testing and powered off unexpectedly.
```

Because of this, this setup should be treated as a recommended development workflow until it is fully validated on a stable robot.

---

## Safety Requirements Before Development

Before running any SDK or ROS2 code against the robot:

1. Read the communication setup section.
2. Confirm that the host PC can connect to the robot WiFi.
3. Confirm that `192.168.12.1` responds to ping.
4. Confirm SSH access to the Master node.
5. Make sure the robot is in a safe physical position.
6. Make sure the robot is not walking or running another experiment.
7. Create and verify backups.
8. Start with read-only or non-motion examples.
9. Do not run walking, velocity, or posture commands until the behavior is understood.

Relevant sections:

```text
docs/01-foundations-and-initial-setup/03-communication/
docs/02-safety-maintenance-and-recovery/01-backups/
docs/02-safety-maintenance-and-recovery/02-restore/
docs/02-safety-maintenance-and-recovery/03-safe-updates/
```

---

## Recommended Host PC Environment

A Linux environment is recommended for Unitree Go1 development.

Recommended setup:

```text
Ubuntu 20.04 or Ubuntu 22.04
Git
CMake
GCC / G++
Python 3
ROS2
colcon
Unitree SDK
```

Suggested ROS2 distribution:

| Ubuntu Version | Suggested ROS2 Distribution |
| -------------- | --------------------------- |
| Ubuntu 20.04   | ROS2 Foxy                   |
| Ubuntu 22.04   | ROS2 Humble                 |

If the host computer uses macOS or Windows, use one of the following options:

* Ubuntu virtual machine.
* Ubuntu dual boot.
* Remote Ubuntu workstation.
* Docker-based development container.

For the most reliable ROS2 workflow, native Ubuntu is preferred.

---

## Recommended Development Folder

Create a dedicated folder on the host PC:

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

Create the folders:

```bash
mkdir -p ~/go1_development/sdk
mkdir -p ~/go1_development/ros2_ws/src
mkdir -p ~/go1_development/tests
mkdir -p ~/go1_development/logs
mkdir -p ~/go1_development/notes
```

---

## Install Basic Development Tools

On the host PC, install basic development tools.

```bash
sudo apt update
sudo apt install -y \
  git \
  build-essential \
  cmake \
  python3 \
  python3-pip \
  python3-venv \
  net-tools \
  iputils-ping \
  openssh-client
```

Verify installation:

```bash
git --version
cmake --version
gcc --version
g++ --version
python3 --version
ssh -V
```

Expected result:

```text
Each command should print a version number.
```

---

## Install ROS2 Development Tools

ROS2 should be installed using the official ROS2 installation procedure for the selected Ubuntu version.

After installing ROS2, verify that the environment works:

```bash
ros2 --help
```

If `ros2` is not found, source the ROS2 environment.

For ROS2 Foxy:

```bash
source /opt/ros/foxy/setup.bash
```

For ROS2 Humble:

```bash
source /opt/ros/humble/setup.bash
```

To make this automatic, add the correct line to `~/.bashrc`.

For ROS2 Foxy:

```bash
echo "source /opt/ros/foxy/setup.bash" >> ~/.bashrc
```

For ROS2 Humble:

```bash
echo "source /opt/ros/humble/setup.bash" >> ~/.bashrc
```

Reload the terminal:

```bash
source ~/.bashrc
```

Verify again:

```bash
ros2 --help
```

---

## Install ROS2 Build Tools

Install common ROS2 workspace tools:

```bash
sudo apt install -y \
  python3-colcon-common-extensions \
  python3-rosdep \
  python3-vcstool
```

Initialize `rosdep` if it has not been initialized before:

```bash
sudo rosdep init
rosdep update
```

If `sudo rosdep init` reports that it has already been initialized, continue with:

```bash
rosdep update
```

Verify `colcon`:

```bash
colcon --help
```

---

## Create a ROS2 Workspace

Create a workspace for Go1-related ROS2 packages:

```bash
mkdir -p ~/go1_development/ros2_ws/src
cd ~/go1_development/ros2_ws
```

Build the empty workspace:

```bash
colcon build
```

Source the workspace:

```bash
source install/setup.bash
```

Optional: add the workspace to `~/.bashrc` after it is confirmed to build correctly.

```bash
echo "source ~/go1_development/ros2_ws/install/setup.bash" >> ~/.bashrc
```

---

## Unitree SDK Setup

The Unitree SDK should be installed on the host PC, not blindly modified on the robot.

Go to the SDK folder:

```bash
cd ~/go1_development/sdk
```

Clone or copy the Unitree SDK repository provided by the instructor, laboratory, or official Unitree source.

Template:

```bash
git clone <unitree-sdk-repository-url>
```

Then enter the SDK folder:

```bash
cd <unitree-sdk-folder>
```

Record the repository state:

```bash
git remote -v
git branch
git rev-parse HEAD
git status
```

Save this information:

```bash
{
  echo "===== DATE ====="
  date
  echo "===== REMOTE ====="
  git remote -v
  echo "===== BRANCH ====="
  git branch
  echo "===== COMMIT ====="
  git rev-parse HEAD
  echo "===== STATUS ====="
  git status
} | tee ~/go1_development/notes/unitree_sdk_version.txt
```

---

## Build the Unitree SDK

Most C++ SDKs use a CMake-based build process.

From inside the SDK folder:

```bash
mkdir -p build
cd build
cmake ..
make -j$(nproc)
```

Expected result:

```text
The SDK should compile without errors.
```

If the build fails, save the output:

```bash
make -j$(nproc) 2>&1 | tee ~/go1_development/logs/unitree_sdk_build_error.log
```

Do not modify SDK source files randomly. Document the error first.

---

## SDK Build Verification

After building, inspect the build folder:

```bash
find . -maxdepth 3 -type f -perm -111
```

This should show executable files if the SDK built successfully.

Also check for example folders:

```bash
find .. -maxdepth 3 -type d | grep -Ei "example|demo|sample|bin|build"
```

Record the result:

```bash
{
  echo "===== SDK BUILD VERIFICATION ====="
  date
  pwd
  echo "===== EXECUTABLES ====="
  find . -maxdepth 3 -type f -perm -111
  echo "===== EXAMPLE FOLDERS ====="
  find .. -maxdepth 3 -type d | grep -Ei "example|demo|sample|bin|build" || true
} | tee ~/go1_development/logs/unitree_sdk_build_verification.txt
```

---

## Robot Network Verification Before SDK Tests

Before running SDK examples, verify communication with the robot.

Connect the host PC to the robot WiFi, then run:

```bash
ping -c 4 192.168.12.1
```

Expected result:

```text
64 bytes from 192.168.12.1
```

Verify SSH access:

```bash
ssh -o ConnectTimeout=10 pi@192.168.12.1 "hostname; date; ip -br a"
```

Expected hostname observed during laboratory testing:

```text
raspberrypi
```

Verify internal robot network information:

```bash
ssh pi@192.168.12.1 "
echo '===== IP ADDRESSES ====='
ip -br a
echo '===== ROUTES ====='
ip route
"
```

Expected observed interfaces:

```text
wlan1  192.168.12.1
eth0   192.168.123.161
```

---

## Safe SDK Testing Policy

Start with non-motion tests.

Preferred first SDK tests:

* Build-only tests.
* Version checks.
* Network connection tests.
* Robot state-reading examples.
* Low-level communication examples that do not command motion.

Avoid as first tests:

* Walking commands.
* Velocity commands.
* Posture commands.
* Balance commands.
* Servo or motor commands.
* Firmware updates.

Important:

```text
Do not run motion-related SDK examples until the command behavior is reviewed and the robot is physically secured.
```

---

## Example SDK Test Log Template

Use this template before running any SDK example.

```markdown
## SDK Test Log

Date:
Operator:
Host PC:
Operating system:
SDK repository:
SDK commit:
Robot IP:
Robot state:
Example name:
Command used:

## Safety Check

- [ ] Robot is powered safely
- [ ] Robot is not walking
- [ ] Enough space around the robot
- [ ] Backup completed
- [ ] Test is read-only or reviewed
- [ ] Emergency stop / remote controller available

## Expected Result

## Actual Result

## Notes

## Follow-up Actions
```

Save it as:

```bash
nano ~/go1_development/notes/sdk_test_log.md
```

---

## ROS2 Workspace Setup for Go1

After ROS2 is installed, create or use the Go1 ROS2 workspace:

```bash
cd ~/go1_development/ros2_ws/src
```

Clone or copy the ROS2 bridge / Go1 ROS2 package provided by the instructor, laboratory, or official source:

```bash
git clone <go1-ros2-bridge-repository-url>
```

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

Source the workspace:

```bash
source install/setup.bash
```

Verify packages:

```bash
ros2 pkg list | grep -Ei "unitree|go1|bridge"
```

Status:

```text
ROS2 workspace setup is documentation-based and pending live validation.
```

---

## ROS2 Environment Verification

Run:

```bash
ros2 doctor
```

List ROS2 topics:

```bash
ros2 topic list
```

If no ROS2 nodes are running, the topic list may be empty or only show default topics.

This is acceptable during setup.

Check the ROS domain ID:

```bash
echo $ROS_DOMAIN_ID
```

If the project requires a specific ROS domain, set it explicitly:

```bash
export ROS_DOMAIN_ID=<domain-id>
```

To make it permanent:

```bash
echo "export ROS_DOMAIN_ID=<domain-id>" >> ~/.bashrc
```

Use the domain ID required by the project or instructor.

---

## Recommended Environment Record

Create a setup record:

```bash
cat > ~/go1_development/notes/development_environment_record.md << 'EOF'
# Go1 Development Environment Record

Date:
Operator:
Host PC:
Operating system:
Ubuntu version:
ROS2 distribution:
Python version:
CMake version:
GCC version:
G++ version:

## SDK

SDK source:
SDK branch:
SDK commit:
SDK build status:

## ROS2 Workspace

Workspace path:
ROS2 packages:
Build status:

## Robot Communication

Robot WiFi:
Master ping:
Master SSH:
Head Nano SSH:
Body Nano SSH:
Abdomen Nano SSH:

## Known Issues

## Notes

EOF
```

Fill this file after completing the setup.

---

## Troubleshooting

| Problem                         | Possible Cause                        | Suggested Action                                 |
| ------------------------------- | ------------------------------------- | ------------------------------------------------ |
| `ros2: command not found`       | ROS2 environment not sourced          | Run `source /opt/ros/<distro>/setup.bash`        |
| `colcon: command not found`     | Colcon not installed                  | Install `python3-colcon-common-extensions`       |
| `rosdep: command not found`     | rosdep not installed                  | Install `python3-rosdep`                         |
| SDK build fails at `cmake ..`   | Missing dependencies or wrong folder  | Check README of SDK and install missing packages |
| SDK build fails at `make`       | Compiler error or missing library     | Save build log and inspect first error           |
| Cannot ping `192.168.12.1`      | Host not connected to robot WiFi      | Reconnect to robot WiFi                          |
| SSH to Master fails             | Robot unavailable or wrong network    | Ping first, then retry SSH                       |
| ROS2 package not listed         | Workspace not sourced or build failed | Run `source install/setup.bash`                  |
| `ros2 topic list` is empty      | No ROS2 nodes running                 | Start a node or bridge first                     |
| Robot powers off during testing | Power instability                     | Stop testing and document limitation             |

---

## Known Limitations

The following limitations affected SDK setup validation:

* The SDK setup was not fully validated on live hardware.
* SDK examples were not executed against the live robot.
* Motion-related examples were not tested by design for safety.
* ROS2 bridge build and runtime behavior remain pending.
* External internet access from the robot was not validated.
* The robot showed unstable power behavior during later laboratory sessions.

---

## Final SDK Setup Summary

| Item                            | Status                          |
| ------------------------------- | ------------------------------- |
| Host PC development folder      | Documented                      |
| Basic Linux development tools   | Documented                      |
| ROS2 environment                | Documented                      |
| ROS2 workspace creation         | Documented                      |
| Unitree SDK clone/copy workflow | Documented                      |
| Unitree SDK build workflow      | Documented                      |
| Robot network verification      | Partially lab validated         |
| SDK live robot examples         | Pending                         |
| ROS2 bridge build               | Pending                         |
| Motion examples                 | Not tested by design for safety |

---

## Open Questions

The following items remain pending:

* Confirm the exact Unitree SDK repository used by the laboratory.
* Confirm the exact ROS2 bridge repository used by the project.
* Validate SDK build on the final host PC.
* Validate read-only SDK examples with the live robot.
* Validate ROS2 bridge build.
* Validate ROS2 communication with the live robot.
* Define which SDK examples are safe for first-time users.
* Define whether Docker should be used for a reproducible development environment.
