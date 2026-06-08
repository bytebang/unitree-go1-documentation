# Foundations and Initial Setup

## Purpose

This module introduces the basic setup required to start working with the Unitree Go1.

It explains the initial robot operation, the main system architecture, and the communication setup between the host computer and the robot.

The goal is to help new users understand how the robot is organized before moving into backups, development, ROS/ROS2, cameras, or troubleshooting.

---

## Sections

1. [Basic Operation](01-basic-operation/)
2. [System Architecture](02-architecture/)
3. [Communication Setup](03-communication/)

---

## Module Overview

The Unitree Go1 is not a single-computer system. It includes a main access point, a master computer, internal robot networks, and onboard vision-related computers.

Before modifying or developing software on the robot, users should understand:

* How to power and handle the robot safely.
* How the robot is structured internally.
* How to connect from a host computer.
* Which IP addresses are used.
* Which internal nodes are accessible.
* Which network interfaces should not be modified.
* What limitations were observed during laboratory testing.

---

## Validation Status Overview

The procedures in this module combine information from:

* Official Unitree documentation.
* Local project documentation.
* Laboratory testing.
* Observed network behavior during real robot use.

| Section             | Status                                    | Notes                                                         |
| ------------------- | ----------------------------------------- | ------------------------------------------------------------- |
| Basic Operation     | Documentation-based with lab use          | Basic robot handling was observed during laboratory work      |
| System Architecture | Documentation-based with lab observations | Internal nodes and network structure were partially validated |
| Communication Setup | Partially lab validated                   | SSH, internal IPs, and internet limitations were tested       |

---

## Basic Operation Summary

The basic operation section should be used before connecting to or modifying the robot.

It covers:

* Safe startup.
* Safe shutdown.
* Remote controller awareness.
* Robot posture and handling.
* General safety considerations.

Important note:

```text
The robot showed unstable power behavior during later laboratory sessions and powered off unexpectedly.
```

Because of this, future users should avoid long update or network tests unless the robot power state is stable.

---

## System Architecture Summary

The Unitree Go1 includes multiple computing components.

The following structure was observed or documented during the project:

| Component                       | Address / Role    | Status                   |
| ------------------------------- | ----------------- | ------------------------ |
| Robot WiFi Access Point         | `192.168.12.1`    | Validated                |
| Master / Raspberry Pi side      | `pi@192.168.12.1` | Validated                |
| Master internal network address | `192.168.123.161` | Observed                 |
| Head Nano                       | `192.168.123.13`  | Validated                |
| Body Nano                       | `192.168.123.14`  | Validated                |
| Abdomen Nano                    | `192.168.123.15`  | Ping worked, SSH pending |

The architecture section should help users understand that different tasks may involve different internal computers.

For example:

* General SSH access starts through the Master node.
* Camera-related processes were observed on Nano nodes.
* Internal communication uses the `192.168.123.x` network.
* User access from the host computer uses the `192.168.12.x` network.

---

## Communication Setup Summary

The communication setup was partially validated in the laboratory.

Validated items include:

* Host computer connection to the robot WiFi access point.
* Ping to `192.168.12.1`.
* SSH access to the Master node using:

```bash
ssh pi@192.168.12.1
```

* SSH access to the Head Nano:

```bash
ssh unitree@192.168.123.13
```

* SSH access to the Body Nano:

```bash
ssh unitree@192.168.123.14
```

* Ping response from the Abdomen Nano:

```bash
ping -c 4 192.168.123.15
```

Pending item:

```text
SSH access to the Abdomen Nano was not validated because valid credentials were not available.
```

---

## Network Interface Summary

The following network interfaces were observed on the Master node:

```text
wlan1  192.168.12.1
eth0   192.168.123.161
wlan0  external WiFi candidate interface
```

### `wlan1`

`wlan1` is the robot WiFi access point interface.

It should not be modified during normal remote access.

### `eth0`

`eth0` is used for the internal robot network.

It connects the Master node to internal computers such as the Nano nodes.

### `wlan0`

`wlan0` was identified as the candidate interface for external WiFi access.

A hidden laboratory WiFi connection was attempted using `wlan0`, `wpa_supplicant`, `dhclient`, and `scan_ssid=1`, but the test could not be completed because the robot became unstable and powered off.

---

## Internet Access Status

External internet access was **not validated** during laboratory testing.

The Master node could communicate inside the robot network, but public internet access failed.

Observed result:

```text
ping 8.8.8.8 failed with Destination Host Unreachable.
```

Current status:

```text
Internal robot communication: available
External internet access: not validated
Online updates: not recommended from current network state
```

This limitation is important for the Safe Software Updates section.

---

## Relationship With Other Modules

This module should be read before:

```text
docs/02-safety-maintenance-and-recovery/
docs/03-development-environment-and-programming/
docs/04-advanced-capabilities-cameras/
docs/05-support-and-diagnostics/
```

Reason:

* Backups require SSH access and knowledge of internal nodes.
* Restore procedures depend on knowing which node owns each backup.
* Safe updates require confirmed network and internet access.
* Development setup depends on the SDK, ROS/ROS2, and communication path.
* Camera work depends on the Nano nodes.
* Troubleshooting depends on understanding the network layout.

---

## Important Safety Notes

Do not modify network interfaces blindly.

Avoid commands that may disconnect the robot WiFi access point, such as:

```bash
sudo ip addr flush dev wlan1
sudo ifconfig wlan1 down
sudo systemctl stop hostapd
sudo systemctl disable hostapd
sudo systemctl restart networking
```

Changing `wlan1` incorrectly may cause the host computer to lose remote access to the robot.

---

## Known Laboratory Limitations

The following limitations were observed:

* The robot powered off unexpectedly during later sessions.
* Stable external internet access was not validated.
* The hidden laboratory WiFi test could not be completed.
* SSH access to Abdomen Nano `192.168.123.15` was not validated.
* Online updates should not be performed until stable internet access is confirmed.
* Some remaining development, ROS2, and camera procedures are documentation-based because the robot could not be fully tested.

---

## Current Module Status

```text
Basic Operation: documented, based on available manuals and lab use.
System Architecture: documented, partially validated through observed IPs and nodes.
Communication Setup: partially lab validated.
External Internet: not validated.
Abdomen Nano SSH: pending credentials.
Robot Stability: unstable during later sessions.
```

---

## Recommended Next Step

After completing this module, users should continue with:

```text
docs/02-safety-maintenance-and-recovery/
```

Before performing development, updates, ROS/ROS2 tests, or camera experiments, users should create and verify backups first.
