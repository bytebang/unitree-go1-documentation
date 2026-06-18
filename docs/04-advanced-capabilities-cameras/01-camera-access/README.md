# Camera Access

## Purpose

This section documents how camera access is expected to work on the Unitree Go1 system, based on laboratory observations and available system artifacts.

The goal is to identify possible ways to access:

* RGB camera streams
* Stereo camera streams
* Depth or point cloud outputs
* Camera-related processes running on internal nodes

This is a **non-destructive, read-only exploration phase**, since live video validation was not fully achieved due to robot instability.

---

## Validation Status

Status: **Partially validated through system inspection**

### Validated in laboratory:

* SSH access to Head Nano (`192.168.123.13`)
* SSH access to Body Nano (`192.168.123.14`)
* Network reachability of internal nodes
* Presence of camera-related processes
* Backup and restore dry-run of camera folders

### Not validated:

* Live RGB video stream
* Stereo stream access
* Depth stream access
* Direct camera SDK execution
* ROS2 camera topic publication
* Camera pipeline confirmation end-to-end

### Limitation:

```text id="cam_lim"
The robot showed unstable power behavior and powered off during later laboratory sessions, preventing full camera validation.
```

---

## Observed Camera-Related Processes

During system inspection, the following processes were found on internal Nano nodes:

```text id="cam_proc"
point_cloud_node
mqttControlNode
```

These suggest that the system is already running perception or sensor-processing pipelines.

---

## How to Inspect Camera Processes (Safe Method)

### Head Nano

```bash id="cam_head"
ssh unitree@192.168.123.13 "
ps aux | grep -E 'point_cloud_node|camera|ros|mqtt|image' | grep -v grep || true
"
```

### Body Nano

```bash id="cam_body"
ssh unitree@192.168.123.14 "
ps aux | grep -E 'point_cloud_node|camera|ros|mqtt|image' | grep -v grep || true
"
```

This is **safe** because it does not modify any system state.

---

## Camera-Related Directories (From Backups)

The following directories were identified during backup procedures:

```text id="cam_dirs"
/home/unitree/Unitree/autostart/camerarosnode
/home/unitree/Unitree/autostart/imageai
```

These indicate that camera or perception pipelines may be auto-started at boot.

### Missing or not found:

```text id="cam_missing"
/home/unitree/UnitreecameraSDK
```

This was not present on the tested nodes.

---

## Hypothesis: Camera Pipeline Architecture

Based on observed processes and folders, the likely architecture is:

```text id="cam_arch"
Camera Sensors
   ↓
Nano Node (Head / Body)
   ↓
Autostart camera / perception services
   ↓
point_cloud_node / mqttControlNode
   ↓
(optional) ROS or network stream output
```

This is a **hypothesis only**, not a confirmed architecture.

---

## Possible Access Methods (Unconfirmed)

These are potential ways camera access may work:

### 1. Direct process output

Some nodes may already publish or compute:

* Point cloud streams
* Image buffers
* AI inference outputs

---

### 2. Network streaming

Camera data may be available through:

* UDP streams
* GStreamer pipelines
* Internal ROS bridges (not confirmed)

---

### 3. SDK-based access

If Unitree camera SDK exists:

* It may expose RGB / stereo frames
* It may require native binaries on Nano nodes

---

### 4. ROS / ROS2 bridge

If integrated:

* Camera topics would appear in ROS2
* Example topics:

```text id="cam_topics"
/camera/rgb/image_raw
/camera/stereo/left
/camera/stereo/right
/camera/depth
/camera/points
```

⚠️ These topics are **not confirmed**, only expected.

---

## Safe Exploration Workflow

When in the lab, follow this order:

### Step 1: Identify running processes

```bash
ps aux | grep camera
```

### Step 2: Identify open ports (if allowed)

```bash
netstat -tulnp
```

### Step 3: Check autostart folders

```bash
ls /home/unitree/Unitree/autostart/
```

### Step 4: Inspect logs (if available)

```bash
ls /var/log/
```

---

## What NOT to Do

Do NOT:

* Stop camera processes
* Restart system services
* Modify autostart scripts
* Kill `point_cloud_node` or `mqttControlNode`
* Run unknown binaries from camera folders
* Update system packages

These can destabilize the robot (which already showed power instability).

---

## Camera Data Reality Check

At this stage:

```text id="cam_state"
We do NOT have confirmed:
- Live camera feed access
- ROS2 camera integration
- SDK camera API execution
- Stream endpoints (IP/ports)

We DO have:
- Evidence of camera-related processes
- Evidence of autostart pipelines
- Evidence of perception/point cloud generation
```

---

## Known Limitations

* Robot power instability interrupted validation
* No confirmed video stream access
* No confirmed camera SDK execution
* No confirmed ROS2 camera topics
* No confirmed stream protocols or ports
* Some system components may be vendor-locked

---

## Next Step

The next step in this module is:

```text id="cam_next"
02-ros2-camera-integration-concept/README.md
```

This will describe how camera data would be integrated into ROS2 once access is confirmed.
