---
title: Schematic
tags:
- schematic
- microphone
---

# Microphone Subsystem Schematic

**EGR 304 | Team 203 | Joseph White**

**Status: Final — December 7, 2026**

## Overview

This schematic represents the final microphone detection subsystem designed for the EGR 304 automated cat-toy project at Arizona State University.

The subsystem uses a class-supplied two-wire electret condenser microphone, a Microchip MCP6004-I/P operational amplifier, an adjustable 10 kΩ potentiometer, and a Microchip PIC18F57Q43 Curiosity Nano.

The circuit was manufactured on a custom PCB, assembled, programmed, and tested during individual subsystem hardware verification.

The final subsystem successfully communicated with the team's speaker subsystem using UART1.

The schematic presented on this page represents the electrical design used to manufacture the final microphone subsystem PCB.

## Circuit Components

- **External Power Supply:** Model 0930 AC/DC wall adapter providing 9 V DC at a rated 3 A.
- **Voltage Regulator:** STMicroelectronics L7805ABV providing a nominal regulated 5 V supply.
- **Input Protection:** Replaceable 1 A fast-acting fuse.
- **Microphone:** Class-supplied two-wire electret condenser microphone.
- **Operational Amplifier:** Microchip MCP6004-I/P for microphone signal amplification and conditioning.
- **Potentiometer:** XCHC Electron 3296W-103, 10 kΩ adjustable trimmer.
- **Low-Pass Filter:** R9 and C5 for filtering the amplified microphone signal.
- **Microcontroller:** Microchip PIC18F57Q43 Curiosity Nano for ADC sampling, DAC output, and digital processing.
- **UART Interface:** Serial communication with the speaker subsystem and PuTTY debugging.
- **Debugging Components:** Pushbutton, indicator LEDs, and six test points.
- **Team Connector:** Eight-pin J3 interface for subsystem signals and communication.

The complete component list, quantities, and available manufacturer part numbers are documented in the Bill of Materials.

[Bill of Materials](../03-BOM/BOM.md)

## Power Supply Circuit

The subsystem receives power through barrel jack J1.

The external 9 V DC supply passes through a 1 A fuse before reaching the L7805ABV linear voltage regulator.

**9 V DC → J1 → F1 → L7805ABV → Regulated 5 V**

The regulated 5 V supply is intended to power the microphone bias circuit, operational amplifier, microcontroller, and indicator LEDs.

No additional 3.3 V regulator is included in the manufactured subsystem.

The external adapter's 3 A rating represents its maximum rated output current and not the actual current consumed by the microphone subsystem.

## Microphone and Amplifier Circuit

The electret condenser microphone is biased through resistor R6, which has a resistance of 2.2 kΩ.

Capacitor C4 provides AC coupling between the microphone and the amplifier.

The MCP6004 operational amplifier uses an inverting amplifier configuration.

| Component | Value | Function |
|---|---|---|
| R6 | 2.2 kΩ | Microphone bias |
| C4 | 0.1 µF | AC coupling |
| R4 | 10 kΩ | Input bias |
| R5 | 1 kΩ | Amplifier input resistor |
| R8 | 100 kΩ | Feedback resistor |
| RV1 | 10 kΩ | Adjustable amplifier reference |
| R11 | 100 Ω | Reference voltage divider |
| R12 | 100 Ω | Reference voltage divider |

The nominal inverting-stage voltage gain is:

$$
A_v=-\frac{R_8}{R_5}
$$

$$
A_v=-\frac{100000}{1000}=-100
$$

The R11 and R12 voltage divider provides a nominal 2.5 V reference.

The RV1 potentiometer adjusts the non-inverting input voltage to establish the amplifier's DC operating point.

The adjustable reference voltage allows the microphone signal to be biased within the operating range of the microcontroller ADC.

The installed capacitor values match the values specified in the final electrical schematic.

## Low-Pass Filter

The amplified microphone signal passes through a resistor-capacitor low-pass filter before reaching RA0.

| Component | Installed Value |
|---|---|
| R9 | 220 Ω |
| C5 | 0.22 µF |

The nominal cutoff frequency is:

$$
f_c=\frac{1}{2\pi RC}
$$

Substituting the component values:

$$
f_c=\frac{1}{2\pi(220)(0.22\times10^{-6})}
$$

$$
f_c\approx3288\text{ Hz}
$$

The filter attenuates higher-frequency signals before analog-to-digital conversion.

The filtered microphone signal is supplied to the RA0 ADC input for digital processing.

## Schematic

The complete final microphone subsystem schematic is displayed below.

This schematic represents the electrical design used to manufacture the custom microphone subsystem PCB.

![EGR 304 Final Microphone Subsystem Schematic](EGR304_JW_Microphone_Subsystem.png)

**Figure 1:** Final microphone subsystem schematic showing power regulation, microphone amplification, low-pass filtering, microcontroller connections, debugging components, test points, and the team communication interface.

### PDF Version

The schematic is available as a PDF for detailed viewing and printing.

[View or Download Microphone Subsystem Schematic (PDF)](EGR304_JW_Microphone_Subsystem.pdf)

### SVG Version

The vector version allows the schematic to be enlarged without losing image quality.

[View Microphone Subsystem Schematic (SVG)](EGR304_JW_Microphone_Subsystem.svg)

## Microcontroller Connections

The PIC18F57Q43 Curiosity Nano provides the analog and digital processing capabilities required by the microphone subsystem.

The following table documents the final microcontroller configuration.

| PIC Pin | Signal | Direction | Purpose |
|---|---|---|---|
| RA0 | RA0_ADC | Input | Conditioned microphone signal |
| RA1 | INT_OUT | Output | Additional digital output |
| RA2 | DAC1 | Output | Analog DAC output |
| RC6 | UART1_TX | Output | Team serial transmit |
| RC7 | UART1_RX | Input | Team serial receive |
| RD1 | BTN | Input | PCB pushbutton |
| RD2 | LED | Output | PCB red indicator LED |
| RB4 | NANO_BUTTON | Input | Onboard Nano pushbutton |
| RB7 | UART2_RX | Input | Additional configured UART receive |
| RF3 | NANO_LED | Output | Onboard Nano yellow LED |
| RF0 | UART3_TX | Output | PuTTY serial transmit |
| RF1 | UART3_RX | Input | PuTTY serial receive |

UART1 and UART3 are configured for 9600 baud, eight data bits, no parity, and one stop bit.

UART1 is used for communication with the speaker subsystem.

UART3 is used for serial debugging through PuTTY.

UART2 remains configured in MCC but is not required for the final microphone-to-speaker communication.

The onboard Nano pushbutton, LED, and USB serial interface are implemented on the Curiosity Nano development board.

RA2 is configured for DAC output in the firmware. However, the manufactured schematic does not route RA2 to J3 pin 1.

The complete MCC peripheral configuration and pin assignments are documented on the Component Selection page.

[Component Selection](../02-Component-Selection/Component-Selection.md)

## Team Connector

The subsystem uses an eight-pin connector, J3, for communication and integration with other team subsystems.

| Connector Pin | Signal | PIC Connection | Type | Purpose |
|---|---|---|---|---|
| 1 | DAC_OUT | Not routed | Analog | Intended DAC output |
| 2 | RA0_ADC | RA0 | Analog | Conditioned microphone signal |
| 3 | UART_TX | RC6 | Digital | UART1 serial transmit |
| 4 | UART_RX | RC7 | Digital | UART1 serial receive |
| 5 | INT_OUT | RA1 | Digital | Additional digital output |
| 6 | BTN | RD1 | Digital | Pushbutton signal |
| 7 | LED | RD2 | Digital | Indicator LED signal |
| 8 | GND | Common ground | Ground | Common ground reference |

The connector assignments represent the final manufactured schematic.

Although J3 pin 1 is labeled DAC_OUT, the manufactured design does not include a connection between this pin and RA2.

This does not affect the UART communication required for final team integration.

### Final Team Communication Connections

The following connections were used during successful communication with the speaker subsystem.

| Microphone Subsystem Connection | Function |
|---|---|
| J3 Pin 3 — UART_TX | Transmits calculated sound-level information |
| J3 Pin 8 — GND | Provides a common ground reference |

The microphone subsystem successfully transmitted sound-level information to Stellan's speaker subsystem during final team integration.

## Test Points

Six test points are included for circuit verification and troubleshooting.

| Test Point | Signal | Purpose |
|---|---|---|
| TP1 | +5V | Regulated supply voltage |
| TP2 | GND | Common ground |
| TP3 | Vref | Nominal 2.5 V reference |
| TP4 | V1 | Amplified microphone signal |
| TP5 | ADC_IN | Filtered ADC input signal |
| TP6 | VIN | External input voltage |

The pre-amplified microphone signal can be measured at MK1 pin 1.

The amplified microphone signal can be measured at TP4, and the ADC input signal can be measured at TP5.

The test points provide access to important circuit signals without requiring direct probing of the integrated circuit pins.

These test points support power verification, analog signal measurements, and troubleshooting of the microphone signal-conditioning circuit.

## Debugging Circuit

The PCB includes a momentary pushbutton and red indicator LED.

The pushbutton is connected to RD1 and operates as an active-low digital input.

The red LED is connected to RD2 and operates as an active-high digital output.

The final firmware illuminates the red LED when the PCB pushbutton is pressed.

The onboard Curiosity Nano pushbutton and yellow LED operate independently of the PCB debugging circuit.

These components provide a visual method of verifying microcontroller GPIO operation.

## Hardware Verification

The microphone subsystem was manufactured, assembled, programmed, and tested.

Individual subsystem hardware verification was demonstrated to the instructor on November 25, 2026.

The final firmware performs the following functions:

- Reads the conditioned microphone signal using the 12-bit ADC on RA0.
- Converts the 12-bit ADC reading into an 8-bit DAC value.
- Provides analog DAC output on RA2.
- Collects 2,000 ADC samples.
- Determines the minimum and maximum ADC readings.
- Calculates the peak-to-peak microphone signal amplitude.
- Converts the calculated amplitude into a sound level between 1 and 100.
- Transmits the sound level through UART1.
- Provides serial debugging information through UART3 and PuTTY.
- Controls the PCB red LED using the PCB pushbutton.
- Controls the Nano yellow LED using the Nano pushbutton.

### Sound-Level Calculation

The microphone signal amplitude is calculated using the difference between the maximum and minimum ADC readings.

$$
A_{pp}=ADC_{max}-ADC_{min}
$$

The calculated peak-to-peak amplitude is converted into a sound level between 1 and 100.

This allows the speaker subsystem to receive a simplified representation of the detected sound level rather than continuously receiving raw ADC samples.

### Final Team Integration

The microphone subsystem was successfully connected to Stellan's speaker subsystem.

The final UART communication settings are:

| Parameter | Configuration |
|---|---|
| Peripheral | UART1 |
| Baud rate | 9600 |
| Data bits | 8 |
| Parity | None |
| Stop bits | 1 |
| Transmit pin | RC6 |
| Receive pin | RC7 |
| Connector | J3 |
| Transmit connection | J3 pin 3 |
| Ground connection | J3 pin 8 |

The speaker subsystem successfully received the calculated sound-level information from the microphone subsystem.

The manufactured circuit and final firmware supported the microphone-to-speaker communication required by the team's interactive cat-toy project.

[View Microcontroller Code](../07-Microcontroller-Code/microcontroller-code.md)

## Resources

The following files document the final microphone subsystem electrical design.

### Schematic PNG

[Download Schematic Image (PNG)](EGR304_JW_Microphone_Subsystem.png)

### Schematic PDF

[Download Schematic (PDF)](EGR304_JW_Microphone_Subsystem.pdf)

### Schematic SVG

[View Schematic (SVG)](EGR304_JW_Microphone_Subsystem.svg)

### KiCad Project Files

[Download KiCad Project (ZIP)](EGR304_JW_Microphone_Subsystem.zip)

The KiCad project files provide the editable electrical design used for the microphone subsystem.

## Design Status

**Individual Hardware Verification Complete**

**Final Team Communication Complete**

The microphone subsystem has completed electrical design, PCB manufacturing, component assembly, firmware development, individual hardware verification, and successful team integration.

The schematic presented on this page represents the design used to manufacture the final PCB.

The installed capacitor values match the specified schematic values.

The final manufactured subsystem successfully provided the sound detection, analog signal conditioning, digital processing, and UART communication required by the team project.

## Related Documentation

- [Block Diagram](../01-Block-Diagram/Block-Diagram.md)
- [Component Selection](../02-Component-Selection/Component-Selection.md)
- [Bill of Materials](../03-BOM/BOM.md)
- [Power Budget](../05-Power-Budget/Power-Budget.md)
- [PCB Design](../06-PCB-Design/pcb-design.md)
- [Microcontroller Code](../07-Microcontroller-Code/microcontroller-code.md)
