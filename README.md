# Penguin

> **P**erception-**E**nabled **N**avigation and **G**eneral-**U**tility **IN**telligence

A hybrid differential legged-wheeled biped rover for embodied AI, computer vision, and autonomous navigation.

**Status:** Controller assembled; firmware bench-tested. Awaiting mechanical integration while AI-driven pipelines are in development.

<details>
<summary>Contents</summary>

- [Penguin](#penguin)
  - [Overview](#overview)
  - [Hardware](#hardware)
  - [Power](#power)
  - [Firmware](#firmware)
  - [Networking and GUI](#networking-and-gui)
  - [Mechanical](#mechanical)
  - [Rev 1 Improvements](#rev-1-improvements)
  - [Folder Structure](#folder-structure)
  - [Gallery](#gallery)

</details>

---

## Overview

I started Penguin to build an intelligent robot from the ground up. It began as a maze-solving rover for a DSA class and grew into my personal robotics platform; I designed its controller PCB and chassis, and continue developing its motion and autonomy.

| Controller | Chassis |
|---|---|
| ![Controller](media/images/controller-spec.jpeg) | ![Penguin chassis](media/images/cad/chassis/assembly.png) |

## Hardware

Penguin's electronics are split between a custom controller PCB and a perception shield, with the controller integrating compute, power, motor drive, and I/O. The design combines direct OV2640 camera and control signals with I2C GPIO expansion, and shares 5V from USB or the battery buck; hardware is bench-tested with firmware ahead of mechanical integration.

| Subsystem | Component / configuration |
|---|---|
| MCU | `ESP32-S3-WROOM-1U-N16`, 16MB flash |
| Expander | `MCP23017`, I2C digital I/O |
| Motors | `N20` wheel-hub motors, `DRV8833`, encoder feedback |
| Servos | `DS3218` 20kg hip motors, PWM control |
| Camera | `OV2640`, FPC, 8-bit parallel interface |
| IMU | `LSM6DSL` |
| ToF | Three `VL53L0X` sensors, I2C |
| Shield ToF sensor | `VL53L0CXV` |
| Shield ambient-light sensor | `VEML6030` |
| Shield temperature/humidity sensor | `AHT20` |
| Display | Mini OLED, I2C |
| Indicators | RGB LED, passive LEDs, passive buzzer |

**Full hardware spec:** [Hardware circuits and perception shield](docs/hardware.md)

---

## Power

Power distribution separates the protected battery input, regulated logic rails, and switched motor supply. USB and battery-derived 5V are combined for the logic path, while the battery rail also supplies motor power; the table summarizes the main stages.

| Rail / function | Configuration |
|---|---|
| Entry | 7.4V LiPo, Molex Micro-Fit header, 12V 7A fuse, PTC resettable fuse |
| Protection | TVS 9V standoff / 10V breakdown / 15.4V clamp; P-channel reverse-polarity protection; 100 µF + ferrite bead + 0.1 µF π-filter |
| BMS | `HY2120` protection IC with dual-MOSFET ground |
| Buck | `TPS5405DR`, 7.4V input to 5V; nominal 271 kHz switching frequency |
| OR-ing | Dual `LM66100` ideal-diode controllers combine USB 5V and buck 5V |
| Logic LDO | `AMS1117`, 5V to 3.3V |
| CMOS motor switch | Controlled `VMOT = 7.4V`; local buck produces `VSERVO = 5V` |
| Voltage sensing | $R_1=100\,k\Omega$, $V_{batt}=7.4V$, $V_{out}=2.8V$ / $R_2\approx47\,k\Omega$ *(verify)* |

<details>
<summary>Power-path, protection, and divider notes</summary>

The 7.4V LiPo input uses a 12V 7A fuse and PTC resettable fuse for over-current protection. A TVS diode has 9V standoff, 10V breakdown, and 15.4V clamp ratings; a P-channel MOSFET provides reverse-polarity protection. A 100µF capacitor, ferrite bead, and 0.1µF capacitor form the input π-filter.

The `TPS5405DR` converts protected battery power to 5V. USB 5V and buck 5V feed dual `LM66100` ideal-diode controllers, which combine the sources and prevent backfeeding.

The `HY2120` monitors Cell 1 from the nominal 3.7V balance tap and Cell 2 from nominal 7.4V `VDD`, using a dual-MOSFET to disconnect on overcharge or overdischarge. The `AMS1117` produces 3.3V from the combined 5V rail. TODO: Record the `HY2120` trip thresholds and check `AMS1117` thermal/dropout margins.

For the divider, the documented values give:

$$R_2=\frac{R_1V_{out}}{V_{batt}-V_{out}}=\frac{100\,\mathrm{k\Omega}\times2.8\,\mathrm{V}}{7.4\,\mathrm{V}-2.8\,\mathrm{V}}\approx60.9\,\mathrm{k\Omega}$$

The calculated 60.9kΩ requirement conflicts with the table's `R2 ≈ 47 kΩ` and the 50kΩ result. With `R1 = 100 kΩ` and `R2 = 47 kΩ`, a 7.4V input gives approximately 2.37V, not 2.8V. TODO: Confirm divider resistor values and ADC target.

</details>

---

## Firmware

Firmware is organized from hardware drivers through locomotion and behaviour to network services. Written in C++ with Arduino via PlatformIO, it schedules telemetry updates and provides the camera stream; firmware has been bench-tested.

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

**Full firmware spec:** [Firmware classes, controllers, and telemetry](docs/firmware.md)

---

## Networking and GUI

The controller exposes status, telemetry, and camera services over HTTP and WebSocket. The local dashboard consumes the telemetry connection and displays camera, IMU, proximity, and motor data.

| Endpoint | Protocol / format | Purpose |
|---|---|---|
| `http://<controller-ip>/` | HTTP text | Connectivity check; returns `penguin --online` |
| `ws://<controller-ip>/ws` | WebSocket JSON | Telemetry packet |
| `http://<controller-ip>/stream` | HTTP MJPEG, `multipart/x-mixed-replace` | Live camera feed |

The local Next.js dashboard renders the live camera feed, Three.js IMU-driven board view, proximity data, and motor speedometer.

<details>
<summary>WebSocket telemetry schema</summary>

The `ws://<controller-ip>/ws` endpoint sends a timestamp and these fields:

| Object | Fields |
|---|---|
| `imu` | `pitch`, `roll`, `yaw`, `accX`, `accY`, `accZ`, `temp` |
| `battery` | `voltage`, `SOC`, `connected` |
| `sensL`, `sensM`, `sensR` | `proximity`, `obstacleDetected` |
| `motorL`, `motorR` | `position`, `RPM`, `running` |

</details>

---

## Mechanical

Penguin's mechanical system combines a three-layer enclosure for motors, controller, and cables with articulated wheel-and-leg assemblies. The chassis packages the sensing hardware at its front panel; mechanical integration is pending.

| Assembly | Function |
|---|---|
| Base | Structural floor/lower walls, mounting posts, access and routing openings |
| Front panel | Camera, perception sensors, and OLED mounting interfaces |
| Cover | Magnetic removable enclosure with ventilation slots |
| Hip arm | Links hip servo to articulated leg |
| Leg | Links arm joint to wheel hardware |

![Penguin chassis and limb assembly](media/images/cad/chassis/assembly.png)

**Full mechanical spec:** [Mechanical CAD parts](docs/mechanical.md)

---

## Rev 1 Improvements

Three Rev 1 errata were identified during bring-up and are tracked for Rev 2.

<details>
<summary>Rev 1 errata and Rev 2 actions</summary>

| Erratum / as-built condition | Workaround or Rev 2 action |
|---|---|
| `DRV8833` `VM` and `VINT` pins are missing GND ties. | Add the specified GND ties and verify the schematic before release. |
| Camera header is reversed. | Rev 1 workaround: extension board with B-Type FPC cable. Correct the header orientation in Rev 2. |
| Buzzer and RGB LED require a clock signal but are routed to `MCP23017` pins. | TODO: Select MCU outputs after checking the schematic. |

</details>

---

## Folder Structure

| Directory | Contents |
|---|---|
| [`companion/`](companion/) | Mapping, transport, and vision directories |
| [`controller/`](controller/) | Controller PCB design and fabrication files |
| [`dashboard/`](dashboard/) | Dashboard application |
| [`docs/`](docs/) | Hardware, firmware, and mechanical references |
| [`firmware/`](firmware/) | Controller firmware |
| [`media/`](media/) | Project images and diagrams |
| [`shield/`](shield/) | Perception shield PCB design files |

---

## Gallery

![Penguin selfie](media/images/penguin_selfie.png)

*Controller bench capture with status LEDs illuminated.*

![Penguin face](media/images/penguin_face.jpg)

*Chassis front panel with the display installed.*

---

*Jeevan Sanchez, 2026*