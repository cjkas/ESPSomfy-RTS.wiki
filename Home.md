This wiki provides instructions on how to create your ESPSomfy RTS radio device and how to configure it.

> **Updating from 3.x to 4.0.0?** Flash 4.0.0 over USB, then restore a backup: see [From 3.x to 4.0.0](Installing-the-Firmware#from-3x-to-400-flash-over-usb). Update the Home Assistant integration first.

# Build the device
* [Simple ESPSomfy RTS device](Simple-ESPSomfy-RTS-device): an ESP32, a CC1101 transceiver and a few wires, with pinouts for the common boards.
* [Mini ESP32s3 Device Build](Mini-ESP32s3-Device-Build): a smaller build in a box.
* [Controlling Motors with GPIO](Controlling-Motors-with-GPIO): drive motors from relays or a wired-up remote instead of the radio.

# Install and update
* [Installing the Firmware](Installing-the-Firmware): flash a new device over USB.
* [Updating ESPSomfy RTS](Updating-ESPSomfy-RTS): update a running device from its web page.

# Set it up
* [Configuring the Software](Configuring-the-Software): connect to your network, set up the radio, add and pair shades, link remotes, groups, backup and restore.
* [User Interface Reference](User-Interface-Reference): what each screen and setting does.

# Connect other systems
* [Integrations](Integrations): Home Assistant, MQTT, the HTTP routes and the socket.
* [Backup File Anatomy](Backup-File-Anatomy): the layout of a backup file.

ESPSomfy RTS was started by [rstrouse](https://github.com/rstrouse/ESPSomfy-RTS), and this fork carries it on. Releases are on [GitHub](https://github.com/cjkas/ESPSomfy-RTS/releases); report problems in the [issues](https://github.com/cjkas/ESPSomfy-RTS/issues).
