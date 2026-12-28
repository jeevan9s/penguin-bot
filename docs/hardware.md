# Controller and Perception Hardware

All electronics were designed in KiCad. The controller schematic and board files are in `controller/`; the perception shield is in `shield/`. For an interactive schematic view, use [KiCanvas](https://kicanvas.org/).

## Controller PCB

### Power Entry

![Power entry circuit](../media/images/circuits/pwr/power_entry.png)

The 7.4V battery power enters through a Molex Micro-Fit (3mm pitch) header. A 12V 7A fuse provides over-current protection; the PTC resettable fuse was selected for durability.

The positive battery line is protected from voltage spikes with a transient-voltage-suppression (TVS) diode in parallel:

| Parameter | Value |
|---|---:|
| Standoff | 9V |
| Breakdown | 10V |
| Clamp | 15.4V |

Reverse-polarity protection uses a P-channel MOSFET for lossless efficiency and lower voltage drop than a standard diode. A Zener diode and resistor protect the MOSFET gate-to-source voltage.

A 100 µF electrolytic capacitor, ferrite bead, and 0.1 µF high-frequency capacitor form a third-order low-pass π-filter to smooth voltage spikes and reduce EMI. The ferrite bead was selected primarily for saturation current and DCR.

The approximate current draw with safety margin is:

$$I_{\mathrm{net}} = 5\,\mathrm{A}$$

$$I_{\mathrm{sat}} = 1.5 I_{\mathrm{net}} \approx 10\,\mathrm{A}$$

Ferrite DCR is 10 Ω. Heat dissipation is minimized with:

$$P_{\mathrm{heat}} = DCR \times I_{\mathrm{sat}} \approx 0.25\,\mathrm{W}$$

### Battery Management System

![BMS circuit](../media/images/circuits/pwr/bms.png)

The BMS uses the negative battery terminal and features a `HY2120` protection IC with a dual-MOSFET to form the system ground.

The IC uses the battery balance tap (`VC`, nominally 3.7V) to monitor Cell 1 and the main positive terminal (`VDD`, nominally 7.4V) to monitor Cell 2. It independently tracks each cell voltage and triggers the dual-MOSFET to cut off power if either cell suffers overcharge or overdischarge.

### TPS5405DR Buck Converter

![Buck converter circuit](../media/images/circuits/pwr/buck.png)

The controller uses a cascade regulation system starting with the `TPS5405DR` buck converter. The input is `VBATT` after protection and filtering; the output is 5V.

The `Rosc` value determines the switching frequency:

$$R_{\mathrm{OSC}}(\mathrm{k}\Omega) = 21.82 \cdot f_{\mathrm{SW}}^{-1.167}$$

A `100 kΩ` resistor produces an approximately `271 kHz` switching frequency.

For the soft-start capacitor `Css`, a `10 nF` value produces a 5 ms soft-start time:

$$C_{SS} = \frac{t_{SS} I_{SS}}{V_{REF}}$$

$$C_{SS} = \frac{(5\,\mathrm{ms})(2\,\mathrm{\mu A})}{0.8\,\mathrm{V}} = 12.5\,\mathrm{nF} \approx 10\,\mathrm{nF}$$

Inductor value:

$$L=\frac{V_{out}(V_{in}-V_{out})}{V_{in}f_{sw}\Delta I_L}$$

Using 8.4V input, 5V output, 525 kHz switching frequency, and 0.3A ripple current:

$$L=\frac{(5\,\mathrm{V})(8.4\,\mathrm{V}-5\,\mathrm{V})}{(8.4\,\mathrm{V})(525\,\mathrm{kHz})(0.3\,\mathrm{A})}\approx10\,\mathrm{\mu H}$$

The Schottky diode is rated for the 2A output current and 8.4V.

Values above are based on the [TPS5405DR datasheet](https://www.ti.com/lit/gpn/tps5405).

### 5V LM66100 OR-ing

![OR-ing circuit](../media/images/circuits/pwr/oring.png)

The 5V rails from USB and the buck converter are combined with dual `LM66100` ideal-diode controllers to prevent backfeeding before the second regulation stage.

Both controller outputs are tied together to form the shared 5V rail. The `CE` pins are tied to the output rail, ensuring both controllers are enabled only after the rail is present.

### AMS1117 3.3V LDO

![LDO circuit](../media/images/circuits/pwr/ldo.png)

The second voltage-regulation stage uses an `AMS1117` low-dropout regulator fed by the combined 5V rail. It produces the controller logic voltage, `3V3`.

### Controlled Motor Power

![CMOS motor-power circuit](../media/images/circuits/pwr/cmos.png)

Power for the N20 and servo motors is controlled with a complementary-MOSFET (CMOS) setup driven by a digital HIGH from the S3.

- With the control signal low or floating, the N-channel MOSFET remains off and a pull-up resistor holds the P-channel gate at supply voltage, disabling the P-channel MOSFET and disconnecting the load rail.
- With the control signal high, the N-channel MOSFET turns on and pulls the P-channel gate low, providing sufficient gate-to-source voltage to enable conduction and connect the supply to the load.

The controlled line, `VMOT = 7.4V`, supplies the `DRV8833` and is converted by a local buck converter to `VSERVO = 5V`.

### Voltage Sensing

A resistor-divider produces a signal for the S3 internal ADC:

- $R_1 = 100\,\mathrm{k\Omega}$
- $V_{batt} = 7.4\,\mathrm{V}$
- $V_{out} = 2.8\,\mathrm{V}$

$$R_2 = \frac{R_1 V_{out}}{V_{batt}-V_{out}}$$

$$R_2 = \frac{100\,000 \times 2.8}{7.4-2.8}=50\,\mathrm{k\Omega}\approx47\,\mathrm{k\Omega}$$

## Microcontroller and I/O

The controller uses an `ESP32-S3-WROOM-1U-N16` microcontroller. The U package and N16 memory part provide layout flexibility and 16MB flash capacity. A `MCP23017` GPIO expander accommodates the required digital I/O over I2C. The ESP32-S3 breakout includes USB differential routing.

![ESP32-S3 digital I/O](../media/images/circuits/mcu/s3.png)

### BOOT and RESET

![BOOT and RESET toggles](../media/images/circuits/mcu/s3_toggles.png)

The S3 has onboard BOOT and RESET controls.

**BOOT** determines whether the chip runs existing flash code or waits for firmware download:

- ESP32 samples BOOT (`GPIO0`) during reset.
- Active-low: pulling GPIO0 to GND during reset enters UART bootloader mode.
- A momentary push-button to GND and a `10 kΩ` pull-up define normal operation.

| BOOT0 level | Boot mode |
|---|---|
| HIGH | Programming mode |
| LOW | Memory mode |

**RESET** controls the ESP32 Enable (`EN`) pin:

- Active-low: GND turns off the chip; release restarts it.
- The circuit uses a momentary push-button, a pull-up resistor to keep the chip enabled, and a `1 µF` capacitor to filter button noise.

## Motor and Peripheral Interfaces

### Motors

The `N20` wheel-hub motors are driven by a `DRV8833`. Encoder signals route to S3 digital pins. Motors connect through 6-pin Molex Nano-Fit 2.50mm-pitch headers with decoupling across motor terminals and the encoder power supply.

![Motor input circuit](../media/images/circuits/motors/mtr_in.png)

The DS3218 20kg servo hip motors are driven by PWM signals from the S3 and connect through a 4-pin Molex Nano-Fit header. The connector has supply decoupling and series resistors on signal lines for signal integrity and noise reduction.

![Servo input circuit](../media/images/circuits/motors/servo_in.png)

### OV2640 Camera

The controller interfaces with an `OV2640` camera through an FPC connector. The camera is configured in 8-bit mode using adjacent S3 digital pins.

![Camera interface](../media/images/circuits/periphs/cam.png)

Power is divided into three rails:

| Rail | Voltage | Implementation |
|---|---:|---|
| `DVDD` | 1.2V | Fixed-output `LP5907MFX` LDO with local decoupling |
| `AVDD` | 2.8V | Fixed-output `LP5907MFX` LDO with local decoupling |
| `DOVDD` | 3.3V | Fixed-output `LP5907MFX` LDO with local decoupling |

Series low-resistance resistors are added to PCLK and XCLK for signal integrity and EMI reduction. S3 pins, not expander pins, carry camera data pins `D2-D9`, `HREF`, and `VSYNC`.

### ToF Sensors

Three `VL53L0X` Time-of-Flight sensors provide ranging for obstacle detection and potential SLAM. They share an I2C bus and connect through a 7-pin Molex Nano-Fit header carrying sensor power, I2C clock/data, and shutdown `XSHUT` pins.

![ToF sensor interface](../media/images/circuits/periphs/sens.png)

Local decoupling capacitors and shutdown pull-ups are placed at the sensors.

### Additional I2C and Indicators

| Group | Components |
|---|---|
| I2C devices | LSM6DSL IMU, mini OLED, OV2640 camera |
| Indicators | RGB LED, passive indication LEDs, passive buzzer |

## Perception Shield PCB

All shield connectors have local electrostatic-discharge protection, in contrast to the first controller revision. Sensors have local decoupling capacitors, and sensing hardware runs over I2C.

| BOM item | Function |
|---|---|
| Molex Nano-Fit 7-pin SMD-V | Link to controller |
| Standard 4-pin header SMD-V | I2C display connection |
| `TPDXE001` ESD protection TVS array | ESD protection |
| `VL53L0CXV` ToF sensor | Distance sensing |
| `VEML6030` light sensor | Digital ambient-light sensing |
| `AHT20` temperature/humidity monitor | Environmental sensing |
