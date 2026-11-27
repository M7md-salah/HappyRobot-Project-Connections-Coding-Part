<div align="center">

# 🤖 Happy Robot — Smart AI Companion

An interactive educational robot built to reduce excessive screen time while giving parents a local, interactive view of their child.

![C++](https://img.shields.io/badge/C++-00599C?style=for-the-badge&logo=cplusplus&logoColor=white)
![ESP32-CAM](https://img.shields.io/badge/ESP32--CAM-000000?style=for-the-badge&logo=espressif&logoColor=white)
![Arduino](https://img.shields.io/badge/Arduino-00979D?style=for-the-badge&logo=arduino&logoColor=white)
[![License: MIT](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)](LICENSE)

</div>

<div align="center">
  <img width="1280" height="720" alt="Happy Robot prototype" src="https://github.com/user-attachments/assets/8837b764-07fe-454b-83ab-cdf558c18ca5" />
</div>

---

## Table of Contents

- [Project Overview](#project-overview)
- [Features](#features)
- [Repository Contents](#repository-contents)
- [Hardware](#hardware)
- [Recommended Sketch](#recommended-sketch)
- [Software Setup](#software-setup)
- [Wiring](#wiring)
- [Running the Robot](#running-the-robot)
- [Motor Control](#motor-control)
- [Built-In Libraries](#built-in-libraries)
- [Limitations and Safety](#limitations-and-safety)
- [Team EngMechaffine](#team-engmechaffine)
- [Acknowledgments](#acknowledgments)
- [License](#license)

---

## Project Overview

**Happy Robot** was developed by **EngMechaffine** during **MakerVerse Hackathon Season 2**, hosted by AL_Muka'ab and Creativa Hub Sohag.

The prototype combines an ESP32-CAM, an OLED display, an I2C keypad, sensors, and a motor driver to provide:

- Interactive games and reactions on a local OLED interface
- A local Wi-Fi web dashboard
- A live MJPEG camera stream
- Wi-Fi-based joystick motor control
- Temperature and humidity readings
- A keypad-based menu and emergency stop

---

## Features

- Live camera stream and snapshot capture
- Eight-direction web joystick control
- Automatic motor stop when control commands stop
- OLED lock screen with clock and environmental readings
- Number guessing, Tic-Tac-Toe, and reaction games
- Random animated expressions
- 2.4 GHz Wi-Fi support
- Offline keypad operation
- Periodic Wi-Fi reconnection attempts
- NTP time synchronization

---

## Repository Contents

```text
Happy Robot Code/
├── happy_robot_keypad_features_wifi_drive.ino  # Recommended Wi-Fi and keypad build
├── happy_robot.ino                             # Earlier build with keypad drive mode
├── happy_robot_wifi.ino                        # Simplified Wi-Fi-only build
├── happy_robot_74hc595.ino                     # 74HC595-based motor-control build
├── 74hc595_wiring.md                           # Shift-register wiring instructions
├── documents/                                  # I2C keypad datasheets and notes
├── examples/                                   # Keypad library examples
├── happy_robot_claude/                         # Development variant
├── happy_robot_mahmoud/                        # Development variants
├── TEST2.cpp                                   # Component test
└── Keypad Test.md                              # Keypad testing notes
```

> **Note:** Most variations of `happy_robot*.ino` contain experimental or intermediate implementations. The repository does not currently designate a release build, so test all hardware connections before deployment.

---

## Hardware

### Main Components

- AI-Thinker ESP32-CAM
- ESP32-CAM-compatible OV2640 or OV3660 camera
- Arduino Uno
- L298N dual H-bridge motor driver
- SH1106 128×64 OLED display
- 4×4 keypad
- PCF8574 I2C keypad expander
- DHT11 temperature and humidity sensor
- Two DC motors
- 3D-printed or fabricated chassis
- External motor power supply
- 74HC595 shift register *(for the shift-register variant only)*

> **Power Warning:** The ESP32-CAM and motors must use a stable power supply. Do not rely on the ESP32-CAM `3.3 V` rail to power the motors.

---

## Recommended Sketch

The recommended starting point is:

```text
Happy Robot Code/happy_robot_keypad_features_wifi_drive.ino
```

This implementation combines:

- ESP32-CAM live video
- OLED keypad menu
- DHT11 temperature and humidity monitoring
- NTP clock
- Wi-Fi web joystick
- Eight-direction motor control
- Independent motor safety watchdog
- Interactive games and expressions

The sketch uses direct L298N control on `GPIO 2`, `4`, `12`, and `16`.

---

## Software Setup

### 1. Install Arduino IDE
Use Arduino IDE 2.x or a recent compatible release.

### 2. Add ESP32 Board Support
Add Espressif ESP32 board support through **Tools → Board → Boards Manager**. Install a board package version that includes ESP32-CAM support and its camera library.

### 3. Install Required Libraries
Install the following Arduino libraries:

- `Adafruit GFX`
- `Adafruit SH110X`
- `Keypad`
- `Keypad_I2C`
- `DHT sensor library`
- `Adafruit Unified Sensor`
- `esp32-camera` *(if not already provided by the ESP32 board package)*

### 4. Select the Board
1. Open `happy_robot_keypad_features_wifi_drive.ino`.
2. Select **AI Thinker ESP32-CAM** (or the closest matching ESP32-CAM board profile).
3. Enable **PSRAM** when available.
4. Set the upload speed to a stable value for your USB-to-UART adapter.
5. Select the correct serial port.

### 5. Configure Wi-Fi
Before uploading, replace the placeholder values in the sketch:

```cpp
const char* ssid = "YOUR_2_4GHZ_WIFI_NAME";
const char* password = "YOUR_WIFI_PASSWORD";
```

> **Note:** Do not commit real or reused credentials. The ESP32 uses a `2.4 GHz` Wi-Fi radio—networks or hotspots configured for `5 GHz` only will not be visible.

### 6. Upload the Sketch
Upload the sketch using an external USB-to-UART adapter if the board does not include an onboard USB connector.

If uploading fails:
- Connect `GPIO 0` to `GND` to enter upload mode
- Press the reset button
- Verify the upload port
- Disconnect motor wiring while diagnosing upload or boot problems
- Return `GPIO 0` to normal operation and reset the board

---

## Wiring

### Display and Keypad

| Module | ESP32-CAM Pin |
| :--- | :--- |
| OLED SDA | `GPIO 13` |
| OLED SCL | `GPIO 14` |
| Keypad expander SDA | `GPIO 13` |
| Keypad expander SCL | `GPIO 14` |
| DHT11 data | `GPIO 15` |
| PCF8574 address | `0x20` *(default)* |

The OLED and keypad expander share the I2C bus.

### Direct L298N Motor Wiring

| L298N Input | ESP32-CAM Pin |
| :--- | :--- |
| `IN1` | `GPIO 2` |
| `IN2` | `GPIO 4` |
| `IN3` | `GPIO 12` |
| `IN4` | `GPIO 16` |

The camera pin assignment and I2C assignment must remain unchanged for the recommended sketch.

- Enable both L298N motor channels or connect `ENA` and `ENB` to `5 V`.
- Connect all grounds together.
- Use a separate motor supply rated for the selected motors.
- Add a sufficient bulk capacitor near the L298N and motor supply.
- Never draw motor current directly from the ESP32-CAM `3.3 V` pin.

### Pin Safety Notes

`GPIO 12` and `GPIO 2` are ESP32 boot-strapping pins. `GPIO 12` must be held low during reset or the board may fail to boot. `GPIO 4` is also connected to the ESP32-CAM onboard flash LED, so some motor activity may illuminate or flicker that LED.

Before replacing the direct motor wiring with the 74HC595 variant, read:

```text
Happy Robot Code/74hc595_wiring.md
```

---

## Running the Robot

1. Assemble and inspect all wiring.
2. Upload the recommended sketch.
3. Open the **Serial Monitor** at `115200` baud.
4. Wait for the robot to connect to Wi-Fi.
5. Read the IP address from the Serial Monitor or OLED display.
6. Open the IP address in a browser on the same Wi-Fi network.
7. Press `#` on the keypad to open the menu.

The browser dashboard provides:
- Live camera feed
- Snapshot capture
- Web joystick
- Emergency stop
- Temperature and humidity readings
- Device time

---

## Motor Control

The joystick sends movement commands to:

```http
GET /move?dir=<direction>
```

Supported values:

```text
forward
backward
left
right
forward_left
forward_right
backward_left
backward_right
stop
```

The web interface repeats movement commands while the joystick is pressed. The ESP32 independently stops the motors if no command is received for approximately `800 ms`.

To stop manually:
- Release the joystick
- Press **Emergency Stop**
- Send `stop` to `/move`
- Reset or power off the robot

---

## Built-In Libraries

The recommended sketch includes:
- ESP32 Wi-Fi and HTTP servers
- ESP32-CAM capture and MJPEG streaming
- Adafruit SH110X OLED graphics
- `Keypad_I2C` and `Keypad`
- DHT11 sensor support
- NTP time synchronization
- FreeRTOS motor watchdog task
- Number Guess, Tic-Tac-Toe, and reaction games
- Animated OLED expressions
- Direct L298N differential-drive control

---

## Limitations and Safety

- The web dashboard is intended for use on a trusted local network.
- The available HTTP endpoints do not include authentication or encryption.
- Do not expose port `80` or port `81` directly to the public internet.
- The software disables the brownout detector in some variants, which may allow operation at the cost of masking an undersized power supply.
- DHT11 readings can be inaccurate or produce `NaN` if disconnected or poorly powered.
- The recommended code uses full-speed (bang-bang) motor control; it does not implement PWM speed control.
- The motor software includes watchdog protection, but physical guards and safe test procedures are still required.
- Multiple sketch variants exist, and some may use different pin assignments.
- The AI and "smart companion" features are currently interactive software features; this repository does not contain a cloud AI or machine-learning service.
- The repository does not contain a formal test suite or CI workflow.

---

## Team EngMechaffine

| Member | Role |
| :--- | :--- |
| **Mohamed Salah Al Dien** | Team Leader, Hardware Assembly, 3D and Laser Design |
| **Mohamed Amr** | Software and AI Development |
| **Mahmoud Tarek** | Hardware Engineering and Circuits |
| **Mahmoud Karam** | Assistant Designer and Video Editor |
| **Andrew Micheal** | Public Relations, Review, and Photography |

---

## Acknowledgments

Special thanks to **Creativa Hub Sohag** for workspace access, fabrication equipment, and MakerVerse mentorship.

---

## License

This project is licensed under the **MIT License** — see the [LICENSE](LICENSE) file for details.
