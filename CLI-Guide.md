# Command-Line Interface (CLI) Guide

## Overview
The CLI provides full control over Hecker's features. Use the terminal to execute commands and test networks.

---

## Commands
### WiFi Commands
- `scan-wifi`: Scan for nearby WiFi networks.
- `deauth <target>`: Kick a device off the network.
- `capture-handshake`: Start capturing WiFi handshakes.
- `spoof-mac <address>`: Spoof your MAC address.
- `jam-wifi <channel>`: Disrupt WiFi communication on a specific channel.

### BLE Commands
- `ble-scan`: Scan for nearby Bluetooth devices.
- `ble-inject <device>`: Send custom BLE packets.
- `ble-advertise <name>`: Make your ESP32 show up as a BLE device.

### General Commands
- `status`: Display the current status of Hecker.
- `help`: Show a list of all available commands.

---

For troubleshooting, refer to the [FAQ](./FAQ).