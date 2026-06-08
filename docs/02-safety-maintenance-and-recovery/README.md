# Safety, Maintenance and Recovery

## Purpose

This module documents the safety, backup, restore, and update procedures for the Unitree Go1.

Before modifying SDKs, ROS/ROS2 workspaces, camera software, network configuration, or system packages, users should create backups and document the current state of the robot.

The goal of this module is to provide safe, reproducible, and transparent procedures for maintaining the robot without risking loss of access, broken configurations, or unstable behavior.

---

## Sections

1. [Backups](01-backups/)
2. [Restore Procedures](02-restore/)
3. [Safe Software Updates](03-safe-updates/)

---

## Validation Status Overview

The procedures in this module combine:

* Official and reseller documentation.
* Local technical manuals.
* Laboratory testing.
* Observed limitations during real robot use.

The current validation status is:

| Section               | Status                            | Notes                                                        |
| --------------------- | --------------------------------- | ------------------------------------------------------------ |
| Backups               | Lab validated within tested scope | Validated for Master, Head Nano, and Body Nano               |
| Restore Procedures    | Lab validated as dry-run          | Validated using safe temporary folders under `/tmp`          |
| Safe Software Updates | Pre-update diagnostics validated  | Real software updates were not executed by design for safety |

---

## Backups Summary

The backup workflow was validated for:

* Master / Raspberry Pi side: `pi@192.168.12.1`
* Head Nano: `unitree@192.168.123.13`
* Body Nano: `unitree@192.168.123.14`

Validated backup procedures include:

* Master inventory backup.
* Master network configuration backup.
* Master essential `/home/pi` backup.
* Head Nano inventory backup.
* Head Nano camera-related backup.
* Body Nano inventory backup.
* Body Nano camera-related backup.
* Archive verification using `tar -tzf`.
* SHA256 checksum verification.
* Local extraction test on the host PC.

Known backup limitations:

* Abdomen Nano `192.168.123.15` responded to ping, but SSH access could not be validated because valid credentials were not available.
* A full `/home/pi` backup was attempted, but the archive produced a `tar: Truncated input file` error and is not considered valid.
* Full disk image / SD card clone backup was not tested because it requires a separate safe imaging procedure.

---

## Restore Summary

Restore procedures were validated only as **safe dry-runs**.

A restore dry-run means that backup archives are copied and extracted in temporary folders without overwriting live robot files.

Validated restore dry-runs include:

* Master network configuration backup extracted under `/tmp`.
* Master essential `/home/pi` backup extracted under `/tmp`.
* Head Nano camera-related backup extracted under `/tmp`.
* Body Nano camera-related backup extracted under `/tmp`.
* Local extraction on the host PC.

The following restore actions were intentionally not performed:

* No files were restored into the live `/etc` directory.
* No files were restored into the live `/home/pi` directory.
* No files were restored into the live `/home/unitree` directory.
* No camera folders were overwritten on the Nano nodes.
* No services were restarted, stopped, disabled, or replaced.
* No full disk image restore was performed.

This was intentional for safety. A live restore should only be performed with a clear rollback plan and after review.

---

## Safe Software Updates Summary

The safe update workflow was validated at the diagnostic level.

Validated pre-update diagnostics include:

* Master diagnostic snapshot.
* Head Nano diagnostic snapshot.
* Body Nano diagnostic snapshot.
* OS version checks.
* Kernel version checks.
* Disk usage checks.
* Network and routing checks.
* Python version checks.
* ROS/ROS2 availability checks.
* APT source inspection.
* Git repository discovery.
* Robot, camera, and AI-related process inspection.

Real software updates were **not executed**.

The following commands were intentionally not run:

```bash
sudo apt upgrade
sudo apt dist-upgrade
sudo apt full-upgrade
git pull
pip install --upgrade
sudo systemctl stop
sudo systemctl disable
sudo systemctl restart
```

Reason:

* The robot did not have stable external internet access during testing.
* The robot showed unstable power behavior during later laboratory sessions.
* Updating without stable backups, internet, and rollback planning could break robot functionality.

---

## Important Safety Rules

Before modifying the robot:

1. Create backups.
2. Verify backups with `tar -tzf`.
3. Verify checksums with SHA256.
4. Perform a restore dry-run if possible.
5. Record the current system state.
6. Modify only one component at a time.
7. Avoid system-wide updates.
8. Document all commands used.
9. Keep a rollback plan.
10. Do not overwrite live system files unless the restore/update plan has been reviewed.

---

## Known Laboratory Limitations

The following limitations affected testing:

* The robot powered off unexpectedly during later sessions.
* Stable external internet access was not validated.
* The hidden laboratory WiFi connection attempt could not be completed because the robot became unstable and powered off.
* Abdomen Nano `192.168.123.15` could not be accessed through SSH because valid credentials were not available.
* Full disk image backup and restore were not tested.
* Live overwrite restore was intentionally avoided for safety.
* Actual package/software updates were intentionally not executed.

These limitations are documented explicitly so that future users can distinguish between validated procedures, dry-run procedures, and pending work.

---

## Validation Categories Used in This Module

| Category               | Meaning                                                                                                                |
| ---------------------- | ---------------------------------------------------------------------------------------------------------------------- |
| Validated              | Tested directly in the laboratory and worked as expected                                                               |
| Validated with warning | Tested successfully, but produced non-blocking warnings                                                                |
| Dry-run validated      | Tested safely without modifying live robot files                                                                       |
| Not tested by design   | Intentionally avoided for safety reasons                                                                               |
| Pending                | Not completed because of missing access, missing credentials, unstable robot behavior, or insufficient validation time |
| Not validated          | Attempted but did not produce a reliable result                                                                        |

---

## Recommended Workflow

For maintenance work, follow this order:

1. Read the relevant section.
2. Confirm the target subsystem.
3. Create backups.
4. Verify the backup archives.
5. Run diagnostics.
6. Perform only safe dry-runs first.
7. Make changes only if necessary.
8. Document the result.
9. Keep all backup files in private storage.

---

## Storage Warning

Do not upload real backup archives to the public or shared GitLab repository.

Backups may contain:

* SSH keys.
* Internal configuration.
* Network settings.
* Robot-specific files.
* Logs.
* Private development data.

Only documentation should be committed to GitLab.

---

## Current State

Current module status:

```text
Backups: validated for Master, Head Nano, and Body Nano.
Restore: dry-run validated for Master, Head Nano, and Body Nano.
Safe Updates: pre-update diagnostics validated; real updates not executed by design for safety.
Abdomen Nano: pending due to unavailable SSH credentials.
Full disk image backup/restore: not tested.
Live overwrite restore: not tested by design for safety.
```
