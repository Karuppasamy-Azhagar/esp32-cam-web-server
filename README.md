# ESP32-CAM Wi-Fi Web Server

A compact camera-streaming project built with the AI-Thinker ESP32-CAM module and OV2640 camera. The board hosts a browser-accessible interface for viewing the live camera stream and capturing snapshots over Wi-Fi.

## Project Overview

- **Controller:** AI-Thinker ESP32-CAM
- **Camera:** OV2640
- **Connectivity:** Wi-Fi
- **Interface:** Web browser on a phone or computer
- **Firmware:** Arduino IDE

## Features

- Live camera streaming through a web interface.
- Snapshot capture from the browser.
- Station-mode connection to an available Wi-Fi network.
- Access-point fallback mode when a router connection is unavailable.
- Portable camera prototype.

## Hardware Requirements

- AI-Thinker ESP32-CAM with OV2640 camera
- FTDI / USB-to-TTL adapter for programming, unless using a compatible ESP32-CAM-MB base
- Stable regulated 5V power supply with adequate current capacity
- Jumper wires

## Programming Connections

| USB-to-TTL adapter | ESP32-CAM |
|---|---|
| 5V | 5V |
| GND | GND |
| TX | U0R / RX0 |
| RX | U0T / TX0 |

For programming, connect IO0 to GND, upload the sketch, disconnect IO0 from GND and reset the board. Follow the adapter and board manufacturer's voltage requirements.

## Setup

1. Open `esp32_cam_web_server.ino` in Arduino IDE.
2. Select the AI Thinker ESP32-CAM board configuration and enable PSRAM as required by the sketch.
3. Configure the Wi-Fi credentials in the source before uploading.
4. Upload the firmware using the appropriate programming connection.
5. Open Serial Monitor at 115200 baud and check the network information printed by the board.
6. Open the displayed IP address in a phone or computer browser.
7. If the access-point fallback is active, connect to the network configured in the sketch and open its displayed access-point address.

## Repository Files

- `esp32_cam_web_server.ino` — ESP32-CAM firmware.
- `SECURITY.md` — security reporting guidance.

## Notes and Limitations

This repository documents a recreated version of the original mini project. The source is intended for the AI-Thinker ESP32-CAM configuration and has not been represented as recently hardware-validated. Confirm the board selection, camera configuration and stable power supply on the actual module.

Change default Wi-Fi credentials before sharing or deploying the project. Avoid publishing private network passwords.

## Project Author

Karuppasamy Azhagar — Second-Year Electronics and Communication Engineering student.


## Circuit Diagram

![AI-Thinker ESP32-CAM programming and power schematic](circuit/esp32-cam-web-server-programming.svg)

[Open the SVG schematic](circuit/esp32-cam-web-server-programming.svg)
