---
title: PCB Design
tags:
- PCB
- microphone
- KiCad
---

# PCB Design — Microphone Subsystem

**EGR 304 | Team 203 | Joseph White**

**Updated: December 7, 2026**

## Overview

This page documents the final printed circuit board (PCB) designed, manufactured, assembled, and tested for the microphone subsystem developed as part of the EGR 304 Embedded Systems automated cat-toy project.

The PCB was designed using KiCad and consists of two copper layers.

The design includes the power regulation circuit, microphone signal-conditioning circuit, microcontroller connections, debugging components, test points, and team communication interface.

The manufactured PCB successfully completed individual hardware verification and communicated with the speaker subsystem during final team integration.

---

## PCB Layout

The following images show the top and bottom copper layers of the PCB design used for manufacturing.

### Top Copper Layer

![Top PCB Layout](EGR304_JW_PCB_Top.png)

**Figure 1:** Top copper layer showing routed electrical connections, component pads, and copper features.

### Bottom Copper Layer

![Bottom PCB Layout](EGR304_JW_PCB_Bottom.png)

**Figure 2:** Bottom copper layer showing additional routed electrical connections and copper features.

---

## PCB Specifications

| Specification | Description |
|---|---|
| Project | Microphone Subsystem |
| Course | EGR 304 – Embedded Systems |
| Designer | Joseph White |
| Team | 203 |
| PCB Design Software | KiCad |
| Board Material | FR-4 |
| Copper Layers | 2 |
| Board Thickness | 1.6 mm |
| Copper Thickness | 1 oz |
| Soldermask Color | Green |
| Manufacturing Quantity | 5 |
| Assembly Method | Manual soldering |
| External Power Supply | 9 V DC |
| Nominal Regulated Supply | 5 V DC |
| Microcontroller | PIC18F57Q43 Curiosity Nano |
| Team Interface | 8-pin connector |
| Component Pads | 153 |
| Vias | 7 |
| Track Segments | 189 |
| Nets | 71 |
| Unrouted Connections | 0 |

---

## PCB Circuit Sections

The PCB contains four primary functional circuit sections.

### Power Regulation

- DC barrel jack input.
- Replaceable 1 A fast-acting fuse.
- STMicroelectronics L7805ABV voltage regulator.
- Input and output bypass capacitors.
- Green power indicator LED.

The power regulation circuit converts the external 9 V DC input into a nominal regulated 5 V supply for the microphone subsystem.

### Microphone Signal Conditioning

- Two-wire electret condenser microphone.
- Microchip MCP6004-I/P operational amplifier.
- Adjustable 10 kΩ potentiometer.
- Reference voltage divider.
- AC coupling capacitor.
- RC low-pass filter.

The microphone signal-conditioning circuit amplifies and filters the microphone signal before supplying it to the microcontroller ADC input.

The adjustable potentiometer allows the amplifier's DC operating point to be adjusted during hardware testing.

### Microcontroller

- Microchip PIC18F57Q43 Curiosity Nano.
- RA0 microphone ADC input.
- RA2 configured for DAC output.
- Digital input and output connections.
- UART1 team communication.
- UART3 PuTTY debugging.

The microcontroller processes the conditioned microphone signal and calculates a sound level between 1 and 100 for transmission to the speaker subsystem.

RA2 is configured for DAC operation in the firmware. Although J3 pin 1 is labeled DAC_OUT, the manufactured schematic does not show a connection between RA2 and J3 pin 1. This connection was not required for successful UART communication with the speaker subsystem.

### Debugging and Testing

- Momentary pushbutton.
- Red indicator LED.
- Six test points.
- Eight-pin team connector.
- PCB jumpers.

These components provide access to important circuit signals and allow individual hardware functions to be verified during development.

---

## Manufactured PCB

The following photographs show the actual manufactured microphone subsystem PCB before component installation.

### Bare PCB — Front

![Bare PCB Front](PCB_Bare_Front.webp)

**Figure 3:** Front side of the manufactured PCB before assembly, showing component footprints, reference designators, plated through-holes, copper routing, and test point locations.

### Bare PCB — Back

![Bare PCB Back](PCB_Bare_Back.webp)

**Figure 4:** Back side of the manufactured PCB before assembly, showing copper routing, plated through-holes, and the green soldermask.

The manufactured PCB was produced using the electrical schematic and PCB layout developed in KiCad.

---

## PCB Assembly

The microphone subsystem PCB was manually assembled using the selected through-hole components, connectors, and microcontroller development board.

The assembled subsystem includes the regulated power supply, microphone amplifier circuit, adjustable potentiometer, pushbutton, indicator LEDs, test points, and communication connections.

### Assembled PCB — Front

![Assembled PCB Front](PCB_Assembled_Front.webp)

**Figure 5:** Front side of the completed microphone subsystem PCB showing the installed electronic components, external microphone, PIC18F57Q43 Curiosity Nano, and team communication connector.

### Assembled PCB — Back

![Assembled PCB Back](PCB_Assembled_Back.webp)

**Figure 6:** Back side of the completed microphone subsystem PCB showing the manually soldered component connections and copper routing.

### Assembly and Troubleshooting

During hardware troubleshooting, incorrectly installed capacitors were identified and corrected.

The installed capacitor values match the values specified in the final electrical schematic.

The adjustable potentiometer was included to allow adjustment of the microphone amplifier operating point.

The subsystem was subsequently demonstrated to the instructor during individual hardware verification.

The completed PCB was also used during final team communication and subsystem integration.

---

## Design Verification

### KiCad Design Rules Check

The PCB design was checked using KiCad's Design Rules Checker (DRC).

![Final PCB Design Rules Check](Screenshot%202026-12-07%20104011.png)

**Figure 7:** KiCad Design Rules Checker results showing zero errors, zero design rule violations, zero unconnected items, and four schematic parity warnings.

| Verification Parameter | Result |
|---|---:|
| Design Rule Violations | 0 |
| Errors | 0 |
| Unconnected Items | 0 |
| Schematic Parity Warnings | 4 |
| Ignored Tests | 5 |
| Unrouted Connections | 0 |

The DRC reported no errors or unconnected items under the enabled design checks.

Four schematic parity warnings and five ignored tests were reported.

The manufactured design is retained without modification to accurately document the hardware used during subsystem verification and final team integration.

### Manufacturing Verification

The Gerber and drill files were generated from the KiCad PCB design and uploaded to the JLCDFM online manufacturing analysis tool.

The manufacturing analysis reported zero Danger findings.

The PCB was subsequently manufactured, assembled, programmed, and tested.

The completed PCB supported successful individual hardware verification and final team communication.

---

## PCB Design Files

The following files contain the PCB layout documentation, editable KiCad project, and manufacturing files.

### PCB Layout PDF

The PDF contains the top and bottom copper layer layouts for detailed viewing and printing.

[Download Top and Bottom PCB Layout (PDF)](Team203_PCB_top%20and%20bottom.pdf)

### KiCad Project Files

The KiCad project archive contains the electrical schematic, PCB layout, project configuration files, and custom footprint libraries.

[Download Complete KiCad Project (ZIP)](EGR304_JW_Team203_KiCad.zip)

### Gerber Manufacturing Files

The Gerber archive contains the manufacturing files required for PCB fabrication, including:

- Top copper layer.
- Bottom copper layer.
- Board outline.
- Top and bottom soldermask layers.
- Silkscreen layers.
- Drill files.

[Download Gerber Manufacturing Files (ZIP)](EGR304_JW_Team203%20%282%29.zip)

---

## Hardware Verification

Individual subsystem hardware verification was demonstrated to the instructor on November 25, 2026.

The microcontroller firmware was developed using MPLAB X IDE, XC8, and MPLAB Code Configurator (MCC).

The final firmware provides:

- Microphone signal acquisition through the 12-bit ADC.
- Conversion of ADC readings into 8-bit DAC values.
- Collection of 2,000 ADC samples.
- Minimum and maximum ADC value detection.
- Peak-to-peak microphone signal amplitude calculation.
- Conversion of microphone amplitude into a sound level between 1 and 100.
- UART1 transmission to the speaker subsystem.
- UART3 serial debugging through PuTTY.
- PCB pushbutton and red LED control.
- Curiosity Nano pushbutton and yellow LED control.

The peak-to-peak microphone signal amplitude is calculated using:

$$
A_{pp}=ADC_{max}-ADC_{min}
$$

The calculated amplitude is converted into a sound level that can be interpreted by the speaker subsystem.

The final firmware is documented on the Microcontroller Code page.

[View Microcontroller Code](../07-Microcontroller-Code/microcontroller-code.md)

---

## Final Team Integration

The microphone subsystem was successfully connected to Stellan's speaker subsystem.

Communication was implemented using UART1.

| Communication Parameter | Configuration |
|---|---|
| UART Peripheral | UART1 |
| Baud Rate | 9600 |
| Data Bits | 8 |
| Parity | None |
| Stop Bits | 1 |
| Transmit Pin | RC6 |
| Receive Pin | RC7 |
| Team Connector | J3 |
| Transmit Connection | J3 Pin 3 |
| Ground Connection | J3 Pin 8 |
| Transmitted Information | Sound level from 1 to 100 |

The microphone subsystem successfully transmitted calculated sound-level information to the speaker subsystem.

The speaker subsystem received the microphone information and used it as part of the automated cat-toy system operation.

The manufactured PCB supported the microphone signal acquisition, digital processing, and serial communication required by the team project.

---

## Design Status

| Development Stage | Status |
|---|---|
| Schematic Design | Complete |
| PCB Layout | Complete |
| Design Rules Check | Complete — 4 parity warnings |
| Manufacturing Analysis | Complete |
| PCB Manufacturing | Complete |
| Component Assembly | Complete |
| Firmware Development | Complete |
| Individual Hardware Verification | Complete |
| Final Team Communication | Complete |
| Final Team Integration | Complete |
| Final PCB Documentation | Complete |

---

## Conclusion

The microphone subsystem PCB progressed from preliminary electrical design through PCB layout, manufacturing, component assembly, firmware development, individual hardware verification, and final team integration.

The final PCB combines power regulation, analog microphone signal conditioning, microcontroller processing, debugging components, and serial communication on a two-layer FR-4 board.

The manufactured PCB successfully supported the required microphone subsystem functionality and communication with the speaker subsystem.

The PCB layout images, bare PCB photographs, assembled PCB photographs, DRC results, PDF documentation, editable KiCad project archive, and Gerber manufacturing files document the manufactured hardware.

Potential improvements to the manufactured design will be discussed separately in the Hardware V2.0 section.

**Status: PCB Manufacturing Complete — Individual Hardware Verification Complete — Final Team Integration Complete.**

---

## Related Documentation

- [Block Diagram](../01-Block-Diagram/Block-Diagram.md)
- [Component Selection](../02-Component-Selection/Component-Selection.md)
- [Bill of Materials](../03-BOM/BOM.md)
- [Electrical Schematic](../04-Schematic/schematic.md)
- [Power Budget](../05-Power-Budget/Power-Budget.md)
- [Microcontroller Code](../07-Microcontroller-Code/microcontroller-code.md)
