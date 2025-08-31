## Prerequisitites

You'll need to install ESPTool to backup your shrooly firmware and install the new version. The Shrooly is essentially build around an ESP32S3-Devkit-C so it's super easy to work with when you have the right tools.

### Setting up ESPTool on Windows

* Plug your Shrooly into your computer using a USB cable
* It should be identified as a "USB JTAG/serial debug unit"

<img width="320" height="252" alt="image" src="https://github.com/user-attachments/assets/9d4c8451-50fe-4d8e-8fd0-4c99cce47000" />

* If it isn't automatically recognized you might need the driver for the [Silicon Labs CP2102N-A02-GQFN28 UART](https://www.silabs.com/software-and-tools/usb-to-uart-bridge-vcp-drivers)
* It should be assigned a COM port that you can see in Device Manager

<img width="469" height="566" alt="image" src="https://github.com/user-attachments/assets/06333156-101b-4d3c-a1b0-6e17ac8888af" />

* Then you can download the [Binary Version of ESPTool](https://github.com/espressif/esptool/releases)
* Then just unzip that file and from a command prompt you can interact with your shrooly

<img width="1008" height="403" alt="image" src="https://github.com/user-attachments/assets/bc6c1427-09c6-40ff-b5c0-59ff27891136" />

### Setting up ESPTool on Linux

While you could probably use the binary version on linux, it's easier to install it through Python.

* First create folder, i use `~/dev/esptool`
* Move into that folder and create a python virtual environment with `python -m venv .venv`
* Then activate your virtual environment (you'll do this every time you want to use esptool) with `source .venv/bin/activate`
* Then install esptool with `pip install esptool`
* Then you can query your shrooly with `esptool --port /dev/ttyACM0 flash_id`


---

## Backing Up Your Shrooly Firmware

These steps assume Linux. On Windows your port may look like `COM3`, on macOS it may look like `/dev/cu.usbserial...`.

1. **Check flash size**  
   Connect your Shrooly to USB and run:
   ```bash
   esptool --port /dev/ttyACM0 flash_id
   ```
   Expected output:
   ```
   Detected flash size: 16MB
   ```
   If you see anything else, proceed with caution — you may have a hardware variant.

2. **Backup the full flash**  
   Dump the entire 16MB flash to a file:
   ```bash
   esptool --port /dev/ttyACM0 read_flash 0x000000 0x1000000 shrooly_backup.bin
   ```
   This will take some time and produce a 16,777,216-byte file.

   ✅ **Keep this backup safe!**  
   - You’ll need it to restore the original firmware.  
   - It contains your device serial number and Wi-Fi config — don’t share it without sanitizing.

---

## Flashing the Experimental Firmware

1. **Download the firmware**  
   Get the latest development build:  
   [OpenShrooly dev-latest release](https://github.com/grahamsz/openshrooly/releases/tag/dev-latest)

   Download `openshrooly-esp32s3.factory.bin` (The `openshrooly-esp32s3.ota.bin` file is only useful if you are running an earlier OpenShrooly build).

2. **Flash with esptool**  
   Example:
   ```bash
   esptool --chip esp32s3 --port /dev/ttyACM0 --baud 460800 write_flash -z 0x0 openshrooly-esp32s3.factory.bin
   ```

3. **First boot**  
   - After flashing, the device will create a Wi-Fi access point:  
     **SSID:** `OpenShrooly`  
   - Connect to this AP and browse to http://192.168.4.1 and you can enter your home WiFi details
   - (Sometimes ESP home boots up and fails to start it's DHCP server, power cycling sometimes helpes here or you can connect with a static IP like 192.168.4.2)
   - Once configured, it will reboot and join your network. 
   - Access the built-in web interface at the Shrooly’s IP on your LAN.  You might be able to use `http://openshrooly` or `http://openshrooly.local` if mDns works on your home network, otherwise you might have to look in your router's DHCP allocations to find the address
   - 
---

## Restoring the Original Firmware

If you need to roll back to the stock Shrooly software:

1. **Ensure you have your backup file** (`shrooly_backup.bin`).  
   This was created in the backup step above.

2. **Flash the backup back onto the device**  
   ```bash
   esptool --chip esp32s3 --port /dev/ttyACM0 --baud 460800 write_flash -z 0x0 shrooly_backup.bin
   ```

3. **Reboot**  
   After flashing, disconnect and power cycle the device. It should boot back into the original factory firmware.
