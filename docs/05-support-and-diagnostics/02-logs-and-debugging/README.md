# Logs and Debugging

## Purpose

This section explains how to properly collect, store, and analyze logs from the Unitree Go1 system during development and troubleshooting.

The goal is to ensure that every test performed on the robot is **traceable, reproducible, and diagnosable**.

---

## Logging Philosophy

All debugging in this project follows three principles:

```text id="l1"
1. Observe before modifying
2. Log before fixing
3. Isolate before changing
```

Never modify system behavior without first capturing evidence.

---

## Recommended Log Directory Structure

All logs should be stored in:

```bash id="l2"
~/go1_development/logs/
```

Recommended structure:

```text id="l3"
logs/
├── basic_tests/
├── sdk/
├── ros2_bridge/
├── camera/
├── diagnostics/
```

Each folder corresponds to a system layer.

---

## Standard Logging Method

Always use `tee` to capture terminal output.

### Example:

```bash id="l4"
command | tee output.txt
```

or for full logs:

```bash id="l5"
command 2>&1 | tee full_log.txt
```

This ensures both:

* terminal visibility
* persistent file storage

---

## System Snapshot Logging

### Master Node Snapshot

```bash id="l6"
ssh pi@192.168.12.1 "
echo '===== SYSTEM SNAPSHOT ====='
date
hostname
uname -a
ip a
ip route
df -h
" | tee master_snapshot.txt
```

---

### Internal Nodes Snapshot

```bash id="l7"
ssh unitree@192.168.123.13 "hostname; date; ip a" | tee head_nano.txt
ssh unitree@192.168.123.14 "hostname; date; ip a" | tee body_nano.txt
```

---

## Process Logging

To capture running processes:

```bash id="l8"
ps aux | tee processes.txt
```

Or filtered robot processes:

```bash id="l9"
ps aux | grep -E "unitree|ros|camera|mqtt" | tee robot_processes.txt
```

---

## ROS2 Logging

### List nodes:

```bash id="l10"
ros2 node list | tee ros2_nodes.txt
```

### List topics:

```bash id="l11"
ros2 topic list | tee ros2_topics.txt
```

### Topic inspection:

```bash id="l12"
ros2 topic info /topic_name | tee topic_info.txt
```

### Live data capture:

```bash id="l13"
ros2 topic echo /topic_name | tee topic_echo.txt
```

---

## SDK Logging

### Build logs:

```bash id="l14"
cmake .. 2>&1 | tee cmake_log.txt
make -j$(nproc) 2>&1 | tee build_log.txt
```

### Execution logs:

```bash id="l15"
./example_node 2>&1 | tee runtime_log.txt
```

---

## Network Debugging Logs

### Ping test:

```bash id="l16"
ping -c 4 192.168.12.1 | tee ping_log.txt
```

### Routing table:

```bash id="l17"
ip route | tee routes.txt
```

### Interface state:

```bash id="l18"
ip a | tee interfaces.txt
```

---

## Debugging Strategy

When something fails:

### Step 1: Identify layer

```text id="l19"
Network → SSH → SDK → ROS2 → Application
```

---

### Step 2: Isolate issue

Do NOT mix layers. Example:

* If SSH fails → do NOT test ROS2
* If ping fails → do NOT test SDK

---

### Step 3: Reproduce issue

Repeat minimal command:

```bash id="l20"
run simplest possible test
```

---

### Step 4: Capture logs

Always save:

* input command
* output
* timestamp
* environment state

---

## Common Debug Patterns

### Case 1: Empty ROS2 topics

Check:

```bash id="l21"
ros2 node list
ros2 topic list
```

If empty → bridge not running.

---

### Case 2: SSH timeout

Check:

```bash id="l22"
ping 192.168.12.1
```

If ping fails → network issue, not SSH issue.

---

### Case 3: Robot instability

Capture:

```bash id="l23"
dmesg | tail
uptime
```

---

## Critical Rule

```text id="l24"
Never debug without logs.
Never assume system state.
Always verify with commands.
```

---

