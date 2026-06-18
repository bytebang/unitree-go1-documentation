# Advanced Capabilities: Cameras

## Purpose

This module documents the camera-related capabilities of the Unitree Go1 and how they can be used or integrated into future development workflows.

The goal is to explain what is known about the Go1 camera system, how camera-related nodes are organized, how video or perception streams may be accessed, and how these data streams could be integrated into a ROS2 workflow.

This module covers:

1. Camera access.
2. Camera-related internal nodes.
3. Camera processes observed during laboratory testing.
4. Known camera folders and backup results.
5. Limitations of the current validation.
6. Conceptual ROS2 integration for image, depth, stereo, or point cloud data.

---

## Sections

1. [Camera Access](01-camera-access/)
2. [ROS2 Camera Integration Concept](02-ros2-camera-integration-concept/)

---

## Validation Status

Status: **Documentation-based with partial laboratory observations**

The camera system was not fully validated with live video streams during laboratory testing because the robot showed unstable power behavior and powered off unexpectedly during later sessions.

The following items were observed or validated:

* SSH access to the Head Nano was validated through `unitree@192.168.123.13`.
* SSH access to the Body Nano was validated through `unitree@192.168.123.14`.
* Camera-related processes were observed on Nano nodes.
* Camera-related backup archives were created and validated for the Head Nano and Body Nano.
* Camera-related archives were successfully extracted during restore dry-runs under `/tmp`.

The following items remain pending:

* Live video stream access.
* RGB camera stream validation.
* Stereo stream validation.
* Depth stream validation.
* Point cloud stream validation.
* Camera SDK execution against the live robot.
* Camera integration with ROS2.
* ROS2 topic publication for camera data.

---

## Known Camera-Related Nodes

The Go1 includes internal Nano nodes that are related to vision, camera, AI, or perception tasks.

During laboratory testing, the following internal nodes were used:

| Node         |       IP Address | Access Status            | Notes                                |
| ------------ | ---------------: | ------------------------ | ------------------------------------ |
| Head Nano    | `192.168.123.13` | SSH validated            | Camera-related processes observed    |
| Body Nano    | `192.168.123.14` | SSH validated            | Camera-related backup validated      |
| Abdomen Nano | `192.168.123.15` | Ping worked, SSH pending | Valid credentials were not available |

The Abdomen Nano was reachable by ping, but SSH access could not be validated because the tested credentials were not accepted.

---

## Camera-Related Processes Observed

During laboratory diagnostics, the following camera or perception-related processes were observed:

```text
point_cloud_node
mqttControlNode
```

These processes suggest that camera, point cloud, or perception-related software may already be running on the internal Nano nodes.

Process checks can be performed with:

```bash
ps aux | grep -E 'point_cloud_node|mqttControlNode|live_human_pose|camera|ros' | grep -v grep
```

Example for the Head Nano:

```bash
ssh unitree@192.168.123.13 "
ps aux | grep -E 'point_cloud_node|mqttControlNode|live_human_pose|camera|ros' | grep -v grep || true
"
```

Example for the Body Nano:

```bash
ssh unitree@192.168.123.14 "
ps aux | grep -E 'point_cloud_node|mqttControlNode|live_human_pose|camera|ros' | grep -v grep || true
"
```

---

## Camera-Related Folders

The following folders were included in the camera-related backup workflow:

```text
/home/unitree/Unitree/autostart/camerarosnode
/home/unitree/Unitree/autostart/imageai
/home/unitree/UnitreecameraSDK
```

During testing, the following warning appeared:

```text
/home/unitree/UnitreecameraSDK: Cannot stat: No such file or directory
```

This warning means that `/home/unitree/UnitreecameraSDK` was not present on the tested Nano nodes.

However, the following folders were backed up successfully:

```text
/home/unitree/Unitree/autostart/camerarosnode
/home/unitree/Unitree/autostart/imageai
```

Because of this, the camera-related backup was considered valid with warning.

---

## Relationship With Backup and Restore Documentation

Camera-related folders were included in the backup and restore workflow.

Relevant sections:

```text
docs/02-safety-maintenance-and-recovery/01-backups/
docs/02-safety-maintenance-and-recovery/02-restore/
```

Validated backup items:

* Head Nano camera-related backup.
* Body Nano camera-related backup.

Validated restore dry-run items:

* Head Nano camera-related archive extracted under `/tmp`.
* Body Nano camera-related archive extracted under `/tmp`.

Important:

```text
No camera files were restored over live folders.
No camera services were restarted.
No camera software was modified.
```

---

## Camera Access Overview

Camera access may involve one or more of the following data types:

* RGB image streams.
* Stereo image streams.
* Depth data.
* Point cloud data.
* Camera status.
* AI or perception output.

Possible access methods include:

* Existing camera processes on the Nano nodes.
* Unitree camera-related SDK or tools.
* Direct network stream access.
* ROS or ROS2 wrapper nodes.
* Custom bridge node that publishes camera data into ROS2.

The exact stream URLs, ports, message types, or launch commands still need to be confirmed with a stable robot.

---

## ROS2 Integration Concept

A future ROS2 camera workflow could follow this structure:

```text
Go1 Camera / Nano Node
  |
  | Camera SDK, stream, or existing perception process
  |
Camera access script or bridge node
  |
  | ROS2 publishers
  |
ROS2 topics:
  - /camera/rgb/image_raw
  - /camera/depth/image_raw
  - /camera/stereo/left/image_raw
  - /camera/stereo/right/image_raw
  - /camera/points
  - /camera/info
```

This is a proposed architecture only.

The exact topic names and message types must be validated once camera streams can be accessed reliably.

---

## Recommended Safety Rules

Before modifying or testing camera software:

1. Confirm SSH access to the target Nano node.
2. Record running camera-related processes.
3. Backup camera-related folders.
4. Do not stop camera processes unless necessary.
5. Do not overwrite camera folders without a rollback plan.
6. Do not update camera SDKs directly on the robot without validation.
7. Test read-only access first.
8. Document all commands and results.

Avoid running:

```bash
sudo apt upgrade
git pull
pip install --upgrade
sudo systemctl restart
sudo systemctl stop
sudo systemctl disable
```

unless there is a clear and reviewed update plan.

---

## Current Camera Module Status

```text
Camera nodes: partially identified.
Camera-related processes: observed.
Camera-related backups: validated for Head Nano and Body Nano.
Camera restore dry-runs: validated under /tmp.
Live video streams: not validated.
Camera SDK execution: not validated.
ROS2 camera integration: conceptual, pending validation.
```

---

## Known Limitations

The following limitations affected camera validation:

* The robot showed unstable power behavior and powered off unexpectedly.
* Live camera streams were not validated.
* The exact camera stream ports or URLs were not confirmed.
* The `/home/unitree/UnitreecameraSDK` folder was not present on the tested Nano nodes.
* Abdomen Nano SSH access remained pending due to unavailable credentials.
* ROS2 camera publication was not tested.
* Camera-related software was not modified or restarted for safety.

---

## Recommended Future Validation Plan

When the robot is stable, validate camera capabilities in this order:

1. Connect the host PC to the robot WiFi.
2. Confirm SSH access to the Master node.
3. Confirm SSH access to the Head Nano.
4. Confirm SSH access to the Body Nano.
5. Record running camera-related processes.
6. Locate camera-related scripts or launch files.
7. Identify available camera streams, ports, or SDK commands.
8. Test read-only video access first.
9. Document the exact command or URL used.
10. Only after that, design a ROS2 publisher or bridge.
11. Confirm ROS2 topics with `ros2 topic list`.
12. Echo or view camera topics safely.
13. Avoid changing autostart processes until a rollback plan exists.

---

## Open Questions

The following items remain pending:

* Which Nano node provides each camera stream?
* What are the exact RGB, stereo, depth, or point cloud stream endpoints?
* Is the active camera pipeline based on Unitree SDK, ROS, custom scripts, or another service?
* Which process owns the point cloud output?
* Does the camera system already publish ROS topics internally?
* Can camera data be accessed from the host PC without modifying the robot?
* What is the safest way to publish camera data into ROS2?
* Should camera ROS2 integration run on the host PC or on a robot node?
* What message types should be used for image, depth, stereo, and point cloud data?
