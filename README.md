# Penguin

> **P**erception-**E**nabled **N**avigation and **G**eneral-**U**tility **IN**telligence

A hybrid differential legged-wheeled biped rover for embodied AI, computer vision, and autonomous navigation.

**Status:** Controller assembled; firmware bench-tested. Awaiting mechanical integration while AI-driven pipelines are in development.

## Contents

- [Penguin](#penguin)
  - [Contents](#contents)
  - [Overview](#overview)
  - [Hardware](#hardware)
  - [Power](#power)
  - [Firmware](#firmware)
  - [Networking and GUI](#networking-and-gui)
  - [Mechanical](#mechanical)
  - [Rev 1 Bugs](#rev-1-bugs)
  - [Gallery](#gallery)

---

## Overview

I started Penguin to build an intelligent robot from the ground up. It began as a maze-solving rover for a DSA class and grew into my personal robotics platform; I designed its controller PCB and chassis, and continue developing its motion and autonomy.

| Controller | Chassis |
|---|---|
| ![Controller](media/images/contoller-spec.jpeg) | ![Penguin chassis](media/images/cad/chassis/assembly.png) |

## Hardware

| Subsystem | Component / configuration |
|---|---|
| MCU | `ESP32-S3-WROOM-1U-N16`, 16MB flash |
| Expander | `MCP23017`, I2C digital I/O |
| Motors | `N20` wheel-hub motors, `DRV8833`, encoder feedback |
| Servos | DS3218 20kg hip motors, PWM control |
| Camera | `OV2640`, FPC, 8-bit parallel interface |
| IMU | LSM6DSL |
| ToF | Three `VL53L0X` sensors, I2C |
| Display | Mini OLED, I2C |
| Indicators | RGB LED, passive LEDs, passive buzzer |

**full hardware spec** [Hardware circuits and perception shield](docs/hardware.md)

---

## Power

| Rail / function | Configuration |
|---|---|
| Entry | 7.4V LiPo, Molex Micro-Fit header, 12V 7A fuse, PTC resettable fuse |
| Protection | TVS 9V standoff / 10V breakdown / 15.4V clamp; P-channel reverse-polarity protection; 100 µF + ferrite bead + 0.1 µF π-filter |
| BMS | `HY2120` protection IC with dual-MOSFET ground |
| Buck | `TPS5405DR`, 7.4V input to 5V; nominal 271 kHz switching frequency |
| OR-ing | Dual `LM66100` ideal-diode controllers combine USB 5V and buck 5V |
| Logic LDO | `AMS1117`, 5V to 3.3V |
| CMOS motor switch | Controlled `VMOT = 7.4V`; local buck produces `VSERVO = 5V` |
| Voltage sensing | $R_1=100\,k\Omega$, $V_{batt}=7.4V$, $V_{out}=2.8V$, $R_2\approx47k\Omega$ |

---

## Firmware

Firmware is C++ with the Arduino framework via PlatformIO. The implementation is divided into HAL drivers, a core locomotion engine, behaviour logic, and networking.

| Layer | Responsibility |
|---|---|
| HAL drivers | Hardware abstractions for sensors and actuators |
| Core engine | State definitions, balance and velocity control |
| Behaviour | Motion primitives and routines |
| Networking | HTTP, WebSocket telemetry, MJPEG stream |

| Telemetry | Frequency | Period |
|---|---:|---:|
| IMU | 100 Hz | 10 ms |
| Motors | 50 Hz | 20 ms |
| ToF sensors | 25 Hz | 40 ms |
| Battery | 2 Hz | 500 ms |

![Firmware architecture and data flow](media/flow.png)

**full firmware spec:** [Firmware classes, controllers, and telemetry](docs/firmware.md)

---

## Networking and GUI

| Endpoint | Protocol / format | Purpose |
|---|---|---|
| `http://<controller-ip>/` | HTTP text | Connectivity check; returns `penguin --online` |
| `ws://<controller-ip>/ws` | WebSocket JSON | Telemetry packet |
| `http://<controller-ip>/stream` | HTTP MJPEG, `multipart/x-mixed-replace` | Live camera feed |

The dashboard is a local Next.js web application with live camera, IMU/Three.js visualization, proximity visualization, and motor speedometer views.

---

## Mechanical

| Assembly | Function |
|---|---|
| Base | Structural floor/lower walls, mounting posts, access and routing openings |
| Front panel | Camera, perception sensors, and OLED mounting interfaces |
| Cover | Magnetic removable enclosure with ventilation slots |
| Hip arm | Links hip servo to articulated leg |
| Leg | Links arm joint to wheel hardware |

The compact enclosure uses a three-layer internal stack-up for motors, the controller board, and cable routing.

![Penguin chassis and limb assembly](media/images/cad/chassis/assembly.png)

**full mechanical spec** [Mechanical CAD parts](docs/mechanical.md)

## Rev 1 Bugs

- Reversed camera header; addressed by an extension board and B-Type FPC cable.
- `DRV8833` `VM` and `VINT` pins are missing GND ties.
- Buzzer and RGB LED require a clock signal but are routed to `MCP23017` pins.

---

## Gallery

![Penguin selfie](media/images/penguin_selfie.png)

![Penguin face](media/images/penguin_face.jpg)

---

Jeevan Sanchez, 2026
