# Troubleshooting

## Purpose

This section documents the most common issues encountered during interaction with the Unitree Go1 system in a laboratory environment.

The goal is to provide quick diagnosis and safe resolution steps without modifying the robot unnecessarily.

All solutions prioritize **non-destructive debugging** and **read-only verification first**.

---

## 1. Cannot reach robot (ping fails)

### Symptom

```text id="t1"
ping 192.168.12.1 → timeout
```

### Possible causes

* Not connected to robot WiFi
* Robot access point not started yet
* Robot is powered off or rebooting
* Host PC received wrong IP

### Diagnosis

```bash id="t2"
ip a
```

Check if host has:

```text id="t3"
192.168.12.x
```

If not, WiFi connection is incorrect.

### Solution

* Reconnect to robot WiFi
* Wait 30–60 seconds after boot
* Retry ping

---

## 2. SSH to Master node fails

### Symptom

```text id="t4"
ssh pi@192.168.12.1 → Connection timed out / refused
```

### Possible causes

* Robot still booting
* Network not fully initialized
* Wrong IP or user

### Diagnosis

```bash id="t5"
ping 192.168.12.1
```

If ping fails → network issue
If ping works → SSH service issue

### Solution

```bash id="t6"
ssh -o ConnectTimeout=10 pi@192.168.12.1
```

Retry after waiting a few seconds.

---

## 3. SSH works on Head/Body but not Abdomen Nano

### Symptom

```text id="t7"
192.168.123.15 responds to ping but SSH fails
```

### Cause

* Missing credentials (confirmed in lab)

### Solution

```text id="t8"
No technical fix available.
Requires valid credentials from lab/instructor.
```

Do NOT attempt bypass methods.

---

## 4. Robot powers off during testing

### Symptom

* SSH session drops
* Ping stops responding
* All processes disappear

### Possible causes

* Battery instability
* Internal protection shutdown
* Hardware safety trigger

### Solution

```text id="t9"
- Stop testing immediately
- Restart robot
- Avoid long-running processes until stability confirmed
```

---

## 5. Internal nodes not reachable

### Symptom

```text id="t10"
Cannot SSH to 192.168.123.13 or 192.168.123.14
```

### Possible causes

* Master node not routing internal network
* Robot partially booted
* Internal service delay

### Diagnosis

From Master:

```bash id="t11"
ssh pi@192.168.12.1 "ip route"
```

### Expected:

```text id="t12"
192.168.123.0/24 network present
```

---

## 6. Camera processes exist but no video access

### Symptom

* `point_cloud_node` running
* No visible camera stream

### Cause

* Internal perception pipeline only
* No exposed stream interface confirmed

### Solution

```text id="t13"
Only inspection possible at this stage:
ps aux | grep camera
```

No modification recommended.

---

## 7. System becomes slow or unstable

### Symptom

* SSH lag
* Delayed commands
* Robot instability

### Possible causes

* Overloaded Nano node
* Background perception processes
* Low battery

### Solution

```text id="t14"
- Reduce active sessions
- Avoid running multiple diagnostics
- Restart robot if needed
```

---

## Key Rule

```text id="t15"
If unsure → do NOT modify system.
Prefer observation over intervention.
```

---

## End of Part 1

Next section:

👉 **Logs and Debugging**
