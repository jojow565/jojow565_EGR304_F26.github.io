# Block Diagram

**Joseph White — Team 203**

**Microphone Detection Subsystem — Final Design**

## Overview

This block diagram illustrates the major components, power distribution,
and signal connections for the Team 203 microphone detection subsystem.

The microphone converts acoustic signals into electrical signals.
The MCP6004 operational amplifier circuit conditions the microphone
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

The power architecture uses an external DC power supply and
an LM7805 linear voltage regulator to provide a regulated 5 V rail.

## Block Diagram

![Team 203 Microphone Board Block Diagram](Individual.drawio.png)

*Figure 1. Individual microphone detection subsystem block diagram.*

## Component Functions and Product Requirements

Each element of the subsystem contributes to the functionality,
operation, or testing of the automated cat toy system.

| Component | Function | Contribution to Product Requirements |
|---|---|---|
| Microphone | Converts sound into an electrical signal. | Allows the system to detect acoustic activity. |
| MCP6004 Operational Amplifier | Conditions the microphone signal. | Provides a signal suitable for microcontroller processing. |
| Low-Pass Filter | Attenuates unwanted high-frequency signals. | Helps reduce unwanted noise during sound detection. |
| 10 kΩ Potentiometer | Provides analog circuit adjustment. | Allows adjustment of the signal conditioning circuit during testing. |
| PIC18F57Q43 Curiosity Nano | Processes signals and controls subsystem operation. | Enables automated sound detection and communication. |
| 12-bit ADC | Converts analog signals into digital values. | Allows the firmware to calculate relative sound levels. |
| 8-bit DAC | Converts digital values into an analog output. | Supports signal testing and troubleshooting. |
| UART1 | Transmits calculated sound levels. | Enables communication with Stellan's subsystem. |
| UART3 | Provides diagnostic communication through PuTTY. | Allows subsystem operation to be monitored and verified. |
| PCB Pushbutton | Provides a manual digital input. | Supports hardware and firmware testing. |
| PCB Red LED | Provides visual feedback. | Allows digital output operation to be verified. |
| Nano Pushbutton | Provides an onboard digital input. | Supports firmware testing and troubleshooting. |
| Nano Yellow LED | Provides onboard visual feedback. | Allows microcontroller operation to be verified. |
| LM7805 Voltage Regulator | Provides a regulated 5 V supply. | Supports consistent operation of the electrical components. |
| External DC Power Supply | Supplies electrical power. | Provides the energy required for subsystem operation. |
| J3 Connector | Provides electrical and communication connections. | Allows the microphone subsystem to interface with other subsystems. |

## Microcontroller Pin Assignments

| Pin | Function | Direction |
|---|---|---|
| RA0 | Microphone ADC | Input |
| RA1 | INT_OUT | Output |
| RA2 | DAC | Output |
| RC6 | UART1 Team Communication TX | Output |
| RC7 | UART1 Team Communication RX | Input |
| RD1 | PCB Pushbutton | Input |
| RD2 | PCB Red LED | Output |
| RB4 | Nano Pushbutton | Input |
| RF3 | Nano Yellow LED | Output |
| RF0 | UART3 PuTTY TX | Output |
| RF1 | UART3 PuTTY RX | Input |

## PCB Connector Pin Assignments

The J3 connector provides access to the analog signals,
digital signals, UART communication, and common ground.

| J3 Pin | Signal |
|---|---|
| 1 | DAC_OUT |
| 2 | RA0_ADC |
| 3 | UART_TX |
| 4 | UART_RX |
| 5 | INT_OUT |
| 6 | BTN |
| 7 | LED |
| 8 | GND |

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
| Data Range | 1–100 |
| Transmitting Pin | RC6 |
| Receiving Pin | RC7 |
| PCB Connector | J3 |
| J3 Transmit Pin | Pin 3 |
| J3 Ground Pin | Pin 8 |

The microphone subsystem transmits data through its UART
TX connection to the receiving UART input on Stellan's
subsystem. Both subsystems share a common ground.

UART3 operates independently from UART1 and provides
diagnostic information through PuTTY during testing.

## Changes from Preliminary Design

The microphone subsystem evolved throughout the semester
as the hardware and software designs were developed and tested.

The final design includes the following improvements:

- Implementation of ADC and DAC functionality.
- Addition of peak-to-peak amplitude calculations.
- Conversion of microphone readings into relative sound
  levels ranging from 1 to 100.
- Implementation of UART1 communication between subsystems.
- Implementation of UART3 diagnostic communication.
- Integration of PCB and Nano pushbuttons and LEDs.
- Identification of the final J3 connector pin assignments.
- Manufacturing, assembly, and testing of the custom PCB.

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

UART communication between the microphone subsystem
and Stellan's subsystem was successfully established
and verified at 9600 baud.

The completed subsystem successfully performed its intended
function of detecting sound, processing the microphone
signal, and transmitting the calculated sound level to
the receiving subsystem.
