---
title: EGR 304 — Embedded Systems Design
tags:
- Final Design Report
- Team 203
- Microphone Subsystem
---

# EGR 304 — Embedded Systems Design

# Joseph White — Individual Engineering Datasheet

### Microphone Detection Subsystem

**Team 203 | Fall 2026**

**Final Design Report**

**Updated: December 7, 2026**

---

## Introduction

This individual engineering datasheet documents my design,
development, manufacturing, and testing work for EGR 304 —
Embedded Systems Design at Arizona State University.

My assigned subsystem detects and conditions acoustic signals
using a microphone and analog circuitry. The conditioned signal
is processed by a PIC18F57Q43 microcontroller and transmitted
to the speaker subsystem for team system operation.

This website serves as the final engineering documentation
for my subsystem, including design decisions, component
selections, electrical schematics, PCB development, power
calculations, firmware, system verification, and recommendations
for future hardware improvements.

---

## Final Manufactured Subsystem

![Completed Microphone Subsystem PCB](06-PCB-Design/PCB_Assembled_Front.webp)

*Figure 1. Final manufactured and assembled Team 203 microphone subsystem PCB.*

The microphone subsystem was designed using KiCad,
manufactured as a two-layer printed circuit board,
assembled, programmed, and tested during the Fall 2026
semester.

The completed subsystem successfully transmitted relative
sound-level information to the speaker subsystem during
final team integration.

---

## Project Overview

The microphone detection subsystem was developed as part of
Team 203's automated cat-toy project. The purpose of the
subsystem is to detect sound, determine its relative amplitude,
and communicate that information to the receiving subsystem.

The final subsystem includes:

- A class-supplied two-wire electret condenser microphone
  for converting sound into an electrical signal.
- A Microchip MCP6004-I/P operational amplifier for signal
  amplification and conditioning.
- Resistors and capacitors for signal filtering and biasing.
- A PIC18F57Q43 Curiosity Nano for signal processing.
- An STMicroelectronics L7805ABV voltage regulator providing
  a nominal regulated 5 V supply.
- A 10 kΩ XCHC Electron 3296W-103 potentiometer for adjusting
  the analog circuit operating point.
- A model 0930 external 9 V DC, 3 A power adapter.
- A 1 A input protection fuse.
- A custom two-layer printed circuit board.
- An eight-pin external interface connector.
- UART communication for transmitting microphone data.
- Pushbuttons and LEDs for hardware testing and debugging.

### Final Subsystem Specifications

| Parameter | Final Design |
|---|---|
| Microcontroller | PIC18F57Q43 Curiosity Nano |
| Operational amplifier | MCP6004-I/P |
| Voltage regulator | L7805ABV |
| External power supply | 9 V DC, 3 A |
| Nominal regulated supply | 5 V DC |
| Input protection fuse | 1 A |
| PCB construction | Two-layer FR-4 |
| ADC resolution | 12 bits |
| DAC resolution | 8 bits |
| ADC samples per processing window | 2,000 |
| Relative sound-level range | 1–100 |
| Team communication | UART1 |
| Diagnostic communication | UART3 |
| UART baud rate | 9600 |
| UART configuration | 8N1 |
| Team message format | Single unsigned numeric byte |
| Estimated regulated design current | 194.375 mA |
| Hardware verification | Complete |
| Team communication | Complete |

---

## My Individual Contribution

My responsibilities for the microphone subsystem included:

- Developing the individual subsystem block diagram.
- Researching and selecting electrical components.
- Preparing the bill of materials (BOM).
- Designing the electrical schematic using KiCad.
- Developing the subsystem power budget.
- Designing and preparing the PCB for manufacturing.
- Performing design rule checks and manufacturing verification.
- Evaluating manufacturing files using JLCDFM.
- Soldering and testing the manufactured PCB.
- Developing microcontroller firmware using MPLAB X and MCC.
- Implementing ADC, DAC, and UART functionality.
- Verifying microphone operation using PuTTY.
- Establishing UART communication with Stellan's subsystem.
- Participating in team system integration and verification.
- Identifying potential Hardware V2.0 improvements.
- Maintaining engineering documentation throughout the semester.

---

## Team System Architecture

Team 203's automated cat-toy system consists of three
interconnected subsystems.

| Team Member | Subsystem | Primary Responsibility |
|---|---|---|
| Joseph White | Microphone subsystem | Detects sound and transmits relative sound-level information |
| Stellan | Speaker subsystem | Receives subsystem information, controls speaker operation, and communicates motor control information |
| Ramon | Motor and pressure sensor subsystem | Detects pressure and controls motor operation |

The microphone subsystem communicates relative sound-level
information to Stellan's subsystem through UART1.

Stellan's subsystem receives information from the microphone
and pressure sensor subsystems and coordinates speaker and
motor control functions.

This architecture allows the individual subsystems to perform
their assigned functions while exchanging information required
for team system operation.

Additional information is provided in the
[Block Diagram documentation](01-Block-Diagram/Block-Diagram.md).

---

## System Operation

The final microphone signal path is:

**Acoustic Input → Microphone → Analog Signal Conditioning →
ADC → Digital Signal Processing → UART1 → Speaker Subsystem**

The microphone produces an electrical signal corresponding
to incoming sound. The MCP6004-I/P operational amplifier circuit
conditions the signal before it reaches the microcontroller.

The PIC18F57Q43 converts the conditioned analog signal into
a 12-bit digital value using its analog-to-digital converter
(ADC).

The firmware collects 2,000 samples and calculates the
peak-to-peak amplitude by subtracting the minimum ADC
reading from the maximum ADC reading.

$$
Amplitude=ADC_{max}-ADC_{min}
$$

The calculated amplitude is converted into a relative sound
level ranging from 1 to 100.

$$
SoundLevel=1+\left\lfloor
\frac{Amplitude\times99}{4095}
\right\rfloor
$$

This value represents the relative intensity of the detected
sound rather than a calibrated sound pressure level in
decibels.

UART1 transmits the calculated sound level to Stellan's
subsystem at 9600 baud.

The sound level is transmitted as a single unsigned numeric
byte rather than an ASCII text string.

UART3 is used to display diagnostic information in PuTTY,
allowing microphone readings and calculated sound levels
to be monitored during testing.

The digital-to-analog converter (DAC) remains configured
for 8-bit analog output on RA2.

However, RA2 is not electrically connected to J3 pin 1 on
the manufactured PCB. This connector limitation does not
affect the required UART1 team communication functionality.

Completing the DAC output connection is documented as a
proposed Hardware V2.0 improvement.

---

## Power Architecture

The microphone subsystem uses the following power architecture:

**9 V DC Wall Adapter → Barrel Jack J1 → 1 A Fuse →
L7805ABV Voltage Regulator → Nominal 5 V Supply**

The regulated supply powers the microcontroller,
operational amplifier, microphone bias circuit, reference
voltage circuit, potentiometer, and indicator LEDs.

### Final Power Budget Summary

| Parameter | Estimated Value |
|---|---:|
| Estimated component current | 155.5 mA |
| Design current margin | 25% |
| Margin-adjusted regulated current | 194.375 mA |
| Rounded design current | 195 mA |
| Estimated adapter current | 204.375 mA |
| Estimated regulated load power | 0.972 W |
| Estimated DC input power | 1.839 W |
| Estimated regulator dissipation, excluding quiescent current | 0.778 W |

The selected external power supply provides sufficient
nominal current capacity for the estimated microphone
subsystem requirements.

These values represent engineering estimates rather than
measured operating currents or regulator temperatures.

Detailed calculations are available in the
[Power Budget documentation](05-Power-Budget/Power-Budget.md).

---

## System Integration and Verification

The microphone subsystem was tested individually before
being connected to the other team subsystems.

Individual hardware verification was demonstrated to the
instructor on November 25, 2026.

PuTTY was used to monitor ADC readings, DAC values,
minimum and maximum ADC readings, peak-to-peak amplitude,
and calculated sound levels.

Testing demonstrated that the calculated sound level
increased in response to louder acoustic inputs and
decreased when the surrounding environment became quieter.

### Example Microphone Test Results

| Acoustic Condition | Peak-to-Peak ADC Amplitude | Relative Sound Level |
|---|---:|---:|
| Quieter environment | 30 | 1 |
| Louder acoustic input | 638 | 16 |

These examples demonstrate the relative response of the
microphone subsystem to changes in acoustic input.

The results do not represent calibrated sound pressure
measurements.

### Team Communication Verification

UART communication was successfully established between
the microphone subsystem and Stellan's subsystem using
a baud rate of 9600.

The receiving subsystem successfully received the numerical
sound level transmitted by the microphone subsystem.

The completed microphone subsystem was successfully
integrated and tested as part of Team 203's automated
cat-toy system.

### Hardware Verification Summary

| Function | Status |
|---|---|
| Microphone signal acquisition | Verified |
| Analog signal conditioning | Verified |
| ADC signal acquisition | Verified |
| DAC peripheral operation | Verified |
| DAC output connection to J3 pin 1 | Not connected on manufactured PCB |
| PCB pushbutton and red LED | Verified |
| Curiosity Nano pushbutton and yellow LED | Verified |
| Peak-to-peak amplitude calculation | Verified |
| Relative sound-level calculation | Verified |
| UART3 PuTTY diagnostic communication | Verified |
| UART1 communication with Stellan's subsystem | Verified |
| Individual hardware verification | Complete |
| Final team communication | Complete |

---

## Hardware V2.0 Recommendations

The design, manufacturing, assembly, and testing process
identified several opportunities for future hardware
improvements.

The proposed improvements include:

- Completing the DAC output connection from RA2 to J3 pin 1.
- Evaluating a more efficient voltage regulation circuit.
- Separating microphone gain and bias adjustments.
- Improving analog signal quality and filtering.
- Improving PCB layout, labeling, and assembly accessibility.
- Improving schematic and PCB design verification.

These recommendations represent proposed future changes
and have not been manufactured or tested.

[View Hardware V2.0 Documentation](08-Hardware-V2/hardware-v2.md)

---

## Project Documentation

The following sections contain the supporting engineering
documentation for the final subsystem design.

| Section | Description |
|---|---|
| [01 — Block Diagram](01-Block-Diagram/Block-Diagram.md) | Individual subsystem architecture and team communication |
| [02 — Component Selection](02-Component-Selection/Component-Selection.md) | Component specifications and engineering selection decisions |
| [03 — Bill of Materials](03-BOM/BOM.md) | Final components and purchasing information |
| [04 — Electrical Schematic](04-Schematic/schematic.md) | Electrical circuit design and connections |
| [05 — Power Budget](05-Power-Budget/Power-Budget.md) | Component current estimates and power calculations |
| [06 — PCB Design](06-PCB-Design/pcb-design.md) | PCB layout, manufacturing files, and hardware photographs |
| [07 — Microcontroller Code](07-Microcontroller-Code/microcontroller-code.md) | Final firmware, MCC configuration, and communication |
| [08 — Hardware V2.0](08-Hardware-V2/hardware-v2.md) | Proposed future hardware improvements |
| [09 — Resources](09-Resources/resources.md) | Downloadable engineering and project files |
| [Appendix](Appendix/index.md) | Supporting technical reference information |

---

## Final Engineering File Downloads

The following files provide the final engineering
documentation and editable project resources.

| Engineering File | Download |
|---|---|
| Final electrical schematic | [PDF](04-Schematic/EGR304_JW_Microphone_Subsystem.pdf) |
| Final power budget workbook | [XLSX](05-Power-Budget/EGR304_JW_Power_Budget_FINAL.xlsx) |
| Complete KiCad project | [ZIP](06-PCB-Design/EGR304_JW_Team203_KiCad.zip) |
| Gerber manufacturing files | [ZIP](06-PCB-Design/EGR304_JW_Team203%20%282%29.zip) |
| Top and bottom PCB layout | [PDF](06-PCB-Design/Team203_PCB_top%20and%20bottom.pdf) |
| Final MPLAB X firmware project | [ZIP](07-Microcontroller-Code/EGR304_JW_Microphone_FINAL.zip) |

Additional supporting files, preliminary documentation,
hardware photographs, and verification records are available
on the [Resources page](09-Resources/resources.md).

---

## Final Design Status

**Current Phase: Completed Design and System Verification**

The microphone subsystem successfully progressed through
preliminary design, component selection, schematic
development, PCB design, manufacturing, assembly,
firmware implementation, and system integration.

The final subsystem successfully performed its intended
sound detection and communication functions within the
automated cat-toy system.

The final manufactured PCB, firmware, electrical design
files, power budget, and supporting engineering documentation
are included throughout this website.

The identified DAC connector limitation is documented
throughout the final report and is addressed as a proposed
Hardware V2.0 improvement.

The development process provided practical experience in
analog circuit design, embedded programming, PCB
manufacturing, hardware troubleshooting, serial
communication, and team system integration.

The final engineering documentation provides a record
of the completed microphone subsystem and a foundation
for future hardware development.

**Individual Hardware Verification: Complete**

**Final Team Communication: Complete**

**Hardware V2.0 Recommendations: Documented**

---

**Joseph White**

**Team 203 — Microphone Detection Subsystem**

**EGR 304 — Embedded Systems Design**

**Arizona State University | Fall 2026**
