# Restore Procedures

## Purpose

This section documents how to verify and restore backup archives created for the Unitree Go1.

The goal is to provide a safe recovery workflow that allows users to inspect, extract, and validate backups before restoring anything to the live robot system.

This section is based on the backup procedures documented in:

```text
docs/02-safety-maintenance-and-recovery/01-backups/
```

The procedures in this section focus on **safe restore dry-runs**. A restore dry-run means that backup archives are copied and extracted in temporary folders without overwriting live robot files.

---

## Validation Status

Status: **Lab validated as restore dry-run within tested scope**

The following restore-related procedures were validated in the laboratory:

* Archive readability check using `tar -tzf`.
* SHA256 checksum verification.
* Local extraction dry-run on the host PC.
* Master network configuration backup extraction under `/tmp`.
* Master essential `/home/pi` backup extraction under `/tmp`.
* Head Nano camera-related backup extraction under `/tmp`.
* Body Nano camera-related backup extraction under `/tmp`.

The following procedures were **not** performed by design for safety:

* Restoring files directly into the live `/etc` directory.
* Restoring files directly into the live `/home/pi` directory.
* Restoring files directly into the live `/home/unitree` directory.
* Restarting or disabling robot services.
* Restoring camera-related files over live Nano folders.
* Full disk or SD card image restore.

The Abdomen Nano at `192.168.123.15` remains pending because valid SSH credentials were not available during laboratory testing.

During later laboratory sessions, the robot also showed unstable power behavior and unexpected shutdowns. Because of this, additional validation was limited and all untested procedures are explicitly marked as pending or not tested.

---

## Important Safety Warning

Do not restore files directly over the live robot system unless the procedure has been reviewed, validated, and approved.

Avoid restoring directly into:

```text
/etc
/home/pi
/home/unitree
/lib/systemd
/etc/systemd
```

unless there is a clear rollback plan.

Do not run destructive commands such as:

```bash
rm -rf /
dd
mkfs
fdisk
parted
sudo apt upgrade
sudo systemctl disable
```

This document focuses on **safe restore dry-runs**, not destructive recovery.

---

## Restore Strategy

Use a staged restore strategy.

| Stage   | Description                              | Status               |
| ------- | ---------------------------------------- | -------------------- |
| Stage 1 | Verify archive integrity with `tar -tzf` | Validated            |
| Stage 2 | Verify checksum with `shasum -a 256`     | Validated            |
| Stage 3 | Extract backup locally on the host PC    | Validated            |
| Stage 4 | Copy archive back to robot under `/tmp`  | Validated            |
| Stage 5 | Extract archive on robot under `/tmp`    | Validated            |
| Stage 6 | Restore selected files to live system    | Not tested by design |
| Stage 7 | Full disk or SD card restore             | Not tested           |

---

## Required Backup Files

Before attempting any restore, make sure the backup folder contains files similar to these:

```text
backup_notes.md
BACKUP_MANIFEST.txt
SHA256SUMS.txt
master_pi_192.168.12.1/
nano_head_192.168.123.13/
nano_body_192.168.123.14/
restore_test/
```

Important validated archives from the laboratory session included:

```text
master_pi_192.168.12.1_network_config_YYYY-MM-DD_HH-MM-SS.tar.gz
master_pi_192.168.12.1_home_pi_essential_YYYY-MM-DD_HH-MM-SS.tar.gz
nano_head_192.168.123.13_camera_related_YYYY-MM-DD_HH-MM-SS.tar.gz
nano_body_192.168.123.14_camera_related_YYYY-MM-DD_HH-MM-SS.tar.gz
```

Do not use backup archives that failed verification or produced errors such as:

```text
tar: Truncated input file
```

---

## Before Restoring

Before restoring anything, confirm:

* [ ] The correct backup folder is selected.
* [ ] The backup archive passed `tar -tzf`.
* [ ] The backup archive passed SHA256 verification.
* [ ] The target robot node is reachable.
* [ ] SSH access works.
* [ ] The robot is not walking or running experiments.
* [ ] The robot battery is sufficiently charged.
* [ ] The user understands whether the restore is a dry-run or a real restore.
* [ ] No files will be copied into live system paths unless intentionally planned.

---

## Enter the Backup Folder

On the host PC, enter the backup folder:

```bash
cd ~/go1_backups/go1_backup_2026-06-03_14-33-01
pwd
```

Expected path:

```text
/Users/joel/go1_backups/go1_backup_2026-06-03_14-33-01
```

List the contents:

```bash
ls -lh
```

Expected folders:

```text
master_pi_192.168.12.1
nano_head_192.168.123.13
nano_body_192.168.123.14
backup_notes.md
SHA256SUMS.txt
BACKUP_MANIFEST.txt
```

---

## Step 1: Verify Archive Readability

Before extracting an archive, verify that `tar` can read it.

```bash
for f in $(find . -type f -name "*.tar.gz"); do
  echo "Checking $f"
  tar -tzf "$f" >/dev/null && echo "OK" || echo "FAILED"
done
```

Expected result:

```text
Checking ./master_pi_192.168.12.1/master_pi_192.168.12.1_network_config_YYYY-MM-DD_HH-MM-SS.tar.gz
OK
Checking ./master_pi_192.168.12.1/master_pi_192.168.12.1_home_pi_essential_YYYY-MM-DD_HH-MM-SS.tar.gz
OK
Checking ./nano_head_192.168.123.13/nano_head_192.168.123.13_camera_related_YYYY-MM-DD_HH-MM-SS.tar.gz
OK
Checking ./nano_body_192.168.123.14/nano_body_192.168.123.14_camera_related_YYYY-MM-DD_HH-MM-SS.tar.gz
OK
```

If any archive reports:

```text
FAILED
```

do not use that archive for restore.

Laboratory status: **Validated**

---

## Step 2: Verify SHA256 Checksums

If `SHA256SUMS.txt` exists, verify the archives:

```bash
shasum -a 256 -c SHA256SUMS.txt
```

Expected result:

```text
./master_pi_192.168.12.1/master_pi_192.168.12.1_network_config_YYYY-MM-DD_HH-MM-SS.tar.gz: OK
./master_pi_192.168.12.1/master_pi_192.168.12.1_home_pi_essential_YYYY-MM-DD_HH-MM-SS.tar.gz: OK
./nano_head_192.168.123.13/nano_head_192.168.123.13_camera_related_YYYY-MM-DD_HH-MM-SS.tar.gz: OK
./nano_body_192.168.123.14/nano_body_192.168.123.14_camera_related_YYYY-MM-DD_HH-MM-SS.tar.gz: OK
```

If checksums fail, do not restore from that archive.

Laboratory status: **Validated**

---

## Step 3: Local Restore Dry-Run on Host PC

This test extracts the backup archives into a local folder on the host PC.

It does not touch the robot.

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
EXTRACT OK
```

Inspect extracted folders:

```bash
find restore_test -maxdepth 3 -type d | head -30
```

Example expected output:

```text
restore_test
restore_test/master_pi_192.168.12.1_network_config_YYYY-MM-DD_HH-MM-SS
restore_test/master_pi_192.168.12.1_network_config_YYYY-MM-DD_HH-MM-SS/etc
restore_test/master_pi_192.168.12.1_home_pi_essential_YYYY-MM-DD_HH-MM-SS
restore_test/master_pi_192.168.12.1_home_pi_essential_YYYY-MM-DD_HH-MM-SS/home
restore_test/master_pi_192.168.12.1_home_pi_essential_YYYY-MM-DD_HH-MM-SS/home/pi
```

Laboratory status: **Validated**

---

## Step 4: Confirm Robot Connection

Before testing restore on the robot, confirm the master node is reachable.

```bash
ping -c 4 192.168.12.1
```

Then test SSH:

```bash
ssh -o ConnectTimeout=10 pi@192.168.12.1 "hostname; date; df -h /tmp"
```

Expected result:

```text
raspberrypi
<date>
Filesystem      Size  Used Avail Use% Mounted on
...
```

Laboratory status: **Validated**

---

## Step 5: Robot Restore Dry-Run for Network Configuration

This test copies the network configuration backup back to the robot and extracts it under `/tmp`.

It does **not** overwrite the live `/etc` folder.

Create a temporary restore folder on the robot:

```bash
ssh pi@192.168.12.1 "rm -rf /tmp/go1_restore_test_network && mkdir -p /tmp/go1_restore_test_network"
```

Copy the network configuration archive to the robot:

```bash
scp master_pi_192.168.12.1/*network_config*.tar.gz pi@192.168.12.1:/tmp/go1_restore_test_network/
```

Extract it inside the temporary folder:

```bash
ssh pi@192.168.12.1 "
cd /tmp/go1_restore_test_network
tar -xzf *network_config*.tar.gz
find . -maxdepth 4 -type f | head -30
"
```

Expected output may include:

```text
./etc/hostname
./etc/hosts
./etc/network/interfaces
```

Laboratory status: **Validated**

Important note:

This test only confirmed that the archive can be extracted on the robot. It did not restore files into the live system.

---

## Step 6: Robot Restore Dry-Run for Essential Home Backup

This test copies the essential `/home/pi` backup back to the robot and extracts it under `/tmp`.

It does **not** overwrite the live `/home/pi`.

Create a temporary restore folder:

```bash
ssh pi@192.168.12.1 "rm -rf /tmp/go1_restore_test_home && mkdir -p /tmp/go1_restore_test_home"
```

Copy the essential home backup to the robot:

```bash
scp master_pi_192.168.12.1/*home_pi_essential*.tar.gz pi@192.168.12.1:/tmp/go1_restore_test_home/
```

Extract it inside the temporary folder:

```bash
ssh pi@192.168.12.1 "
cd /tmp/go1_restore_test_home
tar -xzf *home_pi_essential*.tar.gz
find . -maxdepth 5 -type d | head -30
"
```

Expected output may include:

```text
./home
./home/pi
./home/pi/Unitree
./home/pi/Unitree/sdk
```

Laboratory status: **Validated**

Important note:

This test only confirmed that the backup can be extracted safely on the robot under `/tmp`.

---

## Step 7: Robot Restore Dry-Run for Head Nano Camera Backup

This test copies the Head Nano camera-related backup back to the Head Nano and extracts it under `/tmp`.

It does **not** overwrite the live `/home/unitree` folder.

Create a temporary restore folder on the Head Nano:

```bash
ssh unitree@192.168.123.13 "rm -rf /tmp/go1_restore_test_camera && mkdir -p /tmp/go1_restore_test_camera"
```

Copy the Head Nano camera-related backup:

```bash
scp nano_head_192.168.123.13/*camera_related*.tar.gz unitree@192.168.123.13:/tmp/go1_restore_test_camera/
```

Extract it inside the temporary folder:

```bash
ssh unitree@192.168.123.13 "
cd /tmp/go1_restore_test_camera
tar -xzf *camera_related*.tar.gz
find . -maxdepth 5 -type d | head -30
"
```

Expected output may include:

```text
./home
./home/unitree
./home/unitree/Unitree
./home/unitree/Unitree/autostart
./home/unitree/Unitree/autostart/imageai
./home/unitree/Unitree/autostart/camerarosnode
```

Clean the temporary folder:

```bash
ssh unitree@192.168.123.13 "rm -rf /tmp/go1_restore_test_camera"
```

Laboratory status: **Validated**

---

## Step 8: Robot Restore Dry-Run for Body Nano Camera Backup

This test copies the Body Nano camera-related backup back to the Body Nano and extracts it under `/tmp`.

It does **not** overwrite the live `/home/unitree` folder.

Create a temporary restore folder on the Body Nano:

```bash
ssh unitree@192.168.123.14 "rm -rf /tmp/go1_restore_test_camera && mkdir -p /tmp/go1_restore_test_camera"
```

Copy the Body Nano camera-related backup:

```bash
scp nano_body_192.168.123.14/*camera_related*.tar.gz unitree@192.168.123.14:/tmp/go1_restore_test_camera/
```

Extract it inside the temporary folder:

```bash
ssh unitree@192.168.123.14 "
cd /tmp/go1_restore_test_camera
tar -xzf *camera_related*.tar.gz
find . -maxdepth 5 -type d | head -30
"
```

Expected output may include:

```text
./home
./home/unitree
./home/unitree/Unitree
./home/unitree/Unitree/autostart
./home/unitree/Unitree/autostart/imageai
./home/unitree/Unitree/autostart/camerarosnode
```

Clean the temporary folder:

```bash
ssh unitree@192.168.123.14 "rm -rf /tmp/go1_restore_test_camera"
```

Laboratory status: **Validated**

---

## Timestamp Warning on Nano Restore Dry-Runs

During the Nano restore dry-runs, some extracted files showed warnings similar to:

```text
time stamp ... is in the future
```

This warning was likely caused by a clock or time mismatch on the Nano nodes.

The warning did not prevent extraction and did not invalidate the restore dry-run.

---

## Step 9: Clean Temporary Restore Test Folders

After verification, remove only the temporary test folders used for restore dry-runs.

For the master node:

```bash
ssh pi@192.168.12.1 "rm -rf /tmp/go1_restore_test_network /tmp/go1_restore_test_home"
```

For the Head Nano:

```bash
ssh unitree@192.168.123.13 "rm -rf /tmp/go1_restore_test_camera"
```

For the Body Nano:

```bash
ssh unitree@192.168.123.14 "rm -rf /tmp/go1_restore_test_camera"
```

Do not remove any other folders.

---

## Step 10: Document Restore Test Results

Append the restore result to `backup_notes.md`:

```bash
cat >> backup_notes.md << 'EOF'

## Robot Restore Dry-Run - YYYY-MM-DD

A restore dry-run was performed using temporary folders under `/tmp`.

Validated results:

- Master network configuration backup was copied back to the robot under `/tmp/go1_restore_test_network`.
- The network configuration archive was extracted successfully in the temporary folder.
- Extracted files included paths such as `etc/hostname`, `etc/hosts`, and `etc/network/interfaces`.
- Master essential `/home/pi` backup was copied back to the robot under `/tmp/go1_restore_test_home`.
- The essential home archive was extracted successfully in the temporary folder.
- Extracted files included paths such as `home/pi/Unitree`.
- Head Nano camera-related backup was copied back to the Head Nano under `/tmp/go1_restore_test_camera`.
- Head Nano camera-related backup was extracted successfully.
- Body Nano camera-related backup was copied back to the Body Nano under `/tmp/go1_restore_test_camera`.
- Body Nano camera-related backup was extracted successfully.

Important note:

No files were restored over the live system.
No files were copied into `/etc`.
No files were copied into the real `/home/pi`.
No files were copied into the real `/home/unitree`.
This was only a safe restore dry-run using `/tmp`.

Status:

- Robot restore dry-run for network configuration backup: VALIDATED
- Robot restore dry-run for essential home backup: VALIDATED
- Head Nano camera-related restore dry-run: VALIDATED
- Body Nano camera-related restore dry-run: VALIDATED

EOF
```

---

## What Was Validated in the Laboratory

The following restore workflow was validated:

| Restore Test                       | Target           | Result    |
| ---------------------------------- | ---------------- | --------- |
| Archive readability check          | Host PC          | Validated |
| SHA256 verification                | Host PC          | Validated |
| Local extraction dry-run           | Host PC          | Validated |
| Network config extraction          | Master `/tmp`    | Validated |
| Essential `/home/pi` extraction    | Master `/tmp`    | Validated |
| Head Nano camera backup extraction | Head Nano `/tmp` | Validated |
| Body Nano camera backup extraction | Body Nano `/tmp` | Validated |

---

## What Was Not Restored

The following actions were **not** performed:

* No files were copied into the live `/etc` directory.
* No files were copied into the live `/home/pi` directory.
* No files were copied into the live `/home/unitree` directory.
* No services were restarted.
* No network configuration was overwritten.
* No camera files were restored over live Nano folders.
* No SD card or disk image restore was performed.

---

## Real Restore Policy

A real restore should only be performed if:

* The backup archive passed `tar -tzf`.
* The backup archive passed SHA256 verification.
* The user knows exactly which file needs to be restored.
* The target file has been backed up before replacement.
* The robot is in a safe state.
* The restore is done file-by-file, not blindly over entire system folders.
* Another lab member or instructor has reviewed the restore plan if the file is system-critical.

Recommended approach:

1. Identify the exact file to restore.
2. Extract the archive into a temporary folder.
3. Compare the backup file with the live file.
4. Backup the current live file.
5. Copy only the required file.
6. Reboot or restart services only if required.
7. Verify behavior after restore.

---

## Example: Inspect a File Before Real Restore

Extract an archive locally:

```bash
mkdir -p restore_inspection
tar -xzf master_pi_192.168.12.1/*network_config*.tar.gz -C restore_inspection
```

Inspect a backup file:

```bash
cat restore_inspection/etc/hosts
```

Compare with live robot file without modifying it:

```bash
ssh pi@192.168.12.1 "cat /etc/hosts"
```

If needed, compare using `diff` after copying the live file to the host PC:

```bash
scp pi@192.168.12.1:/etc/hosts current_hosts_from_robot
diff restore_inspection/etc/hosts current_hosts_from_robot
```

This is safe because it only reads files.

---

## Example: Safe File-Level Restore Workflow

The following is a template only. Do not run it unless the file has been reviewed.

Example target:

```text
/etc/hosts
```

Create a safety backup of the current live file:

```bash
ssh pi@192.168.12.1 "cp /etc/hosts /tmp/hosts.before_restore"
scp pi@192.168.12.1:/tmp/hosts.before_restore .
```

Copy the restored candidate to `/tmp` first:

```bash
scp restore_inspection/etc/hosts pi@192.168.12.1:/tmp/hosts.restore_candidate
```

Inspect both files on the robot:

```bash
ssh pi@192.168.12.1 "
echo '--- Current file ---'
cat /etc/hosts
echo '--- Restore candidate ---'
cat /tmp/hosts.restore_candidate
"
```

Only after manual review should a real overwrite be considered.

Status: **Template only - not tested as a live restore**

---

## Troubleshooting

| Problem                              | Possible Cause                              | Suggested Action                                                         |
| ------------------------------------ | ------------------------------------------- | ------------------------------------------------------------------------ |
| `tar -tzf` fails                     | Archive is corrupt or incomplete            | Do not use the archive                                                   |
| SHA256 check fails                   | File changed or copied incorrectly          | Re-copy backup from original source                                      |
| `scp` fails                          | Network disconnected or robot changed IP    | Reconnect to robot WiFi and test ping                                    |
| SSH fails                            | Wrong username, password, or IP             | Verify access with `ssh pi@192.168.12.1` or the correct Nano credentials |
| Extraction fails in `/tmp`           | Not enough space                            | Check `df -h /tmp`                                                       |
| File paths look wrong                | Archive extracted differently than expected | Inspect with `tar -tzf` before restoring                                 |
| Permission denied                    | User lacks permission                       | Do not force changes; document the issue                                 |
| `time stamp is in the future`        | Clock mismatch on Nano nodes                | Usually safe if extraction completes                                     |
| Robot behavior changes after restore | Wrong file restored                         | Revert using the safety copy                                             |

---

## Restore Validation Checklist

A restore dry-run is considered successful when:

* [ ] Backup archive exists.
* [ ] `tar -tzf` returns `OK`.
* [ ] SHA256 verification returns `OK`.
* [ ] Archive extracts successfully on the host PC.
* [ ] Robot or target Nano is reachable through SSH.
* [ ] Archive copies to `/tmp` on the target system.
* [ ] Archive extracts under `/tmp`.
* [ ] Extracted files are visible with `find`.
* [ ] No live system files were overwritten.
* [ ] Temporary test folders were cleaned afterward.
* [ ] Results were recorded in `backup_notes.md`.

---

## Final Laboratory Validation Summary

| Component                           | Restore Procedure                 | Status               |
| ----------------------------------- | --------------------------------- | -------------------- |
| Master network configuration backup | Extract locally on host PC        | Validated            |
| Master essential home backup        | Extract locally on host PC        | Validated            |
| Head Nano camera-related backup     | Extract locally on host PC        | Validated            |
| Body Nano camera-related backup     | Extract locally on host PC        | Validated            |
| Master network configuration backup | Extract on robot under `/tmp`     | Validated            |
| Master essential home backup        | Extract on robot under `/tmp`     | Validated            |
| Head Nano camera-related backup     | Extract on Head Nano under `/tmp` | Validated            |
| Body Nano camera-related backup     | Extract on Body Nano under `/tmp` | Validated            |
| Abdomen Nano restore dry-run        | SSH credentials unavailable       | Pending              |
| Live `/etc` restore                 | Real overwrite                    | Not tested by design |
| Live `/home/pi` restore             | Real overwrite                    | Not tested by design |
| Live `/home/unitree` restore        | Real overwrite                    | Not tested by design |
| Full disk image restore             | SD card / disk clone              | Not tested           |

---

## Known Limitations

The following limitations affected restore validation:

* Abdomen Nano `192.168.123.15` could not be tested because valid SSH credentials were not available.
* The robot showed unstable power behavior during later laboratory sessions.
* Live restore was intentionally avoided to prevent accidental damage or configuration loss.
* Full disk image restore was not tested because it requires a separate validated imaging and recovery procedure.
* Some Nano files produced timestamp warnings during extraction, likely due to clock mismatch.

These limitations are documented to avoid presenting untested procedures as validated.

---

## Open Questions

The following items remain pending:

* Define a validated real file-level restore procedure.
* Define when it is safe to restore files into `/etc`.
* Define when it is safe to restore files into `/home/pi`.
* Define when it is safe to restore files into `/home/unitree`.
* Validate SSH access and backup/restore workflow for Abdomen Nano `192.168.123.15`.
* Define a safe full disk image restore procedure.
* Decide whether restore operations should require a second reviewer in the laboratory.
