# EGR 304 — Embedded Systems Design

# Joseph White — Individual Engineering Datasheet

### Microphone Detection Subsystem

**Team 203 | Fall 2026**

**Final Design Report**

---

## Introduction

This individual engineering datasheet documents my design,
development, manufacturing, and testing work for EGR 304 —
Embedded Systems Design at Arizona State University.

My assigned subsystem detects and conditions acoustic signals
using a microphone and analog circuitry. The conditioned signal
is processed by a PIC18F57Q43 microcontroller and transmitted
to another subsystem for team system operation.

This website serves as the final engineering documentation
for my subsystem, including design decisions, component
selections, electrical schematics, PCB development, power
calculations, firmware, and system verification.

## Project Overview

The microphone detection subsystem was developed as part of
Team 203's automated cat toy project. The purpose of the
subsystem is to detect sound, determine its relative amplitude,
and communicate that information to the receiving subsystem.

The final subsystem includes:

- A microphone for converting sound into an electrical signal.
- An MCP6004 operational amplifier for signal amplification
  and conditioning.
- Resistors and capacitors for signal filtering and biasing.
- A PIC18F57Q43 Curiosity Nano for signal processing.
- An LM7805 voltage regulator providing a regulated 5 V supply.
- A 10 kΩ potentiometer for adjusting the analog circuit.
- A custom two-layer printed circuit board (PCB).
- UART communication for transmitting microphone data.
- Pushbuttons and LEDs for hardware testing and debugging.

## My Individual Contribution

My responsibilities for the microphone subsystem included:

- Developing the individual subsystem block diagram.
- Researching and selecting electrical components.
- Preparing the bill of materials (BOM).
- Designing the electrical schematic using KiCad.
- Developing the subsystem power budget.
- Designing and preparing the PCB for manufacturing.
- Performing design rule checks and manufacturing verification.
- Soldering and testing the manufactured PCB.
- Developing microcontroller firmware using MPLAB X and MCC.
- Implementing ADC, DAC, and UART functionality.
- Verifying microphone operation using PuTTY.
- Establishing UART communication with Stellan's subsystem.
- Participating in team system integration and verification.
- Maintaining engineering documentation throughout the semester.

## System Operation

The final signal path is:

**Acoustic Input → Microphone → Analog Signal Conditioning →
ADC → Digital Signal Processing → UART → Receiving Subsystem**

The microphone produces an electrical signal corresponding
to incoming sound. The MCP6004 operational amplifier circuit
conditions the signal before it reaches the microcontroller.

The PIC18F57Q43 converts the conditioned analog signal into
a 12-bit digital value using its analog-to-digital converter
(ADC).

The firmware collects 2000 samples and calculates the
peak-to-peak amplitude by subtracting the minimum ADC
reading from the maximum ADC reading.

The calculated amplitude is converted into a relative sound
level ranging from 1 to 100. This value represents the
relative intensity of the detected sound rather than a
calibrated sound pressure level in decibels.

UART1 transmits the calculated sound level to Stellan's
subsystem at 9600 baud. UART3 is used to display diagnostic
information in PuTTY, allowing the microphone readings and
calculated sound levels to be monitored during testing.

The digital-to-analog converter (DAC) provides an analog
output for signal testing.

## System Integration and Verification

The microphone subsystem was tested individually before
being connected to the other team subsystems.

PuTTY was used to monitor ADC readings, DAC values,
minimum and maximum ADC readings, peak-to-peak amplitude,
and calculated sound levels.

Testing demonstrated that the calculated sound level
increased in response to louder acoustic inputs and
decreased when the surrounding environment became quieter.

UART communication was successfully established between
the microphone subsystem and Stellan's subsystem using
a baud rate of 9600.

The receiving subsystem successfully received the
numerical sound level transmitted by the microphone
subsystem.

The completed microphone subsystem was successfully
integrated and tested as part of Team 203's automated
cat toy system.

## Project Documentation

The following sections contain the supporting engineering
documentation for the final subsystem design:

- [Block Diagram](01-Block-Diagram/Block-Diagram.md)
- [Component Selection](02-Component-Selection/Component-Selection.md)
- [Bill of Materials](03-BOM/BOM.md)
- [Schematic Design](04-Schematic/schematic.md)
- [Power Budget](05-Power-Budget/Power-Budget.md)
- [PCB Design](06-PCB-Design/pcb-design.md)
- [Microcontroller Code](07-Microcontroller-Code/microcontroller-code.md)

## Final Design Status

**Current Phase: Completed Design and System Verification**

The microphone subsystem successfully progressed through
preliminary design, component selection, schematic
development, PCB design, manufacturing, assembly,
firmware implementation, and system integration.

The following subsystem functions were successfully verified:

- Microphone detection and analog signal conditioning.
- ADC signal acquisition.
- DAC functionality.
- Pushbutton and LED operation.
- Peak-to-peak amplitude calculation.
- Relative sound level calculation.
- PuTTY diagnostic communication.
- UART communication with Stellan's subsystem.
- Team system integration and operation.

The final subsystem successfully performed its intended
function within the automated cat toy system.

The remaining sections of this website document the
completed engineering design, implementation, testing
results, and opportunities for future hardware improvements.
