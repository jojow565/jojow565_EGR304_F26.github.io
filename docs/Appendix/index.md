---
title: Appendix - Main Page
tags:
- Appendix
- Technical Reference
- Microphone
---

# Appendix — Microphone Subsystem

**EGR 304 | Team 203 | Joseph White**

**Updated: December 7, 2026**

**Status: Final Design**

---

## Overview

This appendix provides supporting technical information for the microphone detection subsystem of the automated cat-toy project.

The subsystem uses the microphone supplied during EGR 304 laboratory exercises, an MCP6004-I/P operational amplifier, and a PIC18F57Q43 Curiosity Nano microcontroller.

The microphone subsystem was designed, manufactured, assembled, programmed, and tested during the Fall 2026 semester.

The final subsystem successfully communicated relative sound-level information to the speaker subsystem during team integration.

---

## Main Components

| Component | Part Number or Identification | Purpose |
|---|---|---|
| Microcontroller | PIC18F57Q43 Curiosity Nano | Signal processing and communication |
| Microphone | Class-supplied two-wire electret condenser microphone | Acoustic detection |
| Operational amplifier | Microchip MCP6004-I/P | Microphone signal conditioning |
| Potentiometer | XCHC Electron 3296W-103 | Adjustable amplifier bias |
| Voltage regulator | STMicroelectronics L7805ABV | Regulated 5 V supply |
| External power supply | Model 0930, 9 V DC, 3 A | External subsystem power |
| Input fuse | Littelfuse 0217001.MXP | Input overcurrent protection |
| Pushbutton | Momentary switch | User input and hardware debugging |
| Green LED | Generic indicator LED | Power indication |
| Red LED | Generic indicator LED | Pushbutton and hardware verification |
| Team interface connector | 8-pin, 2.54 mm header | External signal and communication connections |

Additional component information is available in the Component Selection and Bill of Materials documentation.

---

## Microphone Signal Conditioning

The class-supplied electret microphone detects acoustic signals and converts them into electrical signals.

The microphone receives bias current through a 2.2 kΩ resistor.

A coupling capacitor removes the microphone's DC component before the signal enters the amplifier circuit.

The MCP6004-I/P operational amplifier amplifies and conditions the microphone signal before it reaches the microcontroller's analog-to-digital converter.

### Amplifier Gain

The nominal inverting amplifier gain is established by the 100 kΩ feedback resistor R8 and the 1 kΩ input resistor R5.

$$
A_v=-\frac{R_8}{R_5}
$$

$$
A_v=-\frac{100000}{1000}
$$

$$
A_v=-100
$$

The calculated gain represents the nominal resistor-based amplifier gain.

Actual signal amplification is affected by the amplifier operating point, frequency response, supply voltage, and output limitations.

### Reference Voltage

The reference voltage divider uses two 100 Ω resistors to establish a nominal midpoint voltage.

$$
V_{ref}=5\left(\frac{100}{100+100}\right)
$$

$$
V_{ref}=2.5\text{ V}
$$

The 10 kΩ multiturn potentiometer RV1 provides adjustment of the amplifier operating point.

### Potentiometer Connections

| Potentiometer Pin | Connection |
|---|---|
| Pin 1 | +5 V |
| Pin 2 — Wiper | Adjustable amplifier reference |
| Pin 3 | Ground |

### Low-Pass Filter

The output filter uses resistor R9 and capacitor C5.

| Component | Value |
|---|---:|
| R9 | 220 Ω |
| C5 | 0.22 µF |

The nominal cutoff frequency is:

$$
f_c=\frac{1}{2\pi RC}
$$

$$
f_c=\frac{1}{2\pi(220)(0.22\times10^{-6})}
$$

$$
f_c\approx3288\text{ Hz}
$$

The filter provides analog signal conditioning before ADC sampling.

---

## Microcontroller Pin Configuration

The PIC18F57Q43 Curiosity Nano was configured using MPLAB Code Configurator.

| PIC Pin | Package Pin | Function | Final Application |
|---|---:|---|---|
| RA0 | 21 | ADC input | Conditioned microphone signal |
| RA1 | 22 | GPIO output | INT_OUT, initialized LOW and unused during final operation |
| RA2 | 23 | DAC output | Configured DAC peripheral output |
| RB4 | 16 | GPIO input | Curiosity Nano onboard pushbutton |
| RB7 | 19 | UART2 RX | Configured but not required for final team communication |
| RC6 | 48 | UART1 TX | Sound-level transmission to speaker subsystem |
| RC7 | 1 | UART1 RX | Available UART1 receive connection |
| RD1 | 43 | GPIO input | PCB pushbutton |
| RD2 | 44 | GPIO output | PCB red LED |
| RF0 | 36 | UART3 TX | PuTTY debugging transmission |
| RF1 | 37 | UART3 RX | Debugging receive connection |
| RF3 | 39 | GPIO output | Curiosity Nano onboard yellow LED |

The package pin numbers identify the PIC18F57Q43 microcontroller pins rather than the Curiosity Nano development board header positions.

### DAC Connection Limitation

The final firmware configures DAC1 for analog output on RA2.

However, the manufactured PCB does not electrically connect RA2 to J3 pin 1, even though the connector pin is labeled DAC_OUT.

The DAC peripheral remains configured in the final firmware.

This connector limitation does not affect the required UART1 communication with the speaker subsystem.

Completing the DAC connection is a proposed Hardware V2.0 improvement.

---

## PCB Interface Connector

Connector J3 provides external access to the microphone subsystem signals.

| J3 Pin | Signal Label | Connection |
|---:|---|---|
| 1 | DAC_OUT | Not connected to RA2 on the manufactured PCB |
| 2 | RA0_ADC | RA0 conditioned microphone signal |
| 3 | UART_TX | RC6 UART1 TX |
| 4 | UART_RX | RC7 UART1 RX |
| 5 | INT_OUT | RA1 GPIO output |
| 6 | BTN | RD1 PCB pushbutton signal |
| 7 | LED | RD2 PCB red LED signal |
| 8 | Earth | Common ground |

The final team communication interface uses J3 pin 3 for UART transmission and J3 pin 8 for the shared ground reference.

---

## Power System

The final manufactured microphone subsystem uses a model 0930 external AC/DC wall adapter.

| Parameter | Specification |
|---|---|
| Input supply voltage | 9 V DC |
| Adapter rated output current | 3 A |
| Voltage regulator | STMicroelectronics L7805ABV |
| Nominal regulated voltage | 5 V |
| Input fuse | 1 A |
| Estimated component current | 155.5 mA |
| Design current margin | 25% |
| Margin-adjusted regulated current | 194.375 mA |
| Rounded design current | 195 mA |
| Estimated adapter current | 204.375 mA |

The design uses a single nominal regulated 5 V power rail.

The selected 9 V input reduces the calculated linear regulator heat dissipation compared with a 12 V input.

The estimated regulator power dissipation, excluding quiescent current, is:

$$
P_D=(9-5)(0.194375)
$$

$$
P_D=0.7775\text{ W}
$$

The power budget values represent engineering estimates rather than measured operating currents or regulator temperatures.

No separate external 3.3 V regulator is required for the manufactured subsystem design.

---

## Signal Flow

The final microphone subsystem operates according to the following sequence:

1. The electret microphone detects acoustic signals.
2. The microphone bias and coupling circuits prepare the signal for amplification.
3. The MCP6004 amplifies and conditions the microphone signal.
4. The reference voltage and potentiometer establish the amplifier operating point.
5. The output filter conditions the signal before ADC sampling.
6. The conditioned microphone signal enters the PIC18F57Q43 through RA0.
7. The microcontroller performs 12-bit ADC conversions.
8. The firmware collects 2,000 ADC samples.
9. The firmware tracks the minimum and maximum ADC readings.
10. The firmware calculates the peak-to-peak amplitude.
11. The amplitude is converted into a relative sound level between 1 and 100.
12. UART1 transmits the calculated sound level to the speaker subsystem.
13. UART3 provides diagnostic information through PuTTY.

---

## Firmware Calculations

### ADC-to-DAC Conversion

The 12-bit ADC result is converted into an 8-bit DAC value using a four-bit right shift.

$$
DAC=\frac{ADC}{16}
$$

Integer truncation is applied by the firmware.

The corresponding C code is:

```c
analog_out = analog_in >> 4;
DAC1_SetOutput(analog_out);
