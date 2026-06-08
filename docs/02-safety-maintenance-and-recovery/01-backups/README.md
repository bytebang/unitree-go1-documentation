# Backups

## Purpose

This section documents how to create backups of the Unitree Go1 subsystems before modifying software, SDKs, ROS/ROS2 workspaces, camera tools, network settings, or system configuration.

The goal is to provide a safe, reproducible, and laboratory-tested backup workflow for users working with the robot.

This procedure was validated in the laboratory within the tested scope on 2026-06-03.

---

## Validation Status

Status: **Lab validated within tested scope**

The backup workflow was validated for the following systems:

* Master / Raspberry Pi side through `pi@192.168.12.1`.
* Head Nano through `unitree@192.168.123.13`.
* Body Nano through `unitree@192.168.123.14`.

The following procedures were tested successfully:

* Master node inventory backup.
* Master network configuration backup.
* Master essential `/home/pi` backup.
* Head Nano inventory backup.
* Head Nano camera-related backup.
* Body Nano inventory backup.
* Body Nano camera-related backup.
* Archive verification using `tar -tzf`.
* SHA256 checksum generation and verification.
* Local extraction dry-run on the host PC.

The following procedures remain pending or intentionally untested:

* Abdomen Nano backup at `192.168.123.15`, because valid SSH credentials were not available.
* Full `/home/pi` backup, because the attempted archive produced a truncated file.
* Full disk image / SD card clone, because this requires a separate validated imaging procedure.
* Live restore over system files, because restore tests were intentionally limited to safe dry-runs.

During later laboratory sessions, the robot also showed unstable power behavior and unexpected shutdowns. Because of this, additional validation was limited and some procedures are documented as pending rather than presented as fully tested.

---

## Important Safety Notes

Do not run destructive commands during backup.

Do not use commands such as:

```bash
dd
rm -rf
mkfs
fdisk
parted
sudo apt upgrade
sudo systemctl disable
```

unless a separate validated procedure exists.

This section only uses non-destructive commands such as:

```bash
ssh
scp
tar
find
ls
df
ip
shasum
```

The validated backup workflow does not overwrite files on the robot. It only reads files, creates archives, transfers them to the host PC, and verifies them.

---

## Backup Scope

The Unitree Go1 is a multi-computer system. A complete backup strategy should consider the master computer and the onboard vision nodes.

| Subsystem                    |        IP Address | Access Tested                            | Backup Status          |
| ---------------------------- | ----------------: | ---------------------------------------- | ---------------------- |
| Master / Raspberry Pi side   |    `192.168.12.1` | `pi@192.168.12.1`                        | Validated              |
| Master / high-level computer | `192.168.123.161` | `unitree@192.168.123.161`                | Password not validated |
| Head Nano                    |  `192.168.123.13` | `unitree@192.168.123.13`                 | Validated              |
| Body Nano                    |  `192.168.123.14` | `unitree@192.168.123.14`                 | Validated              |
| Abdomen Nano                 |  `192.168.123.15` | Ping worked, SSH credentials unavailable | Pending                |

---

## Recommended Backup Folder on Host PC

Create a dedicated folder on the host computer.

```bash
mkdir -p ~/go1_backups
cd ~/go1_backups

DATE=$(date +%Y-%m-%d_%H-%M-%S)
BACKUP_DIR="go1_backup_$DATE"

mkdir -p "$BACKUP_DIR"
cd "$BACKUP_DIR"

pwd
```

Expected result:

```text
/Users/<user>/go1_backups/go1_backup_YYYY-MM-DD_HH-MM-SS
```

For the laboratory validation, the folder used was:

```text
~/go1_backups/go1_backup_2026-06-03_14-33-01
```

---

## Create a Backup Notes File

Create a notes file to document the session.

```bash
cat > backup_notes.md << 'EOF'
# Go1 Backup Notes

Date:
Robot ID:
Location:
Operator:
Connection method:
Host PC:
Backup status:

## Notes

## Problems Encountered

## Validation Results

EOF
```

This file should be updated during the backup session.

---

## Master Node Backup

### Validated Access Method

The validated access method for the master side was:

```bash
ssh pi@192.168.12.1
```

The following access method was tested but did not accept the tested password:

```bash
ssh unitree@192.168.123.161
```

### Verify Connection

```bash
ping -c 4 192.168.12.1
ssh -o ConnectTimeout=10 pi@192.168.12.1 "hostname; date"
```

Expected result:

```text
raspberrypi
<current date>
```

---

## Master Inventory Backup

This step only reads system information and stores it on the host PC.

```bash
NODE_NAME="master_pi_192.168.12.1"
NODE_IP="192.168.12.1"
NODE_USER="pi"

mkdir -p "$NODE_NAME"

ssh -o ConnectTimeout=10 $NODE_USER@$NODE_IP "
echo '===== DATE ====='
date
echo '===== HOSTNAME ====='
hostname
echo '===== KERNEL ====='
uname -a
echo '===== OS RELEASE ====='
cat /etc/os-release 2>/dev/null || true
echo '===== IP ADDRESSES ====='
ip a
echo '===== ROUTES ====='
ip route
echo '===== DISK USAGE ====='
df -h
echo '===== BLOCK DEVICES ====='
lsblk
echo '===== RUNNING PROCESSES ====='
ps aux
" | tee "$NODE_NAME/inventory.txt"
```

Verify:

```bash
ls -lh master_pi_192.168.12.1/
```

Expected result:

```text
inventory.txt
```

Laboratory status: **Validated**

---

## Master Network Configuration Backup

This backs up important network-related configuration files.

```bash
NODE_NAME="master_pi_192.168.12.1"
NODE_IP="192.168.12.1"
NODE_USER="pi"
DATE=$(date +%Y-%m-%d_%H-%M-%S)

mkdir -p "$NODE_NAME"

ssh -o ConnectTimeout=10 $NODE_USER@$NODE_IP "
tar --ignore-failed-read -czf /tmp/${NODE_NAME}_network_config_${DATE}.tar.gz \
/etc/hostname \
/etc/hosts \
/etc/network \
/etc/netplan \
/etc/wpa_supplicant \
/etc/systemd/network \
/etc/NetworkManager \
/etc/resolv.conf \
/etc/dhcpcd.conf 2>/tmp/${NODE_NAME}_network_backup_errors.txt || true
"

scp $NODE_USER@$NODE_IP:/tmp/${NODE_NAME}_network_config_${DATE}.tar.gz "$NODE_NAME/"
scp $NODE_USER@$NODE_IP:/tmp/${NODE_NAME}_network_backup_errors.txt "$NODE_NAME/" || true
```

Verify:

```bash
ls -lh master_pi_192.168.12.1/
tar -tzf master_pi_192.168.12.1/*network_config*.tar.gz | head
cat master_pi_192.168.12.1/*network_backup_errors.txt
```

Expected archive contents may include:

```text
etc/hostname
etc/hosts
etc/network/
etc/network/interfaces
```

Known warning from laboratory test:

```text
/etc/netplan: Cannot stat: No such file or directory
```

This warning is acceptable. It means the system does not use `/etc/netplan`.

Laboratory status: **Validated**

---

## Master Essential Home Backup

A full `/home/pi` backup was attempted during laboratory testing, but the resulting archive produced:

```text
tar: Truncated input file
```

Therefore, full `/home/pi` backup is **not validated**.

The validated approach is to back up only essential files and folders.

```bash
NODE_NAME="master_pi_192.168.12.1"
NODE_IP="192.168.12.1"
NODE_USER="pi"
DATE=$(date +%Y-%m-%d_%H-%M-%S)

ssh -o ConnectTimeout=10 $NODE_USER@$NODE_IP "
tar --ignore-failed-read \
--exclude='/home/pi/.ros/log' \
-czf /tmp/${NODE_NAME}_home_pi_essential_${DATE}.tar.gz \
/home/pi/Unitree \
/home/pi/.ssh \
/home/pi/.bashrc \
/home/pi/.profile \
/home/pi/.ros \
2>/tmp/${NODE_NAME}_home_essential_backup_errors.txt || true
"

scp $NODE_USER@$NODE_IP:/tmp/${NODE_NAME}_home_pi_essential_${DATE}.tar.gz "$NODE_NAME/"
scp $NODE_USER@$NODE_IP:/tmp/${NODE_NAME}_home_essential_backup_errors.txt "$NODE_NAME/" || true
```

Verify:

```bash
ls -lh master_pi_192.168.12.1/
tar -tzf master_pi_192.168.12.1/*home_pi_essential*.tar.gz | head
cat master_pi_192.168.12.1/*home_essential_backup_errors.txt
```

Expected archive contents may include:

```text
home/pi/Unitree/
home/pi/Unitree/sdk/
home/pi/.ssh/
home/pi/.bashrc
home/pi/.profile
```

Known warning from laboratory test:

```text
Permission denied
```

This occurred for some ROS cache files. The essential backup was still considered valid because the important folders and files were included and the archive passed extraction tests.

Laboratory status: **Validated**

---

## Head Nano Backup

### Validated Access Method

```bash
ssh unitree@192.168.123.13
```

### Head Nano Inventory

````bash
NODE_NAME="nano_head_192.168.123.13"
NODE_IP="192.168.123.13"
NODE_USER="unitree"

mkdir -p "$NODE_NAME"

ssh -o ConnectTimeout=10 $NODE_USER@$NODE_IP "
echo '===== DATE ====='
date
 test:

```text
Permission denied
````

This occurred for some ROS cache files. The essential backup was still considered valid because the important folders and files were included and the archive passed extraction tests.

Laboratory status: **Validated**

---

## Head Nano Backup

### Validatedecho '===== HOSTNAME ====='

hostname
echo '===== KERNEL ====='
uname -a
echo '===== OS RELEASE ====='
cat /etc/os-release 2>/dev/null || true
echo '===== IP ADDRESSES ====='
ip a
echo '===== ROUTES ====='
ip route
echo '===== DISK USAGE ====='
df -h
echo '===== BLOCK DEVICES ====='
lsblk
echo '===== CAMERA PROCESSES ====='
ps aux | grep -E 'point_cloud_node|mqttControlNode|live_human_pose' | grep -v grep || true
" | tee "$NODE_NAME/inventory.txt"

````

Laboratory observations:

```text
Hostname: unitree-desktop
OS: Ubuntu 18.04.5 LTS
Kernel: 4.9.201-tegra
Disk usage: approximately 86% used
Camera processes: point_cloud_node and mqttControlNode were running
````

Laboratory status: **Validated**

---

## Head Nano Camera-Related Backup

```bash
NODE_NAME="nano_head_192.168.123.13"
NODE_IP="192.168.123.13"
NODE_USER="unitree"
DATE=$(date +%Y-%m-%d_%H-%M-%S)

mkdir -p "$NODE_NAME"

ssh -o ConnectTimeout=10 $NODE_USER@$NODE_IP "
tar --ignore-failed-read \
-czf /tmp/${NODE_NAME}_camera_related_${DATE}.tar.gz \
/home/unitree/UnitreecameraSDK \
/home/unitree/Unitree/autostart/camerarosnode \
/home/unitree/Unitree/autostart/imageai \
2>/tmp/${NODE_NAME}_camera_related_backup_errors.txt || true
"

scp $NODE_USER@$NODE_IP:/tmp/${NODE_NAME}_camera_related_${DATE}.tar.gz "$NODE_NAME/"
scp $NODE_USER@$NODE_IP:/tmp/${NODE_NAME}_camera_related_backup_errors.txt "$NODE_NAME/" || true
```

Verify:

```bash
ls -lh nano_head_192.168.123.13/
tar -tzf nano_head_192.168.123.13/*camera_related*.tar.gz | head
cat nano_head_192.168.123.13/*camera_related_backup_errors.txt
```

Known warning:

```text
/home/unitree/UnitreecameraSDK: Cannot stat: No such file or directory
```

This warning was acceptable during testing because the camera autostart folders were backed up successfully.

Laboratory status: **Validated with warning**

---

## Body Nano Backup

### Validated Access Method

```bash
ssh unitree@192.168.123.14
```

### Body Nano Inventory

```bash
NODE_NAME="nano_body_192.168.123.14"
NODE_IP="192.168.123.14"
NODE_USER="unitree"

mkdir -p "$NODE_NAME"

ssh -o ConnectTimeout=10 $NODE_USER@$NODE_IP "
echo '===== DATE ====='
date
echo '===== HOSTNAME ====='
hostname
echo '===== KERNEL ====='
uname -a
echo '===== OS RELEASE ====='
cat /etc/os-release 2>/dev/null || true
echo '===== IP ADDRESSES ====='
ip a
echo '===== ROUTES ====='
ip route
echo '===== DISK USAGE ====='
df -h
echo '===== BLOCK DEVICES ====='
lsblk
echo '===== CAMERA / AI PROCESSES ====='
ps aux | grep -E 'point_cloud_node|mqttControlNode|live_human_pose' | grep -v grep || true
" | tee "$NODE_NAME/inventory.txt"
```

Laboratory status: **Validated**

### Body Nano Camera-Related Backup

```bash
NODE_NAME="nano_body_192.168.123.14"
NODE_IP="192.168.123.14"
NODE_USER="unitree"
DATE=$(date +%Y-%m-%d_%H-%M-%S)

mkdir -p "$NODE_NAME"

ssh -o ConnectTimeout=10 $NODE_USER@$NODE_IP "
tar --ignore-failed-read \
-czf /tmp/${NODE_NAME}_camera_related_${DATE}.tar.gz \
/home/unitree/UnitreecameraSDK \
/home/unitree/Unitree/autostart/camerarosnode \
/home/unitree/Unitree/autostart/imageai \
2>/tmp/${NODE_NAME}_camera_related_backup_errors.txt || true
"

scp $NODE_USER@$NODE_IP:/tmp/${NODE_NAME}_camera_related_${DATE}.tar.gz "$NODE_NAME/"
scp $NODE_USER@$NODE_IP:/tmp/${NODE_NAME}_camera_related_backup_errors.txt "$NODE_NAME/" || true
```

Verify:

```bash
ls -lh nano_body_192.168.123.14/
tar -tzf nano_body_192.168.123.14/*camera_related*.tar.gz | head
cat nano_body_192.168.123.14/*camera_related_backup_errors.txt
```

Known warning:

```text
/home/unitree/UnitreecameraSDK: Cannot stat: No such file or directory
```

Laboratory status: **Validated with warning**

---

## Abdomen Nano Status

The Abdomen Nano at:

```text
192.168.123.15
```

responded to ping during laboratory testing.

However, SSH access using the available credentials did not work:

```bash
ssh unitree@192.168.123.15
```

Current status:

```text
Ping: OK
SSH: Not validated
Backup: Pending
Reason: Valid credentials were not available during laboratory testing
```

This does not invalidate the backup workflow. It only means this node could not be included in the tested scope.

---

## Archive Verification

After creating the backup archives, verify that each `.tar.gz` file is readable.

```bash
for f in $(find . -type f -name "*.tar.gz"); do
  echo "Checking $f"
  tar -tzf "$f" >/dev/null && echo "OK" || echo "FAILED"
done
```

Expected result:

```text
OK
OK
OK
```

During laboratory testing, the following validated archives passed this test:

```text
master network configuration backup
master essential home backup
head nano camera-related backup
body nano camera-related backup
```

---

## SHA256 Checksum Verification

Create checksums:

```bash
find . -type f -name "*.tar.gz" -exec shasum -a 256 {} \; > SHA256SUMS.txt
```

Verify checksums:

```bash
shasum -a 256 -c SHA256SUMS.txt
```

Expected result:

```text
OK
```

Laboratory status: **Validated**

---

## Local Restore Dry-Run on Host PC

A local restore dry-run was performed on the host PC to verify that the backup archives could be extracted.

```bash
mkdir -p restore_test

for f in $(find . -type f -name "*.tar.gz"); do
  echo "Testing extraction of $f"
  mkdir -p "restore_test/$(basename "$f" .tar.gz)"
  tar -xzf "$f" -C "restore_test/$(basename "$f" .tar.gz)" && echo "EXTRACT OK" || echo "EXTRACT FAILED"
done
```

Expected result:

```text
EXTRACT OK
EXTRACT OK
EXTRACT OK
```

Laboratory status: **Validated**

---

## Backup Manifest

Create a manifest of the backup files:

```bash
find . -maxdepth 3 -type f -exec ls -lh {} \; > BACKUP_MANIFEST.txt
```

Check the total backup size:

```bash
du -sh .
```

Laboratory result:

```text
Total backup folder size: approximately 441 MB
```

---

## Final Laboratory Validation Summary

| Component                     | Procedure                    | Status                             |
| ----------------------------- | ---------------------------- | ---------------------------------- |
| Master `192.168.12.1`         | Inventory                    | Validated                          |
| Master `192.168.12.1`         | Network configuration backup | Validated                          |
| Master `192.168.12.1`         | Full `/home/pi` backup       | Failed / Not validated             |
| Master `192.168.12.1`         | Essential `/home/pi` backup  | Validated                          |
| Head Nano `192.168.123.13`    | Inventory                    | Validated                          |
| Head Nano `192.168.123.13`    | Camera-related backup        | Validated with warning             |
| Body Nano `192.168.123.14`    | Inventory                    | Validated                          |
| Body Nano `192.168.123.14`    | Camera-related backup        | Validated with warning             |
| Abdomen Nano `192.168.123.15` | SSH access and backup        | Pending due to missing credentials |
| Local restore dry-run         | Extraction on host PC        | Validated                          |
| Full disk image               | SD card / disk clone         | Not tested                         |

---

## Backup Storage Warning

Do not upload real backup archives to the public or shared GitLab repository.

Backups may contain:

* SSH keys.
* Internal configuration.
* Network settings.
* Robot-specific files.
* Logs.
* Private development data.

Recommended storage options:

* Private encrypted drive.
* Laboratory storage server.
* Private backup folder with restricted permissions.
* External drive kept with the project hardware.

Only documentation should be committed to GitLab.

---

## Known Limitations

The following limitations affected laboratory validation:

* The robot showed unstable power behavior during later sessions.
* The robot powered off unexpectedly during some tests.
* Abdomen Nano SSH access could not be validated because valid credentials were not available.
* Online internet access was not stable enough to support update-related validation.
* Full disk image backup was not tested because it requires a separate safe imaging procedure.
* Full `/home/pi` backup was attempted but produced a truncated archive.

These limitations are documented to avoid presenting untested procedures as validated.

---

## Open Questions

The following items remain pending:

* Confirm SSH access to `192.168.123.15`.
* Validate Abdomen Nano inventory backup.
* Validate Abdomen Nano camera-related backup.
* Locate and document black box logs.
* Decide whether full disk image backups are required.
* Define a safe SD card or disk imaging procedure.
* Confirm whether a more complete `/home/pi` backup can be performed using a different method, such as `rsync`.
* Automate the validated backup process with a script.
