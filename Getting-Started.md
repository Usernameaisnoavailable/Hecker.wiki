# Getting Started with Hecker 🛠️

Follow these steps to set up **Hecker** on your ESP32 WROOM. You’ll need to download multiple files (firmware, bootloader, and partition table) from the [Releases](https://github.com/Usernameaisnoavailable/Hecker/releases) page and flash them onto your ESP32 using the ESP32 Web Flasher or a flashing tool like `esptool.py`.

---

## Requirements
- **Hardware**:
  - ESP32 WROOM
  - USB cable
- **Software**:
  - ESP32 Web Flasher (browser-based) or `esptool.py` (Python-based flashing tool).
  - Files from the [Releases](https://github.com/Usernameaisnoavailable/Hecker/releases) page.

---

## Required Files
1. **Bootloader**:
   - File name: `bootloader_xxx.bin`
   - Purpose: Initializes the ESP32 on boot.
2. **Partition Table**:
   - File name: `partitions_xxx.bin`
   - Purpose: Defines the memory layout for the firmware.
3. **Firmware**:
   - File name: `firmware_xxx.bin`
   - Purpose: The main Hecker application.

*(Replace `xxx` with the version number of the release you’re using.)*

---

## Installation Steps Using ESP32 Web Flasher

### Step 1: Download the Required Files
- Go to the [Releases](https://github.com/Usernameaisnoavailable/Hecker/releases) page.
- Download the `bootloader_xxx.bin`, `partitions_xxx.bin`, and `firmware_xxx.bin` files.

<!-- Insert an image showing the Releases page with all required files highlighted. -->

---

### Step 2: Connect Your ESP32 to Your Computer
- Plug in your ESP32 WROOM using a USB cable.
- Ensure all necessary drivers for your ESP32 are installed.

<!-- Insert an image showing an ESP32 connected via USB. -->

---

### Step 3: Open the ESP32 Web Flasher
- Navigate to the [ESP32 Web Flasher](https://espressif.github.io/esp-web-tools/).
- Click on the "Connect" button.
- Select your ESP32 device from the list.

<!-- Insert an image showing the Web Flasher with the "Connect" button highlighted. -->

---

### Step 4: Flash the Files in Sequence
1. **Flash the Bootloader**:
   - Upload the `bootloader_xxx.bin` file.
   - Follow the on-screen instructions.

2. **Flash the Partition Table**:
   - Upload the `partitions_xxx.bin` file.
   - Follow the on-screen instructions.

3. **Flash the Firmware**:
   - Upload the `firmware_xxx.bin` file.
   - Follow the on-screen instructions.

<!-- Insert an image showing the Web Flasher in action, flashing each file. -->

---

### Step 5: Verify Installation
- Once all files are flashed, the ESP32 will reboot.
- You can now connect to it via the CLI or wait for the planned web interface in future updates.

<!-- Insert an image showing a successful flashing message in the Web Flasher. -->

---

## Troubleshooting
- **ESP32 not detected by Web Flasher**: Ensure you’ve installed the correct drivers for your ESP32.
- **Flashing process fails**: Try using a different USB cable or port. If the problem persists, use `esptool.py` as an alternative.

---

## Advanced: Flashing with `esptool.py`
For advanced users, you can use `esptool.py` to flash the files manually. Here’s the command sequence:
```bash
esptool.py --chip esp32 --port /dev/ttyUSB0 write_flash \
    0x1000 bootloader_xxx.bin \
    0x8000 partitions_xxx.bin \
    0x10000 firmware_xxx.bin
```
Replace `/dev/ttyUSB0` with the correct port for your ESP32 and `xxx` with the version number of your files.

---

For additional help, refer to the [FAQ](./FAQ).