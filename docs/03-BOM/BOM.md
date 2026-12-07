---
title: Bill of Materials
tags:
- BOM
- microphone
- hardware
---

# Bill of Materials — Microphone Subsystem

**EGR 304 | Team 203 | Joseph White**

**Status: Final — December 7, 2026**

## Overview

This bill of materials (BOM) documents the components used in the final manufactured and assembled microphone detection subsystem.

The subsystem uses a two-wire electret condenser microphone, a Microchip MCP6004-I/P operational amplifier for analog signal conditioning, a PIC18F57Q43 Curiosity Nano development board, and an STMicroelectronics L7805ABV voltage regulator.

Power is supplied by an external model 0930 AC/DC wall adapter rated at 9 V DC and 3 A.

Component quantities represent the requirements for one subsystem assembly. Additional components identified for replacement and prototyping are listed separately in the purchasing section.

The final component selections support sound detection, analog signal conditioning, microcontroller processing, and UART communication with the team's speaker subsystem.

## Bill of Materials

| Description | Qty | Reference | Manufacturer / Part Number | Unit Cost | Availability |
|---|---:|---|---|---:|---|
| Capacitor, 0.33 µF, 25 V | 1 | C1 | Unidentified | N/A | Owned |
| Capacitor, 0.1 µF, 25 V | 5 | C2, C3, C4, C6, C7 | Unidentified | N/A | Owned |
| Capacitor, 0.22 µF, 25 V | 1 | C5 | Unidentified | N/A | Owned |
| Green LED | 1 | D2 | Generic | N/A | Owned |
| Red LED | 1 | D3 | Generic | N/A | Owned |
| Fuse, 1 A, 5 × 20 mm, fast-acting | 1 | F1 | Littelfuse 0217001.MXP | $0.61 | Selected |
| Fuse mounting clips | 2 | F1 mounting hardware | Bel Fuse FC-203 BRIGHT TIN | $0.15 | Selected |
| DC barrel jack | 1 | J1 | Generic | N/A | Owned |
| 8-pin connector | 1 | J3 | 2.54 mm header | N/A | Owned |
| Solder jumpers | 2 | JP1, JP2 | PCB solder jumpers | N/A | PCB |
| Two-wire electret condenser microphone | 1 | MK1 | Manufacturer and model unidentified | N/A | Owned |
| Resistor, 1 kΩ, ¼ W | 3 | R1, R5, R7 | Generic | N/A | Owned |
| Resistor, 10 kΩ, ¼ W | 5 | R3, R4, R13–R15 | Generic | N/A | Owned |
| Resistor, 2.2 kΩ, ¼ W | 1 | R6 | Generic | N/A | Owned |
| Resistor, 100 kΩ, ¼ W | 1 | R8 | Generic | N/A | Owned |
| Resistor, 220 Ω, ¼ W | 1 | R9 | Generic | N/A | Owned |
| Resistor, 330 Ω, ¼ W | 1 | R10 | Generic | N/A | Owned |
| Resistor, 100 Ω, ¼ W | 2 | R11, R12 | Generic | N/A | Owned |
| Trimmer potentiometer, 10 kΩ | 1 | RV1 | XCHC Electron 3296W-103 | N/A | Owned |
| Momentary pushbutton | 1 | SW1 | Generic | N/A | Owned |
| Test points | 6 | TP1–TP6 | PCB test points | N/A | PCB |
| 5 V linear voltage regulator | 1 | U1 | STMicroelectronics L7805ABV | N/A | Owned |
| PIC18F57Q43 Curiosity Nano | 1 | U2 | Microchip PIC18F57Q43 Curiosity Nano | N/A | Owned |
| Quad operational amplifier, DIP-14 | 1 | U3 | Microchip MCP6004-I/P | N/A | Owned |
| External AC/DC wall adapter, 9 V / 3 A | 1 | External | Model 0930, unbranded | N/A | Owned |
| Custom printed circuit board | 1 | PCB | FR-4, two-layer PCB | N/A | Manufactured |

**Note:** N/A indicates that a component was already available or is implemented directly on the PCB. It does not indicate that the component has no monetary value.

The capacitor values installed on the final assembled PCB match the values specified in the final electrical schematic.

The listed component quantities represent one microphone subsystem assembly.

---

## Major Component Specifications

### Microphone

The implemented microphone is a two-wire electret condenser microphone.

The microphone converts acoustic signals into electrical signals for processing by the MCP6004 operational amplifier.

| Characteristic | Specification |
|---|---|
| Reference | MK1 |
| Type | Electret condenser |
| Output | Analog |
| Connections | Two-wire |
| Manufacturer | Unidentified |
| Part number | Unidentified |
| Bias supply | 5 V rail through R6 |
| Bias resistor | 2.2 kΩ |

The microphone was already available and was selected instead of the original MEMS microphone candidates.

The implemented microphone circuit does not require a separate 3.3 V regulator.

The microphone provides the sound-detection capability required by the team's interactive cat-toy project.

### Operational Amplifier

| Characteristic | Specification |
|---|---|
| Reference | U3 |
| Manufacturer | Microchip Technology |
| Part number | MCP6004-I/P |
| Type | Quad operational amplifier |
| Package | DIP-14 |
| Operating supply | 5 V |
| Gain-bandwidth product | 1 MHz |
| Input/output | Rail-to-rail |

The MCP6004 amplifies the microphone signal before it reaches the low-pass filter and microcontroller ADC.

The operational amplifier is used with a 1 kΩ input resistor and a 100 kΩ feedback resistor, providing a nominal inverting-stage voltage gain of -100.

The amplified signal passes through the low-pass filter formed by R9 and C5 before reaching RA0 on the microcontroller.

[Microchip MCP6004 Product Information](https://www.microchip.com/en-us/product/MCP6004)

### Voltage Regulator

| Characteristic | Specification |
|---|---|
| Reference | U1 |
| Manufacturer | STMicroelectronics |
| Part number | L7805ABV |
| Type | Linear voltage regulator |
| Package | TO-220 |
| Nominal input voltage | 9 V DC |
| Output voltage | 5 V DC |
| Rated output current | Up to 1.5 A, subject to thermal limitations |

The L7805ABV provides the nominal regulated 5 V supply for the microphone bias circuit, operational amplifier, microcontroller, and indicator LEDs.

[STMicroelectronics L78 Series Datasheet](https://www.st.com/resource/en/datasheet/l78.pdf)

### External Power Supply

| Characteristic | Specification |
|---|---|
| Manufacturer | Unbranded |
| Model | 0930 |
| Type | AC/DC wall adapter |
| AC input | 100–240 VAC |
| Input frequency | 50/60 Hz |
| DC output | 9 V |
| Rated output current | 3 A |
| Rated output power | 27 W |
| Connector polarity | Center positive |

The external power supply connects to the subsystem through barrel jack J1.

The power architecture is:

**9 V DC Wall Adapter → J1 → 1 A Fuse → L7805ABV → Regulated 5 V Supply**

The adapter's 3 A rating represents its available output current, not the actual current consumed by the subsystem.

### Microcontroller

| Characteristic | Specification |
|---|---|
| Reference | U2 |
| Manufacturer | Microchip Technology |
| Part number | PIC18F57Q43 |
| Development board | Curiosity Nano |
| Configured clock | 64 MHz |
| ADC resolution | 12-bit |
| DAC resolution | 8-bit |
| Communication | UART |
| Programming | USB onboard debugger |

The microcontroller processes the conditioned microphone signal and calculates a sound level between 1 and 100.

The calculated sound level is transmitted to the speaker subsystem using UART1.

UART3 provides serial debugging through PuTTY.

[Microchip PIC18F57Q43 Product Information](https://www.microchip.com/en-us/product/PIC18F57Q43)

### Microcontroller Pin Assignments

| Signal | PIC Pin | Function |
|---|---|---|
| RA0_ADC | RA0 | Analog microphone input |
| DAC_OUT (intended) | RA2 | Configured analog DAC output; not routed to J3 |
| INT_OUT | RA1 | Additional digital output |
| UART_TX | RC6 | UART1 team transmit |
| UART_RX | RC7 | UART1 team receive |
| BTN | RD1 | PCB pushbutton input |
| LED | RD2 | PCB red LED output |
| NANO_BUTTON | RB4 | Nano pushbutton |
| UART2_RX | RB7 | Additional configured UART receive |
| NANO_LED | RF3 | Nano yellow LED |
| UART3_TX | RF0 | PuTTY serial transmit |
| UART3_RX | RF1 | PuTTY serial receive |
| GND | GND | Common ground |

The microcontroller configuration supports microphone signal acquisition, DAC conversion, serial communication, and independent operation of the PCB and Nano pushbuttons and LEDs.

DAC1 is configured to output through RA2. However, the manufactured PCB does not contain an electrical connection between RA2 and J3 pin 1.

UART2 is configured in MCC but is not required for the final microphone-to-speaker communication.

The complete MCC configuration is documented on the Component Selection page.

[Component Selection](../02-Component-Selection/Component-Selection.md)

### Potentiometer

The XCHC Electron 3296W-103 is a 10 kΩ multiturn trimmer potentiometer.

The potentiometer provides an adjustable reference voltage for the MCP6004 non-inverting input, allowing adjustment of the amplifier's DC operating point.

Connections:

- Pin 1: +5 V
- Pin 2: MCP6004 non-inverting input
- Pin 3: GND

KiCad footprint:

`Potentiometer_THT:Potentiometer_Bourns_3296W_Vertical`

### Fuse and Fuse Holder

A replaceable 1 A fast-acting fuse provides input power protection.

| Component | Manufacturer | Part Number |
|---|---|---|
| Fuse | Littelfuse | 0217001.MXP |
| Fuse mounting clips | Bel Fuse | FC-203 BRIGHT TIN |

Fuse dimensions: 5 × 20 mm.

Two mounting clips are required for each fuse.

KiCad footprint:

`Fuse:Fuseholder_Clip-5x20mm_Bel_FC-203-22_Lateral_P17.80x5.00mm_D1.17mm_Horizontal`

### Team Interface Connector

Connector J3 is an eight-pin, 2.54 mm header intended to provide access to the microphone subsystem's analog signals, digital signals, UART communication, and common ground.

The following table documents the intended connector assignments and the connections implemented on the manufactured PCB.

| J3 Pin | Signal Label | Intended PIC Connection | Function | Manufactured PCB Connection |
|---|---|---|---|---|
| 1 | DAC_OUT | RA2 | Analog DAC output | Not connected to RA2 |
| 2 | RA0_ADC | RA0 | Conditioned microphone signal | Connected |
| 3 | UART_TX | RC6 | UART1 transmit | Connected |
| 4 | UART_RX | RC7 | UART1 receive | Connected |
| 5 | INT_OUT | RA1 | Additional digital output | Connected |
| 6 | BTN | RD1 | PCB pushbutton signal | Connected |
| 7 | LED | RD2 | PCB red LED signal | Connected |
| 8 | GND | Common ground | Ground reference | Connected |

J3 pin 1 is labeled DAC_OUT in the electrical schematic. However, RA2 is not electrically connected to this connector pin on the manufactured PCB.

The remaining seven connector pins are connected to their designated signals according to the manufactured schematic.

The final team communication uses J3 pin 3 for UART transmission and J3 pin 8 for the common ground connection.

The missing DAC connection does not affect the required UART-based team communication.

Completing the RA2 connection to J3 pin 1 is documented as a proposed Hardware V2.0 improvement.

[Hardware V2.0 Recommendations](../08-Hardware-V2/hardware-v2.md)

---

## PCB Specifications

| Characteristic | Specification |
|---|---|
| Board material | FR-4 |
| Copper layers | 2 |
| Board thickness | 1.6 mm |
| Copper weight | 1 oz |
| Solder mask | Green |
| Design software | KiCad |
| Assembly method | Manual soldering |

The custom PCB contains the microphone signal-conditioning circuit, power regulation circuit, microcontroller connections, debug components, test points, and eight-pin team connector.

The PCB was manufactured and manually populated with the components documented in this bill of materials.

The assembled PCB was programmed and tested before final team integration.

[PCB Design](../06-PCB-Design/pcb-design.md)

---

## Original Purchasing Requirements

The following components were identified for purchase during the original hardware ordering phase.

| Description | Manufacturer | Part Number | Quantity | Unit Cost | Extended Cost |
|---|---|---|---:|---:|---:|
| 1 A fast-acting fuse, 5 × 20 mm | Littelfuse | 0217001.MXP | 3 | $0.61 | $1.83 |
| Fuse mounting clips | Bel Fuse | FC-203 BRIGHT TIN | 4 | $0.15 | $0.60 |
| **Total** | | | | | **$2.43** |

### Purchase Quantity Explanation

**Fuses:**

- One fuse required for subsystem assembly.
- Two additional replacement fuses.
- Three fuses total.

**Fuse mounting clips:**

- Two clips required for subsystem assembly.
- Two additional spare clips.
- Four clips total.

The original estimated purchase cost was **$2.43**, excluding shipping and applicable taxes.

Prices were recorded from DigiKey listings on October 30, 2026.

This amount represents the original component purchase requirement, not the total replacement value of the assembled subsystem.

Most components were already available, reducing the number of additional components required for the project.

The complete replacement cost of the subsystem was not calculated because purchase prices were unavailable for several existing components.

---

## Hardware Verification

The microphone subsystem PCB was manufactured, assembled, programmed, and tested.

Hardware verification included the microphone signal-conditioning circuit and microcontroller functionality.

The final firmware supports:

- Microphone ADC acquisition on RA0.
- Conversion of 12-bit ADC data to an 8-bit DAC value.
- Updating the DAC1 peripheral configured for RA2.
- Collection of 2,000 ADC samples.
- Calculation of minimum and maximum ADC values.
- Calculation of peak-to-peak signal amplitude.
- Conversion of signal amplitude into a sound level between 1 and 100.
- UART1 communication with the speaker subsystem.
- UART3 serial debugging through PuTTY.
- PCB pushbutton and red LED operation.
- Nano pushbutton and yellow LED operation.

The DAC peripheral remains configured in the firmware, but the analog DAC signal is not routed to J3 pin 1 on the manufactured PCB.

Individual subsystem hardware verification was demonstrated to the instructor on November 25, 2026.

### Final Team Integration

The microphone subsystem was successfully connected to Stellan's speaker subsystem during final team integration.

The microphone subsystem transmits the calculated sound level using UART1.

The UART communication settings are:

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
| Transmitted sound-level range | 1–100 |

The speaker subsystem successfully received the sound-level information transmitted by the microphone subsystem.

The final hardware and firmware supported the required microphone-to-speaker communication for the team's interactive cat-toy project.

The DAC connection was not required for successful final team integration.

[Microcontroller Code](../07-Microcontroller-Code/microcontroller-code.md)

---

## Design Status

**Individual Hardware Verification Complete**

**Final Team Communication Complete**

The subsystem progressed from component selection and preliminary design to PCB manufacturing, assembly, firmware development, hardware verification, and successful team integration.

The final assembled PCB uses the capacitor values specified in the electrical schematic.

The components documented in this bill of materials support the required sound detection, signal conditioning, power regulation, microcontroller processing, and team communication functions.

The exact manufacturer and model of the existing electret microphone remain unidentified.

The missing connection between RA2 and J3 pin 1 is documented as a limitation of the original manufactured design and a proposed improvement for Hardware V2.0.

The final bill of materials documents the implemented microphone subsystem rather than the original preliminary component selections.

---

## Related Documentation

- [Block Diagram](../01-Block-Diagram/Block-Diagram.md)
- [Component Selection](../02-Component-Selection/Component-Selection.md)
- [Electrical Schematic](../04-Schematic/schematic.md)
- [Power Budget](../05-Power-Budget/Power-Budget.md)
- [PCB Design](../06-PCB-Design/pcb-design.md)
- [Microcontroller Code](../07-Microcontroller-Code/microcontroller-code.md)
- [Hardware V2.0](../08-Hardware-V2/hardware-v2.md)
- [Resources](../09-Resources/resources.md)
