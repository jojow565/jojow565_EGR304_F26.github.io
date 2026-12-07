---
title: Block Diagram
tags:
  - Block Diagram
  - Microphone
  - Final Design
---

# Block Diagram

**Joseph White — Team 203**

**Microphone Detection Subsystem — Final Design**

**Updated: December 7, 2026**

---

## Overview

This block diagram illustrates the major components, power distribution,
and signal connections for the Team 203 microphone detection subsystem.

The microphone converts acoustic signals into electrical signals.
The MCP6004-I/P operational amplifier circuit conditions the microphone
signal before it reaches the ADC input on the PIC18F57Q43 Curiosity
Nano development board.

The microcontroller converts the conditioned analog signal into
a digital value using its 12-bit ADC.

The firmware collects 2000 ADC samples and calculates the
peak-to-peak amplitude using the minimum and maximum ADC readings.
The amplitude is converted into a relative sound level ranging
from 1 to 100.

The calculated sound level is transmitted to Stellan's subsystem
using UART1 at 9600 baud. UART3 provides diagnostic information
through PuTTY.

The power architecture uses an external 9 V DC, 3 A power supply
and an STMicroelectronics L7805ABV linear voltage regulator to
provide a regulated 5 V rail.

## Individual Block Diagram

![Team 203 Microphone Board Block Diagram](Individual.drawio.png)

*Figure 1. Final individual microphone detection subsystem block diagram.*

The block diagram identifies the major hardware components and
primary signal connections of the manufactured microphone PCB.

Additional microcontroller peripherals, power connections, and
connector assignments are documented in the tables below and in
the final electrical schematic.

## Team Block Diagram

![Team 203 System Block Diagram](Team203Diagram.drawio.png)

*Figure 2. Team 203 system-level block diagram developed during
the project.*

The automated cat toy system consists of three primary subsystems:

| Team Member | Subsystem | Responsibility |
|---|---|---|
| Joseph White | Microphone | Detects sound and transmits relative sound levels. |
| Stellan | Speaker and system control | Receives subsystem information, controls speaker operation, and communicates motor commands. |
| Ramon | Pressure sensor and motor | Detects pressure and operates the motor based on system commands. |

The microphone subsystem provides acoustic information to
Stellan's subsystem through UART communication.

Stellan's subsystem receives information from both Joseph's
and Ramon's subsystems and coordinates system operation.

The individual microphone PCB contains the analog signal
conditioning circuit, microcontroller, voltage regulator,
debugging components, and J3 interface connector.

## Component Functions and Product Requirements

Each element of the subsystem contributes to the functionality,
operation, or testing of the automated cat toy system.

| Component | Function | Contribution to Product Requirements |
|---|---|---|
| Two-Wire Electret Microphone | Converts sound into an electrical signal. | Allows the system to detect acoustic activity. |
| MCP6004-I/P Operational Amplifier | Conditions and amplifies the microphone signal. | Provides a signal suitable for microcontroller processing. |
| Low-Pass Filter | Attenuates unwanted high-frequency signals. | Helps reduce unwanted noise during sound detection. |
| 10 kΩ Potentiometer (RV1) | Provides adjustable analog bias. | Allows adjustment of the signal conditioning circuit during testing. |
| PIC18F57Q43 Curiosity Nano | Processes signals and controls subsystem operation. | Enables automated sound detection and communication. |
| 12-bit ADC | Converts analog signals into digital values. | Allows the firmware to calculate relative sound levels. |
| 8-bit DAC | Converts digital values into an analog output. | Supports signal testing and troubleshooting. |
| UART1 | Transmits calculated sound levels. | Enables communication with Stellan's subsystem. |
| UART3 | Provides diagnostic communication through PuTTY. | Allows subsystem operation to be monitored and verified. |
| PCB Pushbutton (SW1) | Provides a manual digital input. | Supports hardware and firmware testing. |
| PCB Red LED (D3) | Provides visual feedback. | Allows digital output operation to be verified. |
| Nano Pushbutton | Provides an onboard digital input. | Supports firmware testing and troubleshooting. |
| Nano Yellow LED | Provides onboard visual feedback. | Allows microcontroller operation to be verified. |
| L7805ABV Voltage Regulator | Provides a regulated 5 V supply. | Supports consistent operation of the electrical components. |
| 1 A Fuse (F1) | Provides overcurrent protection. | Protects the subsystem power circuit. |
| External DC Power Supply | Supplies 9 V DC power. | Provides the energy required for subsystem operation. |
| J3 Connector | Provides electrical and communication connections. | Allows the microphone subsystem to interface with other subsystems. |

## Major Component Identification

| Component | Manufacturer | Part Number or Description |
|---|---|---|
| Microcontroller | Microchip | PIC18F57Q43 Curiosity Nano |
| Operational Amplifier | Microchip | MCP6004-I/P |
| Voltage Regulator | STMicroelectronics | L7805ABV |
| Potentiometer | XCHC Electron | 3296W-103, 10 kΩ |
| Microphone | Unknown | Class-supplied two-wire electret microphone |
| PCB Pushbutton | Unknown | Momentary pushbutton |
| PCB Red LED | Unknown | Red indicator LED |
| Fuse | Littelfuse | 0217001.MXP |
| External Power Supply | Unbranded | Model 0930, 9 V DC / 3 A |
| J3 Connector | Unknown | 8-pin, 2.54 mm header |

Manufacturer and part number information is included where
the component could be positively identified.

## Power Distribution

The microphone subsystem uses an external 9 V DC, 3 A
power supply connected through the PCB barrel jack J1.

The input passes through the 1 A fuse F1 before reaching
the L7805ABV voltage regulator.

The regulator provides a regulated 5 V supply for the
microcontroller and supporting circuitry.

The primary power path is:

**9 V DC Power Supply → J1 → F1 → L7805ABV → Regulated 5 V Rail**

The regulated supply powers the microphone bias circuit,
operational amplifier, voltage reference circuit,
microcontroller, and supporting digital circuitry.

A common ground is maintained throughout the subsystem
and shared with the receiving subsystem during UART
communication.

Additional power calculations are provided in the
[Power Budget](../05-Power-Budget/Power-Budget.md).

## Microcontroller Pin Assignments

| Pin | Function | Direction | Final Design Status |
|---|---|---|---|
| RA0 | Microphone ADC | Input | Connected to conditioned microphone signal. |
| RA1 | INT_OUT | Output | Initialized LOW; not required for final communication. |
| RA2 | DAC | Output | Configured in firmware but not routed to J3. |
| RC6 | UART1 Team Communication TX | Output | Transmits sound levels to Stellan. |
| RC7 | UART1 Team Communication RX | Input | Configured for reception. |
| RD1 | PCB Pushbutton | Input | Active LOW. |
| RD2 | PCB Red LED | Output | Active HIGH. |
| RB4 | Nano Pushbutton | Input | Active LOW. |
| RF3 | Nano Yellow LED | Output | Active LOW. |
| RF0 | UART3 PuTTY TX | Output | Diagnostic communication. |
| RF1 | UART3 PuTTY RX | Input | Diagnostic communication. |
| RB7 | UART2 RX | Input | Configured in MCC but not required for final operation. |

## PCB Connector Pin Assignments

The J3 connector provides access to analog signals,
digital signals, UART communication, and common ground.

| J3 Pin | Signal | Connection | Final Design Status |
|---|---|---|---|
| 1 | DAC_OUT | Not connected to RA2 | Labeled but not routed to the DAC output. |
| 2 | RA0_ADC | RA0 | Conditioned microphone signal. |
| 3 | UART_TX | RC6 | Used to transmit sound levels to Stellan. |
| 4 | UART_RX | RC7 | Available for UART reception. |
| 5 | INT_OUT | RA1 | Initialized LOW; not used for final communication. |
| 6 | BTN | RD1 / SW1 | PCB pushbutton signal, active LOW. |
| 7 | LED | RD2 / D3 | PCB red LED control signal, active HIGH. |
| 8 | GND | Common Ground | Shared electrical ground. |

The connector table documents the complete electrical
assignments of J3, including connections not individually
illustrated in Figure 1.

The DAC peripheral is configured on RA2 in the firmware.
However, the manufactured PCB does not route RA2 to J3
pin 1.

This limitation did not prevent successful microphone
operation or team communication.

Connecting RA2 to J3 pin 1 is identified as a proposed
improvement in the
[Hardware V2.0](../08-Hardware-V2/hardware-v2.md)
section.

## Signal Processing

The final microphone subsystem processes acoustic signals
using the following sequence:

1. The microphone detects acoustic activity.
2. The analog conditioning circuit processes the signal.
3. The ADC converts the analog signal into digital values.
4. The firmware collects 2000 ADC samples.
5. The minimum and maximum ADC readings are recorded.
6. The peak-to-peak amplitude is calculated.
7. The amplitude is converted into a relative sound level
   ranging from 1 to 100.
8. UART1 transmits the calculated sound level to Stellan's
   subsystem.
9. UART3 displays diagnostic information in PuTTY.

The relative sound level represents the measured signal
amplitude rather than a calibrated sound pressure level
in decibels.

The DAC is also updated using the ADC reading converted
from a 12-bit value to an 8-bit value.

The complete firmware implementation is provided in the
[Microcontroller Code](../07-Microcontroller-Code/microcontroller-code.md)
section.

## Team Communication

The microphone subsystem communicates with Stellan's
subsystem using UART1.

| Parameter | Configuration |
|---|---|
| Communication Protocol | UART |
| Baud Rate | 9600 |
| Data Bits | 8 |
| Stop Bits | 1 |
| Parity | None |
| Flow Control | None |
| Transmitted Data | Relative Sound Level |
| Message Format | Single raw numerical byte |
| Data Range | 1–100 |
| Transmitting Pin | RC6 |
| Receiving Pin | RC7 |
| PCB Connector | J3 |
| J3 Transmit Pin | Pin 3 |
| J3 Receive Pin | Pin 4 |
| J3 Ground Pin | Pin 8 |

The microphone subsystem transmits data through its UART
TX connection to the receiving UART input on Stellan's
subsystem.

Both subsystems share a common ground.

The primary communication path is:

**PIC18F57Q43 RC6 → J3 Pin 3 → Stellan's UART RX**

**J3 Pin 8 → Stellan's Common Ground**

The transmitted value is a single numerical byte rather
than an ASCII text string.

UART3 operates independently from UART1 and provides
diagnostic information through PuTTY during testing.

## Changes from Preliminary Design

The microphone subsystem evolved throughout the semester
as the hardware and software designs were developed and tested.

The final design includes the following improvements:

- Identification of the microphone as a two-wire electret microphone.
- Identification of the final operational amplifier and voltage regulator.
- Addition of the adjustable 10 kΩ potentiometer to the block diagram.
- Implementation of ADC and DAC functionality.
- Addition of peak-to-peak amplitude calculations.
- Conversion of microphone readings into relative sound
  levels ranging from 1 to 100.
- Implementation of UART1 communication between subsystems.
- Implementation of UART3 diagnostic communication.
- Integration of PCB and Nano pushbuttons and LEDs.
- Identification of the final J3 connector pin assignments.
- Manufacturing, assembly, and testing of the custom PCB.
- Documentation of the DAC routing limitation.
- Verification of communication with Stellan's subsystem.

Team integration established the need for the microphone
subsystem to transmit a consistent numerical sound-level
value rather than only providing individual ADC readings.

The final firmware was therefore developed to calculate
peak-to-peak amplitude and transmit a relative sound
level between 1 and 100.

These changes allowed the subsystem to progress from an
initial microphone detection concept to a functional
subsystem capable of communicating with the team system.

## Final Design Verification

The microphone subsystem was successfully tested individually
and as part of Team 203's automated cat toy system.

PuTTY was used to monitor ADC readings, DAC values,
minimum and maximum ADC readings, peak-to-peak amplitude,
and calculated sound levels.

Testing demonstrated that the calculated sound level
responded to changes in acoustic input.

Example readings observed during testing are shown below.

| Acoustic Condition | Peak-to-Peak ADC Amplitude | Relative Sound Level |
|---|---:|---:|
| Quiet environment | 30 | 1 |
| Louder acoustic input | 638 | 16 |

UART communication between the microphone subsystem
and Stellan's subsystem was successfully established
and verified at 9600 baud.

The completed subsystem successfully performed its intended
function of detecting sound, processing the microphone
signal, and transmitting the calculated sound level to
the receiving subsystem.

## Block Diagram Source Files

The following files provide access to the block diagram
images and supporting source documentation.

- [Download Final Individual Block Diagram](Individual.drawio.png)
- [Download Team Block Diagram](Team203Diagram.drawio.png)
- [Download Block Diagram Source Files (ZIP)](Block_Diagram_Source.zip)

The source archive is provided to support future editing
and development of the microphone subsystem block diagram.

## Related Documentation

- [Component Selection](../02-Component-Selection/Component-Selection.md)
- [Bill of Materials](../03-BOM/BOM.md)
- [Schematic Design](../04-Schematic/schematic.md)
- [Power Budget](../05-Power-Budget/Power-Budget.md)
- [PCB Design](../06-PCB-Design/pcb-design.md)
- [Microcontroller Code](../07-Microcontroller-Code/microcontroller-code.md)
- [Hardware V2.0](../08-Hardware-V2/hardware-v2.md)
- [Resources](../09-Resources/resources.md)
- [Appendix](../Appendix/index.md)
