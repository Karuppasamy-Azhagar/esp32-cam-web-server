# esp32-cam-web-server
Wi-Fi camera web server using ESP32-CAM (AI Thinker) with live video streaming and snapshot
# ESP32-CAM Web Server

A Wi-Fi camera web server built on the ESP32-CAM (AI Thinker) module. It streams live video to a phone or laptop browser and can work as a portable mini CCTV camera. This was my first hardware mini project.

## Features
- Live video streaming through a web interface
- Snapshot button
- Connects to your Wi-Fi, or starts its own hotspot if no router is found
- Compact, low-cost design
- Powered by a 5V supply or a battery

## Hardware
- ESP32-CAM (AI Thinker) with OV2640 camera
- FTDI USB-TTL adapter (only for programming, not needed with an ESP32-CAM-MB base board)
- 5V 2A power supply or battery

## Wiring (for programming only)
The camera is on the board itself, so no extra wiring is needed.

| FTDI | ESP32-CAM |
|---|---|
| 5V | 5V |
| GND | GND |
| TX | U0R |
| RX | U0T |

Connect IO0 to GND while uploading. Remove it after uploading and press RESET.

## How to run
1. Open `esp32_cam_web_server.ino` in Arduino IDE.
2. Board: AI Thinker ESP32-CAM. PSRAM: Enabled.
3. Set your Wi-Fi name and password in the code.
4. Upload, open the Serial Monitor at 115200 baud and note the IP address.
5. Open that IP in a browser.
6. No router? Join the Wi-Fi `ESP32-CAM-Stream` (password `12345678`) and open `192.168.4.1`.

## What I learned
Hands-on experience with IoT, networking and embedded systems programming.

## Future improvements
- Face detection and recognition
- Cloud data access
- Mobile app integration

## Note
This is a re-created version of my first ESP32-CAM project, rebuilt in 2026.

Status: code written for the AI Thinker ESP32-CAM, not yet re-tested on hardware.
