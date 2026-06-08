# Safe Software Updates

## Purpose

This section documents how to update software components safely on the Unitree Go1.

The goal is not to encourage blind system updates, but to provide a controlled workflow for checking the robot state, deciding whether an update is necessary, backing up first, and reducing the risk of breaking robot functionality.

This section covers:

* Pre-update diagnostics.
* Backup requirements before updates.
* Internet connectivity checks.
* APT package update policy.
* Git-based SDK update policy.
* ROS/ROS2 update considerations.
* Camera-related update considerations.
* Offline update considerations.
* Rollback strategy.
* Known limitations from laboratory testing.

---

## Validation Status

Status: **Pre-update diagnostic workflow validated in laboratory**

The following procedures were validated in the laboratory:

* Master node diagnostic snapshot.
* Head Nano diagnostic snapshot.
* Body Nano diagnostic snapshot.
* Network and internet connectivity checks.
* Identification of update limitations caused by missing or unstable internet access.
* Documentation of safe update policy.

The following actions were **not** performed by design for safety:

* No `sudo apt upgrade`.
* No `sudo apt dist-upgrade`.
* No `git pull`.
* No `pip install --upgrade`.
* No services were stopped, disabled, restarted, or replaced.
* No system files were modified.
* No live software update was executed.

Actual software updates remain **not tested** because the robot did not maintain stable internet access and later showed unstable power behavior.

---

## Important Safety Warning

Do not update the robot blindly.

Avoid running the following commands without a backup, clear purpose, and rollback plan:

```bash
sudo apt upgrade
sudo apt dist-upgrade
sudo apt autoremove
sudo apt full-upgrade
git pull
pip install --upgrade
sudo systemctl stop
sudo systemctl disable
sudo systemctl restart
```

System-wide updates can break:

* Robot startup behavior.
* Network access.
* SSH access.
* Camera processes.
* ROS/ROS2 environments.
* SDK dependencies.
* Autostart scripts.
* Low-level robot services.

---

## Update Policy

Use the following policy before updating anything on the robot:

1. Create validated backups first.
2. Record the current system state.
3. Confirm available disk space.
4. Confirm internet connectivity.
5. Identify exactly what needs to be updated.
6. Update only one component at a time.
7. Avoid system-wide upgrades unless absolutely necessary.
8. Document every command used.
9. Verify robot behavior after each change.
10. Keep a rollback plan ready.

Recommended update philosophy:

```text
Do not update because an update exists.
Update only when there is a clear reason.
```

Examples of valid reasons:

* A required SDK dependency is missing.
* A known bug is fixed in a newer version.
* A specific ROS/ROS2 package is required.
* A development tool is missing.
* The instructor or lab requires a specific version.

---

## Required Backups Before Updating

Before any update, complete the backup workflow documented in:

```text
docs/02-safety-maintenance-and-recovery/01-backups/
```

At minimum, the following should exist:

```text
backup_notes.md
BACKUP_MANIFEST.txt
SHA256SUMS.txt
master_pi_192.168.12.1/
nano_head_192.168.123.13/
nano_body_192.168.123.14/
```

Validated backup archives should pass:

```bash
tar -tzf <archive>.tar.gz
```

and:

```bash
shasum -a 256 -c SHA256SUMS.txt
```

Do not proceed with updates if the backup archives are corrupt, incomplete, or not verified.

---

## Pre-Update Diagnostic Folder

Create a folder to store diagnostic snapshots.

```bash
cd ~/go1_backups/go1_backup_YYYY-MM-DD_HH-MM-SS
mkdir -p update_diagnostics
```

The laboratory session used:

```text
~/go1_backups/go1_backup_2026-06-03_14-33-01
```

---

## Master Node Pre-Update Diagnostic

Run this from the host PC.

```bash
ssh pi@192.168.12.1 "
echo '===== DATE ====='
date
echo '===== HOSTNAME ====='
hostname
echo '===== OS RELEASE ====='
cat /etc/os-release 2>/dev/null || true
echo '===== KERNEL ====='
uname -a
echo '===== DISK USAGE ====='
df -h
echo '===== NETWORK ====='
ip a
ip route
echo '===== PYTHON ====='
python3 --version 2>/dev/null || true
python --version 2>/dev/null || true
echo '===== ROS / ROS2 ====='
which roscore 2>/dev/null || true
which roslaunch 2>/dev/null || true
which ros2 2>/dev/null || true
echo '===== APT SOURCES ====='
ls -la /etc/apt/sources.list /etc/apt/sources.list.d 2>/dev/null || true
cat /etc/apt/sources.list 2>/dev/null || true
echo '===== INSTALLED UNITREE / ROS / CAMERA PACKAGES ====='
dpkg -l | grep -Ei 'ros|unitree|camera|opencv|python|cmake|gcc|g++' || true
echo '===== GIT REPOSITORIES ====='
find /home/pi -maxdepth 5 -name .git -type d 2>/dev/null
echo '===== ROBOT RELATED PROCESSES ====='
ps aux | grep -E 'ros|unitree|camera|mqtt|sport|udp|go1' | grep -v grep || true
" | tee update_diagnostics/master_update_diagnostic.txt
```

Laboratory status: **Validated**

---

## Head Nano Pre-Update Diagnostic

Run this from the host PC.

```bash
ssh unitree@192.168.123.13 "
echo '===== DATE ====='
date
echo '===== HOSTNAME ====='
hostname
echo '===== OS RELEASE ====='
cat /etc/os-release 2>/dev/null || true
echo '===== KERNEL ====='
uname -a
echo '===== DISK USAGE ====='
df -h
echo '===== NETWORK ====='
ip a
ip route
echo '===== PYTHON ====='
python3 --version 2>/dev/null || true
python --version 2>/dev/null || true
echo '===== ROS / ROS2 ====='
which roscore 2>/dev/null || true
which roslaunch 2>/dev/null || true
which ros2 2>/dev/null || true
echo '===== APT SOURCES ====='
ls -la /etc/apt/sources.list /etc/apt/sources.list.d 2>/dev/null || true
cat /etc/apt/sources.list 2>/dev/null || true
echo '===== INSTALLED UNITREE / ROS / CAMERA PACKAGES ====='
dpkg -l | grep -Ei 'ros|unitree|camera|opencv|python|cmake|gcc|g++' || true
echo '===== GIT REPOSITORIES ====='
find /home/unitree -maxdepth 5 -name .git -type d 2>/dev/null
echo '===== CAMERA / AI PROCESSES ====='
ps aux | grep -E 'point_cloud_node|mqttControlNode|live_human_pose|camera|ros' | grep -v grep || true
" | tee update_diagnostics/head_nano_update_diagnostic.txt
```

Laboratory status: **Validated**

---

## Body Nano Pre-Update Diagnostic

Run this from the host PC.

```bash
ssh unitree@192.168.123.14 "
echo '===== DATE ====='
date
echo '===== HOSTNAME ====='
hostname
echo '===== OS RELEASE ====='
cat /etc/os-release 2>/dev/null || true
echo '===== KERNEL ====='
uname -a
echo '===== DISK USAGE ====='
df -h
echo '===== NETWORK ====='
ip a
ip route
echo '===== PYTHON ====='
python3 --version 2>/dev/null || true
python --version 2>/dev/null || true
echo '===== ROS / ROS2 ====='
which roscore 2>/dev/null || true
which roslaunch 2>/dev/null || true
which ros2 2>/dev/null || true
echo '===== APT SOURCES ====='
ls -la /etc/apt/sources.list /etc/apt/sources.list.d 2>/dev/null || true
cat /etc/apt/sources.list 2>/dev/null || true
echo '===== INSTALLED UNITREE / ROS / CAMERA PACKAGES ====='
dpkg -l | grep -Ei 'ros|unitree|camera|opencv|python|cmake|gcc|g++' || true
echo '===== GIT REPOSITORIES ====='
find /home/unitree -maxdepth 5 -name .git -type d 2>/dev/null
echo '===== CAMERA / AI PROCESSES ====='
ps aux | grep -E 'point_cloud_node|mqttControlNode|live_human_pose|camera|ros' | grep -v grep || true
" | tee update_diagnostics/body_nano_update_diagnostic.txt
```

Laboratory status: **Validated**

---

## Verify Diagnostic Files

After running the diagnostics, verify that the files were created.

```bash
ls -lh update_diagnostics/
```

Expected files:

```text
master_update_diagnostic.txt
head_nano_update_diagnostic.txt
body_nano_update_diagnostic.txt
```

Check that the files contain output:

```bash
wc -l update_diagnostics/*.txt
```

Laboratory status: **Validated**

---

## Internet Connectivity Check

Before running any online update, verify whether the robot has internet access.

### Master Connectivity Check

```bash
ssh pi@192.168.12.1 "
echo '===== MASTER INTERNET CONNECTIVITY CHECK ====='
echo '===== DATE ====='
date
echo '===== HOSTNAME ====='
hostname
echo '===== ROUTE ====='
ip route
echo '===== DNS CONFIG ====='
cat /etc/resolv.conf
echo '===== PING ROBOT AP ====='
ping -c 3 192.168.12.1 2>/dev/null || true
echo '===== PING INTERNAL MASTER NETWORK ====='
ping -c 3 192.168.123.161 2>/dev/null || true
echo '===== PING PUBLIC IP ====='
ping -c 3 8.8.8.8 2>/dev/null || true
echo '===== PING DOMAIN ====='
ping -c 3 google.com 2>/dev/null || true
" | tee update_diagnostics/master_connectivity_check.txt
```

Laboratory observation:

```text
ping 8.8.8.8 failed with Destination Host Unreachable.
```

This means the robot did not have usable internet access from the tested network configuration.

---

### Head Nano Connectivity Check

```bash
ssh unitree@192.168.123.13 "
echo '===== HEAD NANO INTERNET CONNECTIVITY CHECK ====='
echo '===== DATE ====='
date
echo '===== HOSTNAME ====='
hostname
echo '===== ROUTE ====='
ip route
echo '===== DNS CONFIG ====='
cat /etc/resolv.conf
echo '===== PING MASTER ====='
ping -c 3 192.168.123.161 2>/dev/null || true
echo '===== PING PUBLIC IP ====='
ping -c 3 8.8.8.8 2>/dev/null || true
echo '===== PING DOMAIN ====='
ping -c 3 google.com 2>/dev/null || true
" | tee update_diagnostics/head_nano_connectivity_check.txt
```

Laboratory status: **Connectivity check documented**

---

### Body Nano Connectivity Check

```bash
ssh unitree@192.168.123.14 "
echo '===== BODY NANO INTERNET CONNECTIVITY CHECK ====='
echo '===== DATE ====='
date
echo '===== HOSTNAME ====='
hostname
echo '===== ROUTE ====='
ip route
echo '===== DNS CONFIG ====='
cat /etc/resolv.conf
echo '===== PING MASTER ====='
ping -c 3 192.168.123.161 2>/dev/null || true
echo '===== PING PUBLIC IP ====='
ping -c 3 8.8.8.8 2>/dev/null || true
echo '===== PING DOMAIN ====='
ping -c 3 google.com 2>/dev/null || true
" | tee update_diagnostics/body_nano_connectivity_check.txt
```

Laboratory status: **Connectivity check documented**

---

## Laboratory Internet Access Result

During testing, the robot could communicate inside its internal networks, but external internet access was not available from the tested setup.

Observed network facts:

```text
eth0: 192.168.123.161
wlan1: 192.168.12.1
wlan0: candidate interface for external WiFi
```

The robot Access Point was running on `wlan1`, so this interface should not be modified during normal remote access.

The interface `wlan0` was identified as the candidate interface for connecting the robot to an external WiFi network.

A hidden laboratory WiFi connection was attempted using:

```text
wlan0
wpa_supplicant
dhclient
scan_ssid=1
```

However, the test could not be completed because the robot became unstable and powered off.

Final status:

```text
Internal robot network: available
External internet access: not validated
Online updates from the current robot network: not recommended
```

---

## Update Categories

Software updates should be separated into categories.

| Update Type                              | Examples                                        | Risk Level    |
| ---------------------------------------- | ----------------------------------------------- | ------------- |
| Documentation updates                    | GitLab Markdown changes                         | Low           |
| Host PC development updates              | Local SDK or ROS2 workspace on host PC          | Low / Medium  |
| Git repository updates                   | `unitree_legged_sdk`, `unitree_ros`, camera SDK | Medium        |
| Python package updates                   | `pip install`, Python dependencies              | Medium        |
| APT package updates                      | `apt install`, `apt upgrade`                    | Medium / High |
| ROS/ROS2 updates                         | ROS packages, middleware, bridge dependencies   | Medium / High |
| Camera software updates                  | Camera SDK, autostart camera processes          | High          |
| System-wide upgrades                     | `apt upgrade`, `dist-upgrade`, OS-level changes | High          |
| Firmware or low-level controller updates | Robot firmware, motion controller               | Very High     |

---

## Safe Commands Before Updating

The following commands are safe because they inspect the current state without installing or changing packages.

```bash
date
hostname
cat /etc/os-release
uname -a
df -h
ip a
ip route
python3 --version
which ros2
which roscore
which roslaunch
find /home/pi -maxdepth 5 -name .git -type d
find /home/unitree -maxdepth 5 -name .git -type d
git status
git remote -v
git branch
git rev-parse HEAD
```

---

## Risky Commands

The following commands should not be run casually on the robot:

```bash
sudo apt upgrade
sudo apt dist-upgrade
sudo apt full-upgrade
sudo apt autoremove
git pull
pip install --upgrade
sudo systemctl restart
sudo systemctl stop
sudo systemctl disable
```

These commands may change system behavior, remove dependencies, update libraries, or break robot-specific software.

---

## APT Update Policy

APT updates should only be performed when:

* Backups are complete and verified.
* The robot has stable internet access.
* The user knows exactly which package must be installed or updated.
* There is enough disk space.
* The change can be tested immediately.
* A rollback plan exists.

### Do Not Start With Full System Upgrades

Avoid starting with:

```bash
sudo apt upgrade
sudo apt dist-upgrade
sudo apt full-upgrade
```

These commands can update many packages at once and may break compatibility with robot-specific software.

### Safer APT Inspection

The following command refreshes package metadata but does not install packages:

```bash
sudo apt update
```

Use this only if the robot has stable internet access.

Then inspect available upgrades:

```bash
apt list --upgradable
```

### Safer Package-Specific Update

If a specific package must be updated:

```bash
sudo apt install --only-upgrade <package-name>
```

Document the package name, reason, previous version, and new version.

Status: **Policy documented, not executed during laboratory testing**

---

## Git Repository Update Policy

Do not run `git pull` immediately.

First inspect the repository.

```bash
cd <repository>
git status
git remote -v
git branch
git rev-parse HEAD
```

Save the current commit:

```bash
git rev-parse HEAD > BEFORE_UPDATE_COMMIT.txt
```

Fetch changes without applying them:

```bash
git fetch
```

Inspect incoming commits:

```bash
git log --oneline HEAD..origin/main
```

Only after review, apply a fast-forward update:

```bash
git pull --ff-only
```

If the update breaks the workspace, roll back:

```bash
git reset --hard <previous-commit>
```

Status: **Policy documented, not executed during laboratory testing**

---

## ROS / ROS2 Update Considerations

ROS and ROS2 updates should be handled carefully because they may change dependencies, message definitions, build behavior, or runtime compatibility.

Before updating ROS/ROS2-related components:

1. Identify the active ROS environment.
2. Check whether ROS1, ROS2, or both are installed.
3. Identify workspaces such as:

```text
catkin_ws
ros2_ws
colcon_ws
```

4. Backup the workspace.
5. Record current package versions.
6. Rebuild in a test workspace first.
7. Avoid overwriting the working robot environment.

Useful commands:

```bash
which roscore
which roslaunch
which ros2
printenv | grep -E 'ROS|AMENT|COLCON'
find /home/pi -maxdepth 5 -type d -name src
find /home/unitree -maxdepth 5 -type d -name src
```

Status: **Diagnostic workflow validated, ROS/ROS2 updates not executed**

---

## Camera SDK Update Considerations

Camera-related updates are high risk because camera processes may already be running.

Known camera-related processes observed during laboratory testing included:

```text
point_cloud_node
mqttControlNode
```

Before updating camera-related software:

1. Backup camera-related folders.
2. Record running camera processes.
3. Identify which Nano is being modified.
4. Avoid stopping camera services unless required.
5. Test updates on one node at a time.
6. Keep a rollback copy of the previous camera folder.

Relevant backup folders:

```text
/home/unitree/Unitree/autostart/camerarosnode
/home/unitree/Unitree/autostart/imageai
```

A folder named:

```text
/home/unitree/UnitreecameraSDK
```

was referenced in the backup procedure but was not present on the tested Head and Body Nanos.

Status: **Update policy documented, camera updates not executed**

---

## Offline Update Considerations

Because external internet access was not validated, some updates may need to be performed offline.

Possible offline approaches:

* Download packages on the host PC.
* Transfer files using `scp`.
* Use a USB drive.
* Use a local package cache.
* Clone or download repositories on the host PC first.
* Transfer source code to the robot only after review.

Example transfer:

```bash
scp package_or_archive.tar.gz pi@192.168.12.1:/tmp/
```

Do not install transferred packages until they have been reviewed and a backup exists.

---

## Rollback Strategy

Every update should have a rollback strategy.

### For Git Repositories

Before updating:

```bash
git rev-parse HEAD > BEFORE_UPDATE_COMMIT.txt
```

Rollback:

```bash
git reset --hard <previous-commit>
```

### For Configuration Files

Before replacing a file:

```bash
cp file file.before_update
```

or remotely:

```bash
ssh pi@192.168.12.1 "cp /path/to/file /tmp/file.before_update"
```

### For APT Packages

APT rollback can be difficult. Avoid package updates unless necessary.

Document:

* Package name.
* Previous version.
* New version.
* Reason for update.
* Commands used.
* Test result.

### For Camera or SDK Folders

Before replacing a folder:

```bash
cp -a folder folder.before_update
```

or create a tar archive:

```bash
tar -czf folder_before_update.tar.gz folder
```

---

## Update Log Template

Use this template for every update.

```markdown
## Update Log Entry

Date:
Operator:
Robot:
Subsystem:
Node:
Reason for update:

## Backup Confirmation

- [ ] Backup completed
- [ ] Backup verified with `tar -tzf`
- [ ] Backup verified with SHA256
- [ ] Restore dry-run available

## Pre-Update State

OS:
Kernel:
Disk usage:
Current version:
Current commit:
Running processes:

## Update Plan

Commands to run:

Expected result:

Rollback plan:

## Result

- [ ] Update completed
- [ ] Robot reachable after update
- [ ] SSH works
- [ ] Relevant process still works
- [ ] SDK/ROS test passed
- [ ] Issue observed

Notes:
```

---

## Laboratory Validation Summary

| Item                            | Status                          |
| ------------------------------- | ------------------------------- |
| Master pre-update diagnostic    | Validated                       |
| Head Nano pre-update diagnostic | Validated                       |
| Body Nano pre-update diagnostic | Validated                       |
| Internet connectivity check     | Validated                       |
| Stable internet access          | Not available                   |
| Hidden WiFi attempt on `wlan0`  | Attempted but not completed     |
| `sudo apt update`               | Not executed                    |
| `sudo apt upgrade`              | Not executed                    |
| `git pull`                      | Not executed                    |
| `pip install --upgrade`         | Not executed                    |
| Service restart/disable         | Not executed                    |
| Actual update execution         | Not tested by design for safety |

---

## Known Limitations

The following limitations affected update validation:

* The robot did not have stable internet access from the tested network configuration.
* `ping 8.8.8.8` failed from the master node.
* Hidden laboratory WiFi connection was attempted but not completed.
* The robot showed unstable power behavior and powered off during later testing.
* Abdomen Nano `192.168.123.15` remained inaccessible by SSH due to unavailable credentials.
* Actual updates were intentionally not executed to avoid damaging the robot environment.

---

## Final Recommendation

For the current robot state, the recommended update policy is:

```text
Do not perform online or system-wide updates directly on the robot until stable internet access, validated backups, and a rollback plan are available.
```

Recommended workflow:

1. Backup first.
2. Verify backups.
3. Run diagnostics.
4. Confirm internet access.
5. Identify the exact component to update.
6. Update only one component at a time.
7. Test immediately.
8. Document the result.
9. Keep rollback files.

---

## Open Questions

The following items remain pending:

* Validate a stable internet connection for the robot.
* Define whether updates should be performed through Ethernet, internet sharing, or external WiFi.
* Confirm whether `wlan0` can reliably connect to hidden laboratory WiFi.
* Confirm whether full system updates are ever required.
* Define safe package update examples.
* Validate Git-based SDK update workflow on a non-critical test repository.
* Validate ROS2 bridge update workflow.
* Validate camera SDK update workflow.
* Define how to recover if an update breaks SSH, camera services, or ROS/ROS2 communication.
