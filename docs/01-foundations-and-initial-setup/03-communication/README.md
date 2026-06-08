# Communication Setup

## Purpose

This section documents the communication setup used to connect a host computer to the Unitree Go1.

The goal is to help users understand the robot network structure, connect to the correct interface, access the internal computers through SSH, and identify current limitations related to external internet access.

This section also documents the laboratory findings related to the robot access point, internal robot network, and the attempted external WiFi connection.

---

## Validation Status

Status: **Partially lab validated**

The following items were validated in the laboratory:

* Host computer connection to the robot WiFi access point.
* SSH access to the Master node through `pi@192.168.12.1`.
* Internal network visibility from the Master node.
* SSH access to the Head Nano at `192.168.123.13`.
* SSH access to the Body Nano at `192.168.123.14`.
* Ping response from the Abdomen Nano at `192.168.123.15`.
* Identification of the main network interfaces: `wlan1`, `wlan0`, and `eth0`.
* Internet connectivity check from the Master node.

The following items remain pending or not fully validated:

* SSH access to the Abdomen Nano at `192.168.123.15`.
* Stable external internet access from the robot.
* Hidden laboratory WiFi connection through `wlan0`.
* Online updates from the robot network.

During later laboratory testing, the robot showed unstable power behavior and powered off unexpectedly. Because of this, the external WiFi test could not be completed.

---

## Network Overview

The Unitree Go1 uses multiple network interfaces and internal computers.

During laboratory testing, the following network structure was observed:

| Interface / Node   |           Address | Function                              | Status                   |
| ------------------ | ----------------: | ------------------------------------- | ------------------------ |
| Host computer      |    `192.168.12.x` | Computer connected to robot WiFi      | Validated                |
| Robot WiFi AP      |    `192.168.12.1` | Main access point for user connection | Validated                |
| Master internal IP | `192.168.123.161` | Internal robot network address        | Observed                 |
| Head Nano          |  `192.168.123.13` | Vision / camera-related node          | Validated                |
| Body Nano          |  `192.168.123.14` | Vision / camera-related node          | Validated                |
| Abdomen Nano       |  `192.168.123.15` | Internal node                         | Ping worked, SSH pending |

---

## Main Network Interfaces

The following interfaces were observed on the Master node:

```text
eth0   192.168.123.161
wlan1  192.168.12.1
wlan0  external WiFi candidate interface
```

### `wlan1`

`wlan1` is the robot access point interface.

It provides the network used by the host computer to connect to the robot.

```text
wlan1 = robot WiFi access point
IP    = 192.168.12.1
```

Important:

Do not modify or disconnect `wlan1` during normal remote access. If this interface is changed incorrectly, the host computer may lose connection to the robot.

---

### `eth0`

`eth0` is used for the robot internal network.

```text
eth0 = internal robot network
IP   = 192.168.123.161
```

This interface allows the Master node to communicate with internal robot computers such as the Nano nodes.

---

### `wlan0`

`wlan0` was identified as the candidate interface for connecting the robot to an external WiFi network.

```text
wlan0 = candidate external WiFi interface
```

During laboratory testing, `wlan0` was not fully validated as an external internet connection because the robot became unstable and powered off before the test could be completed.

---

## Connect Host Computer to Robot WiFi

Connect the host computer to the Unitree Go1 WiFi network.

The host computer should receive an address in the robot access point network.

Example:

```text
Host computer: 192.168.12.x
Robot:         192.168.12.1
```

Verify connectivity from the host computer:

```bash
ping -c 4 192.168.12.1
```

Expected result:

```text
64 bytes from 192.168.12.1
```

Laboratory status: **Validated**

---

## SSH Access to the Master Node

The validated SSH method for the Master node was:

```bash
ssh pi@192.168.12.1
```

Verify the connection:

```bash
ssh -o ConnectTimeout=10 pi@192.168.12.1 "hostname; date; ip -br a"
```

Expected hostname observed during laboratory testing:

```text
raspberrypi
```

Laboratory status: **Validated**

---

## SSH Access to Internal Nano Nodes

After connecting to the robot network, the internal Nano nodes can be accessed through their internal IP addresses.

### Head Nano

```bash
ssh unitree@192.168.123.13
```

Laboratory status: **Validated**

Observed information:

```text
Hostname: unitree-desktop
OS: Ubuntu 18.04.5 LTS
Kernel: 4.9.201-tegra
```

---

### Body Nano

```bash
ssh unitree@192.168.123.14
```

Laboratory status: **Validated**

---

### Abdomen Nano

```bash
ping -c 4 192.168.123.15
```

Ping status: **Validated**

SSH attempt:

```bash
ssh unitree@192.168.123.15
```

SSH status: **Pending**

Reason:

```text
The node responded to ping, but the tested SSH credentials were not accepted.
```

This should be documented as unavailable credentials, not as a failed network procedure.

---

## Verify Internal Network from the Master Node

From the host computer, run:

```bash
ssh pi@192.168.12.1 "
echo '===== HOSTNAME ====='
hostname
echo '===== IP ADDRESSES ====='
ip -br a
echo '===== ROUTES ====='
ip route
"
```

Expected observations from laboratory testing included:

```text
wlan1  192.168.12.1
eth0   192.168.123.161
```

The Master node was able to communicate with internal robot nodes on the `192.168.123.x` network.

Laboratory status: **Validated**

---

## Internet Connectivity Check

External internet access should not be assumed.

Before running commands that require internet, such as `sudo apt update`, `git fetch`, or package installation, test connectivity first.

Run:

```bash
ssh pi@192.168.12.1 "
echo '===== ROUTE ====='
ip route
echo '===== DNS ====='
cat /etc/resolv.conf
echo '===== PING PUBLIC IP ====='
ping -c 3 8.8.8.8
echo '===== PING DOMAIN ====='
ping -c 3 google.com
"
```

Laboratory observation:

```text
ping 8.8.8.8 failed with Destination Host Unreachable.
```

Result:

```text
Internal robot communication: available
External internet access: not validated
Online updates: not recommended from current network state
```

Laboratory status: **Internet access not validated**

---

## Hidden External WiFi Attempt

A hidden laboratory WiFi connection was attempted using `wlan0`.

The goal was to keep the robot access point active on `wlan1` while using `wlan0` for external internet access.

Important rule:

```text
Do not modify wlan1.
Use wlan0 only for external WiFi testing.
```

The following tools were available on the Master node:

```text
/sbin/wpa_supplicant
/usr/bin/wpa_passphrase
/sbin/dhclient
/sbin/dhcpcd
```

### Temporary Hidden WiFi Configuration

This procedure should be run **inside the Master node**, after connecting through:

```bash
ssh pi@192.168.12.1
```

Do not type the WiFi password directly in the documentation or in screenshots.

```bash
IFACE="wlan0"
SSID="<hidden-wifi-ssid>"

read -s -p "WiFi password: " WIFI_PSK
echo

/usr/bin/wpa_passphrase "$SSID" "$WIFI_PSK" > /tmp/go1_lab_wifi.conf
unset WIFI_PSK

sed -i '/^\s*#psk=/d' /tmp/go1_lab_wifi.conf
sed -i '/network={/a\    scan_ssid=1' /tmp/go1_lab_wifi.conf
```

Verify that the file exists without exposing the password:

```bash
ls -lh /tmp/go1_lab_wifi.conf
grep -E "ssid=|scan_ssid=" /tmp/go1_lab_wifi.conf
grep -q "psk=" /tmp/go1_lab_wifi.conf && echo "psk exists"
```

Start the WiFi connection attempt:

```bash
sudo ip link set wlan0 up
sudo pkill -f "wpa_supplicant.*wlan0" 2>/dev/null || true
sudo /sbin/wpa_supplicant -B -i wlan0 -c /tmp/go1_lab_wifi.conf -P /tmp/go1_lab_wifi.pid

sleep 10

iw dev wlan0 link
ip -br a wlan0
```

If `wlan0` connects successfully, request an IP address:

```bash
sudo /sbin/dhclient -v wlan0
ip -br a wlan0
ip route
```

Then test internet access:

```bash
ping -c 3 8.8.8.8
ping -c 3 google.com
```

Laboratory result:

```text
The hidden WiFi connection procedure was attempted but could not be completed because the robot became unstable and powered off.
```

Final status:

```text
Hidden WiFi on wlan0: attempted, not fully validated
External internet: not validated
```

---

## Recommended Communication Workflow

For normal laboratory work:

1. Power on the robot safely.
2. Connect the host computer to the robot WiFi.
3. Verify ping to `192.168.12.1`.
4. SSH into the Master node using `pi@192.168.12.1`.
5. Verify internal network interfaces.
6. Access Nano nodes only if needed.
7. Do not modify `wlan1`.
8. Do not assume the robot has internet access.
9. Run internet checks before any update-related command.
10. Document failures and limitations.

---

## Troubleshooting

| Problem                                            | Possible Cause                                               | Suggested Action                                |
| -------------------------------------------------- | ------------------------------------------------------------ | ----------------------------------------------- |
| Cannot ping `192.168.12.1`                         | Host is not connected to robot WiFi                          | Reconnect to robot WiFi and check host IP       |
| SSH to `pi@192.168.12.1` fails                     | Wrong network, robot not ready, or SSH issue                 | Ping first, then retry SSH with timeout         |
| SSH to Nano fails                                  | Wrong IP, unavailable credentials, or internal routing issue | Test ping first, then document SSH result       |
| `192.168.123.15` accepts ping but not SSH          | Credentials unavailable                                      | Mark as pending, do not bypass credentials      |
| `ping 8.8.8.8` fails                               | No external internet route                                   | Do not run online updates                       |
| `ping 8.8.8.8` works but `google.com` fails        | DNS issue                                                    | Check `/etc/resolv.conf`                        |
| `wlan0` does not connect                           | WiFi credentials, hidden SSID, signal, or interface issue    | Verify `scan_ssid=1`, check `iw dev wlan0 link` |
| Robot powers off during network testing            | Robot power instability                                      | Stop testing and document limitation            |
| Host loses connection after changing WiFi settings | `wlan1` may have been affected                               | Avoid modifying `wlan1`; reconnect to robot AP  |

---

## Safety Notes

Do not modify network services without a rollback plan.

Avoid commands such as:

```bash
sudo systemctl restart networking
sudo systemctl disable hostapd
sudo systemctl stop hostapd
sudo ip addr flush dev wlan1
sudo ifconfig wlan1 down
```

These commands may break the robot WiFi access point and cause loss of remote access.

---

## Final Laboratory Communication Summary

| Item                                  | Status                            |
| ------------------------------------- | --------------------------------- |
| Host connection to robot WiFi         | Validated                         |
| Ping to `192.168.12.1`                | Validated                         |
| SSH to Master `pi@192.168.12.1`       | Validated                         |
| Internal Master IP `192.168.123.161`  | Observed                          |
| SSH to Head Nano `192.168.123.13`     | Validated                         |
| SSH to Body Nano `192.168.123.14`     | Validated                         |
| Ping to Abdomen Nano `192.168.123.15` | Validated                         |
| SSH to Abdomen Nano `192.168.123.15`  | Pending credentials               |
| External internet access              | Not validated                     |
| Hidden WiFi on `wlan0`                | Attempted, not completed          |
| Robot AP on `wlan1`                   | Validated, should not be modified |

---

## Known Limitations

The following limitations affected communication testing:

* The robot did not have stable external internet access during testing.
* `ping 8.8.8.8` failed from the Master node.
* The hidden WiFi connection attempt could not be completed because the robot powered off.
* Abdomen Nano SSH access could not be validated because valid credentials were unavailable.
* Online update workflows should not be executed until stable internet connectivity is validated.

---

## Open Questions

The following items remain pending:

* Confirm stable external internet access for the robot.
* Validate whether `wlan0` can reliably connect to an external WiFi network.
* Confirm whether Ethernet or internet sharing is a better method for updates.
* Confirm valid SSH credentials for Abdomen Nano `192.168.123.15`.
* Document a safe recovery procedure if robot WiFi access is lost.
