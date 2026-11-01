After the initial onboarding installation of the firmware and application software has been accomplished you can update your device from its own web page.  There is no need to connect it up to a USB cable or even remove it from its current location.  To begin updating your device, click the gears icon, select the System section and then the Firmware tab.

> **Updating from 3.x to 4.0.0?** An update from the 3.x web UI fails. Take a backup, flash 4.0.0 over USB and restore the backup: see [From 3.x to 4.0.0](Installing-the-Firmware#from-3x-to-400-flash-over-usb).
>
> **ESP32-C5 or ESP32-C6?** These have no room for a second firmware, so they are always updated over USB with the onboard file: see [Installing the Firmware](Installing-the-Firmware). Update Firmware on their web page says so.

# Getting the files
Download the files from the [releases](https://github.com/cjkas/ESPSomfy-RTS/releases) page.  Each release lists what has changed and has a set of files for each chip.  You need two of them, for your chip:

| Chip | Firmware | Application |
| --- | --- | --- |
| ESP32 | `SomfyController.ino.esp32.bin` | `SomfyController.littlefs.esp32.bin` |
| ESP32-S3 | `SomfyController.ino.esp32s3.bin` | `SomfyController.littlefs.esp32s3.bin` |
| ESP32-C3 | `SomfyController.ino.esp32c3.bin` | `SomfyController.littlefs.esp32c3.bin` |

The Firmware tab shows your chip next to Hardware, and the update screens name the file they expect.  The application files differ in size between chips, so use the one for yours.

# Performing the update
Update the firmware first, then the application.  Unless the release notes say otherwise, always update in this order.  If you update the application first, it may need commands from the firmware that do not exist yet.

![image](https://github.com/rstrouse/ESPSomfy-RTS/assets/47839015/2dff29d7-b867-4a7f-a843-e6ef37cf8dcf)

1. Click `Update Firmware`, select `SomfyController.ino.<chip>.bin`, and press `Upload File`.  On a computer, a backup of your configuration is downloaded to your browser first.  On a phone or tablet it isn't, so press the backup button on that screen before you upload.  Do not turn off your device until the upload finishes and ESPSomfy RTS reboots.  Give it at least 15 seconds to come back.
2. Check that the Firmware tab shows the new firmware version.
3. Click `Update Application`, select `SomfyController.littlefs.<chip>.bin`, and press `Upload File`.  When it completes, the page reloads and you are finished.

If the page looks wrong after an update, press `Refresh Cache` on the Firmware tab to reload the web UI.

If an update fails half way, the device keeps running its previous firmware.  If the web page doesn't load any more, upload the application file again, or flash the onboard file over USB and restore the backup.

# The Github Update
Versions 2.2.0 to 3.x could download an update from GitHub themselves, from the `Github Update` button.  4.0.0 removed it: the download needed more memory than the device could spare, and it didn't check where the firmware came from.  Download the files yourself instead, as above.  The firmware entity in Home Assistant can't install updates any more; from version 3.0.4 of the integration it shows when a newer release is out.
