# Robot Architecture

This section describes the main subsystems of the Unitree Go1, including the onboard computers, motion controller, sensors, cameras, and communication interfaces.

Status: draft, based on official documentation and local technical manuals.

# Robot Architecture

## Purpose

This section describes the internal architecture of the Unitree Go1 robot.

It explains the main computing units, motion controller, sensors, cameras, network structure, and hardware interfaces used by the robot. The goal is to help new users understand which subsystem is responsible for each task before working with SDKs, ROS/ROS2, camera streams, backups, or troubleshooting.

---

## Relevant References

### Online References

* [Unitree Go1 Edu - Get Started](https://unitree-docs.readthedocs.io/en/latest/get_started/Go1_Edu.html)

  Official Unitree documentation for the Go1 Edu platform. Useful for understanding the internal IP structure and basic access to onboard computers.

* [Unitree Camera SDK](https://github.com/unitreerobotics/UnitreecameraSDK)

  Official Unitree camera SDK repository. Useful for understanding how the Go1 camera streams are accessed and processed.

* [Quadruped Go1 Documentation - Main Page](https://www.docs.quadruped.de/projects/go1/html/index.html)

  Reseller documentation with additional explanations about Go1 operation and development.

* [Trossen Robotics Go1 Getting Started](https://docs.trossenrobotics.com/unitree_go1_docs/getting_started.html)

  Beginner-friendly getting started documentation for connecting to and working with the Unitree Go1.

### Local Repository References

* [Go1 User Manual](../../../references/manuals/go1_user_manual.pdf)

  Used for the robot internal architecture diagram, startup information, safety notes, interface diagram, battery, operating modes, and maintenance information.

* [Go1 Quick Guide](../../../references/manuals/go1_quick_guide.pdf)

  Used for quick startup, battery, and basic handling references.

* [Go1 Camera Manual](../../../references/manuals/GO1CameraManual.pdf)

  Used for the camera distribution, camera IP addresses, device IDs, port IDs, and camera SDK usage.

* [Go1 UltraSound Manual](../../../references/manuals/GO1UltraSound.pdf)

  Used for the ultrasonic sensor distribution, serial interfaces, and notes about not modifying existing system configuration.

---

## High-Level Architecture Overview

The Unitree Go1 is not controlled by a single computer. It is composed of multiple interconnected subsystems.

At a high level, the architecture includes:

* A master / high-level computer.
* Multiple vision processing nodes.
* A motion control system.
* An internal Ethernet network.
* Smart battery and power management.
* Stereo fisheye cameras.
* Ultrasonic sensors.
* IMU and motor feedback.
* External interfaces for development and debugging.

The robot uses an internal network, commonly in the `192.168.123.x` range, to allow the onboard computers to communicate with each other.

---

## Main Subsystems

| Subsystem                    | Main Role                                                             | User Access                                           |
| ---------------------------- | --------------------------------------------------------------------- | ----------------------------------------------------- |
| Master / High-Level Computer | High-level control, network access, SDK/ROS entry point, coordination | Usually accessible through SSH                        |
| Vision Nodes                 | Camera acquisition and vision processing                              | Usually accessible through SSH                        |
| Motion Controller / MCU      | Real-time locomotion, balance, motor control                          | Not normally accessed directly by new users           |
| Ethernet Switch              | Connects onboard computers internally                                 | Not normally modified                                 |
| Smart Battery                | Powers the robot and provides battery status/protection               | User-accessible physically                            |
| Power Management             | Distributes power to subsystems                                       | Not normally modified                                 |
| IMU                          | Robot orientation and motion feedback                                 | Used internally by the controller                     |
| Motors                       | 12 actuated joints for locomotion                                     | Controlled through robot control system               |
| Cameras                      | Stereo fisheye vision and image streaming                             | Accessible through camera SDK                         |
| Ultrasonic Sensors           | Proximity sensing                                                     | Accessible through Unitree topics or serial-based SDK |

---

## Internal Network

The Go1 internal computers commonly use the following IP addresses.

| Device                             | Common IP Address | Main Function                                                  |
| ---------------------------------- | ----------------: | -------------------------------------------------------------- |
| Master / High-Level Computer       | `192.168.123.161` | High-level logic, SSH access, SDK/ROS development entry point  |
| Head Vision Node                   |  `192.168.123.13` | Front and chin camera processing                               |
| Body Vision Node                   |  `192.168.123.14` | Left and right side camera processing                          |
| Abdomen Vision Node                |  `192.168.123.15` | Abdomen / lower camera processing                              |
| Robot WiFi / secondary access side |    `192.168.12.1` | Common access address when connected through the robot WiFi AP |

> Note: Exact IP addresses may vary depending on robot version, firmware, and configuration. Always verify the current robot network before running scripts or sending files.

Useful verification commands:

```bash
ip a
ip route
arp -a
ping 192.168.123.161
```

---

## Computing Units

### Master / High-Level Computer

The master or high-level computer is the main access point for development work.

Common responsibilities include:

* High-level software coordination.
* Communication with the robot network.
* SSH access.
* SDK or ROS/ROS2 development entry point.
* Communication with other onboard nodes.
* Management of user-level software or development workspaces.

Common access example:

```bash
ssh unitree@192.168.123.161
```

Depending on configuration, another observed access method may be:

```bash
ssh pi@192.168.12.1
```

### Vision Nodes

The Go1 Edu platform includes multiple onboard vision processing nodes. These are commonly associated with the robot cameras.

Typical mapping:

| Vision Node                    |       IP Address | Connected Cameras            |
| ------------------------------ | ---------------: | ---------------------------- |
| Head Nano                      | `192.168.123.13` | Front camera and chin camera |
| Body Nano                      | `192.168.123.14` | Left camera and right camera |
| Abdomen / Main Body Nano or NX | `192.168.123.15` | Abdomen camera               |

These nodes are important when working with camera streams, Camera SDK examples, and vision-related processes.

Example SSH command:

```bash
ssh unitree@192.168.123.13
```

Default password observed in documentation examples:

```text
123
```

---

## Motion Controller

The motion controller is responsible for real-time locomotion and balance.

Its responsibilities include:

* Motor control.
* Balance control.
* Gait execution.
* Low-level robot motion.
* Processing control commands from higher-level software.
* Interaction with IMU and motor feedback.

New users should not modify the low-level motion controller unless they fully understand the robot control stack.

> Warning: Incorrect low-level control can make the robot unstable and may cause falls, hardware damage, or unsafe movement.

---

## Motors and Locomotion

The Go1 has 12 actuated joints, arranged as 3 motors per leg:

| Leg         | Motors |
| ----------- | ------ |
| Front Left  | 3      |
| Front Right | 3      |
| Rear Left   | 3      |
| Rear Right  | 3      |

The motion controller uses these motors to perform:

* Standing.
* Walking.
* Running.
* Turning.
* Body height adjustment.
* Attitude control.
* Recovery or protective behaviors.

For normal use, users should control the robot through the remote controller, high-level SDK, or supported middleware rather than directly commanding motors.

---

## Camera System

The Go1 Edu camera system consists of five stereo fisheye camera groups distributed across the robot.

| Camera Position           | Node                           |       IP Address |   Port |
| ------------------------- | ------------------------------ | ---------------: | -----: |
| Front camera              | Head Nano                      | `192.168.123.13` | `9201` |
| Chin / head bottom camera | Head Nano                      | `192.168.123.13` | `9202` |
| Left camera               | Body Nano                      | `192.168.123.14` | `9203` |
| Right camera              | Body Nano                      | `192.168.123.14` | `9204` |
| Abdomen camera            | Abdomen / body main Nano or NX | `192.168.123.15` | `9205` |

The Camera SDK can provide:

* Raw image frames.
* Rectified image frames.
* Depth frames.
* Point clouds.
* Calibration parameters.
* Network image transmission examples.

Important SDK repository:

```text
https://github.com/unitreerobotics/UnitreecameraSDK
```

### Important Camera Process Note

Before using the Camera SDK directly, some default camera-related processes may already be using the cameras.

Examples of processes mentioned in the camera documentation:

```bash
ps -aux | grep point_cloud_node
ps -aux | grep mqttControlNode
ps -aux | grep live_human_pose
```

The camera documentation shows that these processes may need to be stopped before running some SDK examples.

> Warning: Do not stop system processes without understanding what they do. If this is needed for testing, document the original state first and restart the robot or services afterward if required.

---

## Ultrasonic Sensors

The Go1 Edu includes ultrasonic modules used for proximity sensing.

The ultrasonic documentation describes three physical ultrasonic modules:

| Ultrasonic Sensor       | Location           | Connected Board / Interface           |
| ----------------------- | ------------------ | ------------------------------------- |
| Front ultrasonic sensor | Front face         | Head Nano, `ttyTHS1`                  |
| Left ultrasonic sensor  | Left side of body  | Raspberry Pi / master side, `ttyAMA0` |
| Right ultrasonic sensor | Right side of body | Raspberry Pi / master side, `ttyAMA0` |

The documentation also mentions that a rear ultrasonic sensor is reserved in software design but may not be installed on the actual hardware.

> Important: The ultrasonic serial interfaces are already configured on the system. Do not modify the serial port system configuration unless you know exactly what you are doing.

---

## External Interfaces

The Go1 provides several physical interfaces that can be useful for development and maintenance.

Examples include:

| Interface                        | Purpose                                                              |
| -------------------------------- | -------------------------------------------------------------------- |
| Gigabit Ethernet port            | Stable host PC connection for SSH, SDK, and development              |
| USB / Type-C interfaces          | Development or debugging access depending on subsystem               |
| HDMI interfaces                  | Display access for certain onboard boards                            |
| SIM slot                         | Network-related expansion depending on configuration                 |
| External power supply interfaces | Power supply for external devices, according to documentation limits |

The exact availability of each interface may depend on the robot version and configuration.

---

## Data and Control Flow

A simplified control flow is:

```text
Host PC
  |
  | Ethernet / WiFi / SSH
  v
Master / High-Level Computer
  |
  | Internal Ethernet Network
  v
Vision Nodes + Motion Control System
  |
  | Sensors, cameras, IMU, motor feedback
  v
Robot Locomotion and Perception
```

A simplified camera data flow is:

```text
Stereo Cameras
  |
  v
Vision Nodes
  |
  v
Camera SDK / UDP Streams / Local Processing
  |
  v
Host PC or Higher-Level Software
```

A simplified motion command flow is:

```text
Remote Controller / SDK / ROS Middleware
  |
  v
High-Level Computer
  |
  v
Motion Controller
  |
  v
Motors
```

---

## Development Implications

Understanding the architecture is important before modifying the robot.

### For SDK Development

Users usually work through:

* Master / high-level computer.
* Unitree Legged SDK.
* Host PC connected by Ethernet.
* Internal IP addresses.

### For ROS / ROS2 Development

Users need to understand:

* Which computer runs the bridge.
* Which IP addresses are reachable.
* Which network interface is active.
* Whether the robot is connected by Ethernet or WiFi.
* Whether camera data is part of the ROS2 workflow or handled separately.

### For Camera Development

Users need to understand:

* Which Nano controls each camera.
* Which port corresponds to each camera.
* Which processes already occupy camera resources.
* Whether the receiver is running on ARM64 or AMD64.

### For Backups and Maintenance

Users should identify each subsystem before backing it up:

* Master / high-level computer.
* Head vision node.
* Body vision node.
* Abdomen vision node.
* Network configuration.
* SDK folders.
* Camera configuration files.
* ROS/ROS2 workspaces.

---

## Architecture Checklist

Use this checklist before starting development work:

* [ ] The user knows the master computer IP address.
* [ ] The user knows which IP addresses belong to vision nodes.
* [ ] The host PC can reach `192.168.123.161`.
* [ ] The host PC can SSH into the required onboard computer.
* [ ] The user knows which node controls each camera.
* [ ] The user knows that the motion controller should not be modified casually.
* [ ] The user knows that camera processes may already be running.
* [ ] The user knows that ultrasonic serial configuration should not be modified without reason.
* [ ] The user knows where the Ethernet port is located.
* [ ] The user knows where the local PDF references are stored.

---

## Open Questions

The following points should be validated or improved during future laboratory sessions:

* Confirm exact hardware variant of the master computer: Raspberry Pi, NX, or other board.
* Confirm active IP addresses on the specific laboratory robot.
* Confirm SSH credentials for each onboard computer.
* Confirm which interfaces are available to users without opening the robot.
* Confirm whether all camera ports are reachable from the host PC.
* Confirm whether the abdomen camera is connected to Nano or NX in the laboratory robot.
* Add a clean architecture diagram based on the laboratory robot.
* Add photos of physical ports and board locations.
* Document differences between official documentation and the actual robot configuration.
