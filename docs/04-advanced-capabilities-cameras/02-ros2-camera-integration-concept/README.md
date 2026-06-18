# ROS2 Camera Integration Concept

## Purpose

This section describes a **conceptual architecture** for integrating camera data from the Unitree Go1 into a ROS2 system.

It is based on:

* Observed system processes (`point_cloud_node`, `mqttControlNode`)
* Known ROS2 patterns
* Expected robotics perception pipelines
* Standard ROS2 image transport conventions

⚠️ This is **not a validated implementation**, but a proposed design ready for future deployment when camera access is fully confirmed.

---

## Validation Status

Status: **Conceptual design only (not executed on live robot)**

### What is confirmed:

* Robot has internal Nano nodes (Head / Body)
* Camera-related processes exist
* Perception pipelines are active (`point_cloud_node`)
* ROS2 environment is available on host PC
* Network communication with robot is functional

### What is NOT confirmed:

* ROS2 camera topics on the robot
* Camera stream endpoints (RGB / stereo / depth)
* Message types used by internal camera system
* Real-time camera publishing into ROS2
* RViz visualization of robot cameras

---

## High-Level Architecture

The proposed ROS2 camera pipeline is:

```text id="ros2_arch"
Unitree Go1 Camera System
        ↓
Head Nano / Body Nano
        ↓
Camera Process Layer
(point_cloud_node / image pipeline)
        ↓
Camera Bridge Node (custom or SDK-based)
        ↓
ROS2 Topics
        ↓
ROS2 Consumers (RViz, AI, logging, SLAM, etc.)
```

---

## Option 1: Direct ROS2 Bridge (Preferred)

If the robot already outputs structured data or SDK streams:

```text id="opt1"
Camera System → ROS2 Bridge Node → ROS2 Topics
```

### Bridge responsibilities:

* Capture camera frames (RGB / stereo / depth)
* Convert to ROS2 messages
* Publish into ROS2 topics
* Synchronize timestamps
* Optionally compress image streams

---

## ROS2 Topic Design (Proposed)

### RGB Camera

```text id="rgb"
/camera/rgb/image_raw
```

Type:

```text id="rgbtype"
sensor_msgs/msg/Image
```

---

### Stereo Cameras

```text id="stereo_left"
/camera/stereo/left/image_raw

/stereo_right
/camera/stereo/right/image_raw
```

---

### Depth Camera

```text id="depth"
/camera/depth/image_raw
```

Type:

```text id="depthtype"
sensor_msgs/msg/Image
```

---

### Point Cloud

```text id="pointcloud"
/camera/points
```

Type:

```text id="pcdtype"
sensor_msgs/msg/PointCloud2
```

---

## Option 2: SDK-Based Camera Node

If Unitree provides a camera SDK:

```text id="opt2"
Camera SDK → Custom C++/Python Node → ROS2 Publisher
```

### Responsibilities:

* Initialize camera SDK
* Read frames from sensor
* Convert to ROS2 format
* Publish using rclcpp / rclpy

---

## Option 3: Network Stream Capture (GStreamer / UDP)

If camera streams are exposed via network:

```text id="opt3"
GStreamer / UDP Stream → Decoder → ROS2 Node → Topics
```

Possible tools:

* GStreamer
* OpenCV
* FFmpeg

---

## ROS2 Node Structure (Recommended)

A single modular node:

```text id="node"
go1_camera_node
```

Responsibilities:

* Connect to camera source
* Decode streams
* Publish ROS2 topics
* Handle frame rate control
* Manage reconnect logic

---

## Example ROS2 Node Flow

```text id="flow"
Initialize node
   ↓
Connect to camera source
   ↓
Read frame (RGB / depth / stereo)
   ↓
Convert to ROS2 message
   ↓
Publish topic
   ↓
Loop at fixed rate (e.g. 30 FPS)
```

---

## RViz Integration Concept

Once ROS2 topics are active:

### RGB Image

* RViz → Image display
* Topic: `/camera/rgb/image_raw`

---

### Depth Image

* RViz → DepthCloud or Image
* Topic: `/camera/depth/image_raw`

---

### Point Cloud

* RViz → PointCloud2 display
* Topic: `/camera/points`

---

## Synchronization Considerations

Camera integration must consider:

* Timestamp alignment
* Frame rate consistency
* Buffer overflow handling
* Network latency
* Robot CPU load

---

## Performance Constraints (Expected)

Based on embedded system behavior:

```text id="perf"
Head Nano / Body Nano limitations:
- CPU limited
- GPU possibly reserved for perception
- Bandwidth constrained
- Real-time streaming may degrade under load
```

---

## Safety Rules

Before implementing or testing camera ROS2 integration:

* Do not stop camera-related processes (`point_cloud_node`, `mqttControlNode`)
* Do not overload Nano nodes with high FPS streams
* Do not modify autostart camera services
* Do not run motion commands during camera debugging
* Avoid full system updates during camera testing

---

## Implementation Strategy (Future Work)

When robot stability is confirmed:

### Phase 1

* Confirm camera stream source
* Identify process ownership

### Phase 2

* Extract raw frames or streams
* Validate decoding method

### Phase 3

* Build ROS2 camera publisher node
* Publish RGB stream first

### Phase 4

* Add stereo and depth

### Phase 5

* Add point cloud integration

### Phase 6

* Integrate with RViz and perception stack

---

## Known Limitations

* No confirmed camera stream endpoints
* No confirmed SDK usage on current robot
* No ROS2 camera bridge tested
* Robot instability prevented live validation
* Internal perception pipeline partially opaque (vendor-level)

---

## Final Status Summary

```text id="final"
Camera hardware: present
Camera processes: observed
Camera SDK: not confirmed
ROS2 integration: conceptual only
Live streaming: not validated
Point cloud generation: observed process only
```

---

## Open Questions

* What process actually owns camera frames?
* Is `point_cloud_node` producing ROS2-compatible data?
* Does Unitree provide a hidden camera SDK layer?
* Are streams accessible via UDP, GStreamer, or internal API?
* Can camera data be extracted without modifying robot services?
* What is the real FPS and latency of camera pipeline?
* Can ROS2 run directly on Nano nodes or only host PC?
