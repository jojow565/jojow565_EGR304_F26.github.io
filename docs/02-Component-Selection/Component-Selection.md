---
title: Component Selection
tags:
- component selection
- microphone
---

# Component Selection — Microphone Subsystem

**EGR 304 | Team 203 | Joseph White**

**Updated: December 7, 2026**

## Introduction

The microphone subsystem detects sound for the team's interactive cat-toy project. An analog electret condenser microphone feeds a signal-conditioning amplifier and low-pass filter, which supplies the RA0 ADC input on the PIC18F57Q43 Curiosity Nano.

The final firmware processes 2,000 ADC samples to calculate the peak-to-peak amplitude of the microphone signal. This amplitude is converted into a sound level between 1 and 100 and transmitted to the team's speaker subsystem using UART communication.

The subsystem uses an external 9 V DC wall adapter and an STMicroelectronics L7805ABV voltage regulator to provide a regulated 5 V supply.

Components were evaluated based on electrical compatibility, power consumption, PCB integration, cost, availability, audio performance, and team product requirements.

---

## 1. Microphone Selection

The following microphones were evaluated during the preliminary design phase.

| Solution | Pros | Cons |
|---|---|---|
| ![Option 1](../image/mic_option_1.jpg)<br>**3S 3SM121MZB1UA**<br>Analog MEMS microphone<br>[DigiKey](https://www.digikey.com/en/products/detail/3s-solid-state-system/3SM121MZB1UA/21720805) | 66 dBA SNR<br>Low power consumption<br>Single-ended analog output | Requires 1.6–3.6 V supply<br>Small LGA package<br>Requires additional voltage regulation |
| ![Option 2](../image/mic_option_2.jpg)<br>**3S 3SM122KZB1VD-002-R**<br>Analog MEMS microphone<br>[DigiKey](https://www.digikey.com/en/products/detail/3s-solid-state-system/3SM122KZB1VD-002-R/21720794) | Small footprint<br>Low power consumption<br>Single-ended output | Requires lower-voltage supply<br>Difficult to hand solder |
| ![Option 3](../image/mic_option_3.jpg)<br>**Syntiant SPH11C3LR5H-1**<br>Differential analog MEMS microphone<br>[DigiKey](https://www.digikey.com/en/products/detail/syntiant/SPH11C3LR5H-1/17878607) | High SNR<br>Good noise rejection<br>Wide audio frequency response | Differential output increases circuit complexity<br>Requires lower-voltage supply |
| **Option 4 — Existing two-wire electret condenser microphone** | Already available<br>Simple analog interface<br>Easy to assemble<br>No separate 3.3 V regulator required in the implemented circuit | Manufacturer and exact part number unidentified<br>Electrical specifications are not fully documented |

### Selected Microphone

**Choice: Option 4 — Two-wire electret condenser microphone.**

The original MEMS microphone options required additional voltage regulation and more complicated PCB assembly.

The existing electret condenser microphone was selected because it was already available and could be integrated into the analog signal-conditioning circuit using a simple resistive bias network.

| Characteristic | Selected Component |
|---|---|
| Microphone type | Electret condenser |
| Output | Analog |
| Connections | Two-wire |
| Manufacturer | Unidentified |
| Part number | Unidentified |
| Bias supply | 5 V rail through 2.2 kΩ resistor |
| Schematic reference | MK1 |
| Availability | Owned |

The microphone is biased through resistor R6. Capacitor C4 provides AC coupling between the microphone and amplifier circuit.

The selected microphone was installed on the manufactured subsystem and tested during hardware verification and final team integration.

### Relationship to Team Product Requirements

The microphone provides the sound-detection capability required by the interactive cat toy. It allows the system to respond to changes in surrounding sound levels and provides the input signal required for communication with the speaker subsystem.

---

## 2. Operational Amplifier / Signal Conditioning

| Solution | Pros | Cons |
|---|---|---|
| ![Option 1](../image/opamp_option_1.webp)<br>**Microchip MCP6004-I/P**<br>Quad operational amplifier, DIP-14<br>[DigiKey](https://www.digikey.com/en/products/detail/microchip-technology/MCP6004-I-P/523060) | Operates from 1.8–6 V<br>Compatible with 5 V supply<br>Rail-to-rail input and output<br>Low current consumption | Four amplifier channels may be unnecessary<br>1 MHz gain-bandwidth product |
| ![Option 2](../image/opamp_option_2.webp)<br>**Microchip MCP6002-I/P**<br>Dual operational amplifier, DIP-8<br>[DigiKey](https://www.digikey.com/en/products/detail/microchip-technology/MCP6002-I-P/500875) | Smaller package<br>Low power consumption<br>Rail-to-rail operation | Only two amplifier channels<br>Requires schematic and footprint changes |
| ![Option 3](../image/opamp_option_3.webp)<br>**Texas Instruments LM324AN**<br>Quad operational amplifier, DIP-14 | Inexpensive<br>Four amplifier channels<br>Single-supply operation | Not rail-to-rail<br>Reduced output swing near positive supply rail |

### Selected Operational Amplifier

**Choice: Microchip MCP6004-I/P.**

The MCP6004 was selected because it operates from the regulated 5 V supply and provides rail-to-rail input and output capability.

The amplifier increases the microphone signal amplitude before the signal is passed through the low-pass filter and sampled by the microcontroller ADC.

| Characteristic | Specification |
|---|---|
| Manufacturer | Microchip Technology |
| Part number | MCP6004-I/P |
| Package | DIP-14 |
| Supply voltage | 5 V in this subsystem |
| Amplifier channels | 4 |
| Gain-bandwidth product | 1 MHz |
| Schematic reference | U3 |

[Manufacturer Datasheet](https://www.microchip.com/en-us/product/MCP6004)

### Amplifier and Filter Configuration

The microphone amplifier uses an inverting configuration with a 1 kΩ input resistor and a 100 kΩ feedback resistor.

The nominal inverting-stage voltage gain is:

$$
A_v=-\frac{R_8}{R_5}
=-\frac{100000}{1000}
=-100
$$

A 10 kΩ potentiometer provides an adjustable reference voltage for the non-inverting input.

The low-pass filter consists of resistor R9 and capacitor C5.

| Component | Value |
|---|---|
| R9 | 220 Ω |
| C5 | 0.22 µF |

The nominal low-pass filter cutoff frequency is:

$$
f_c=\frac{1}{2\pi RC}
$$

$$
f_c=\frac{1}{2\pi(220)(0.22\times10^{-6})}
\approx3288\text{ Hz}
$$

### Relationship to Team Product Requirements

The microphone produces a relatively small analog signal. The operational amplifier increases the signal amplitude so the microcontroller can detect changes in sound levels.

The adjustable reference voltage allows the analog signal to be biased within the ADC input range. The low-pass filter reduces higher-frequency signal components before ADC sampling.

These components support sound detection and provide a conditioned analog signal for the final sound-level calculation.

---

## 3. Power Regulation

The microphone subsystem requires a regulated 5 V supply.

Three voltage regulator options were evaluated.

| Solution | Pros | Cons |
|---|---|---|
| **Option 1 — STMicroelectronics L7805ABV**<br>5 V linear regulator<br>TO-220 package | Already available<br>Simple circuit design<br>Low output noise<br>Through-hole assembly<br>Up to 1.5 A with appropriate operating conditions | Linear regulator produces heat<br>Requires adequate input voltage and thermal management |
| ![Option 2](../image/regulator_option_2.webp)<br>**Traco Power TSR 1-2450**<br>5 V switching regulator<br>[DigiKey](https://www.digikey.com/en/products/detail/traco-power/TSR-1-2450/9383780) | High efficiency<br>Lower heat dissipation<br>Wide input voltage range | Higher cost<br>1 A maximum output<br>Possible switching noise |
| **Option 3 — Texas Instruments LM7805CT/NOPB**<br>5 V linear regulator<br>TO-220 package | Simple circuit design<br>Through-hole package<br>Similar functionality to selected regulator | Produces heat during operation<br>Requires thermal management<br>Would require purchasing another component |

### Selected Voltage Regulator

**Choice: STMicroelectronics L7805ABV.**

The L7805ABV was selected because it was already available, provides a regulated 5 V output, and can be integrated into the PCB using a simple through-hole footprint.

| Characteristic | Specification |
|---|---|
| Manufacturer | STMicroelectronics |
| Part number | L7805ABV |
| Regulator type | Linear |
| Output voltage | 5 V |
| Rated output current | Up to 1.5 A, subject to thermal limitations |
| Package | TO-220 |
| Subsystem input voltage | 9 V DC nominal |
| Schematic reference | U1 |
| Availability | Owned |

[STMicroelectronics L78 Series Datasheet](https://www.st.com/resource/en/datasheet/l78.pdf)

### Thermal Considerations

Linear regulator power dissipation is approximately:

$$
P=(V_{IN}-V_{OUT})I_{OUT}
$$

At an example subsystem current of 100 mA:

$$
P=(9-5)(0.1)=0.4\text{ W}
$$

Actual regulator power dissipation depends on the measured subsystem current. The 100 mA value is an example calculation and is not a measured current value.

### 3.3 V Regulation

A separate 3.3 V regulator was considered during preliminary design because the original MEMS microphone candidates required a lower supply voltage.

The final implemented design uses an electret condenser microphone with a resistive bias circuit. Therefore, a separate 3.3 V regulator is not included in the manufactured subsystem.

### Relationship to Team Product Requirements

The voltage regulator provides the nominal 5 V supply required by the microphone signal-conditioning circuit and supporting electronics.

Using a linear regulator also simplifies PCB assembly and avoids introducing switching-regulator noise into the microphone circuit.

---

## 4. External Power Supply

Three external power supply approaches were considered.

| Solution | Pros | Cons |
|---|---|---|
| **Option 1 — Model 0930, 9 V DC / 3 A wall adapter** | Already available<br>Compatible with barrel jack<br>Provides sufficient input voltage for L7805ABV<br>Continuous power during testing | Requires AC wall outlet<br>Not portable |
| **Option 2 — 12 V DC wall adapter** | Commonly available<br>Provides adequate regulator input voltage | Increases linear regulator heat dissipation<br>Requires AC wall outlet |
| **Option 3 — 9 V battery supply** | Portable<br>No wall outlet required | Limited operating time<br>Reduced current capability<br>Requires battery replacement or charging |

### Selected External Power Supply

**Choice: Model 0930 AC/DC wall adapter.**

The selected adapter was already available and provides the nominal 9 V DC input required by the microphone subsystem.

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
| Barrel connector polarity | Center positive |
| Availability | Owned |

The external power supply connects to barrel jack J1. A 1 A fuse provides input protection before power reaches the L7805ABV voltage regulator.

The 3 A rating represents the maximum rated output current of the adapter, not the actual current consumed by the microphone subsystem.

### Power Architecture

**9 V DC Wall Adapter → J1 → 1 A Fuse → L7805ABV → Regulated 5 V Supply**

The regulated 5 V supply is intended to power the microphone bias circuit, operational amplifier, microcontroller, and indicator LEDs.

### Relationship to Team Product Requirements

The external power supply provides continuous power for subsystem operation, hardware verification, and team integration without requiring battery replacement.

---

## 5. Microcontroller Selection

**Selected Microcontroller: Microchip PIC18F57Q43 Curiosity Nano**

The PIC18F57Q43 Curiosity Nano is the development board used for the microphone subsystem.

| Characteristic | Specification |
|---|---|
| Manufacturer | Microchip Technology |
| Microcontroller | PIC18F57Q43 |
| Development board | Curiosity Nano |
| Configured clock frequency | 64 MHz |
| ADC resolution | 12-bit |
| DAC resolution | 8-bit |
| Communication | UART |
| Programming interface | USB onboard debugger |
| Schematic reference | U2 |

[Microchip PIC18F57Q43 Product Information](https://www.microchip.com/en-us/product/PIC18F57Q43)

### Relationship to Team Product Requirements

The PIC18F57Q43 provides the ADC, DAC, UART, and GPIO peripherals required by the microphone subsystem.

The ADC samples the conditioned microphone signal. The microcontroller processes 2,000 ADC samples to determine the peak-to-peak signal amplitude and converts the result into a sound level between 1 and 100.

UART1 transmits the calculated sound level to the speaker subsystem. UART3 provides serial debugging through PuTTY.

The DAC is configured to reproduce the analog signal through RA2 for hardware verification. However, RA2 is not routed to J3 pin 1 on the manufactured PCB.

The GPIO pins support the pushbuttons, LEDs, and additional connector signals.

The final team communication uses UART1 and does not require the DAC output connection.

---

## 6. Final Major Component Summary

The following table summarizes the major components selected for the final manufactured microphone subsystem.

| Component | Manufacturer | Part Number / Model | Reference | Purpose |
|---|---|---|---|---|
| Electret condenser microphone | Unidentified | Unidentified | MK1 | Detect surrounding sound |
| Quad operational amplifier | Microchip Technology | MCP6004-I/P | U3 | Amplify and condition the microphone signal |
| Voltage regulator | STMicroelectronics | L7805ABV | U1 | Provide nominal 5 V regulated power |
| Microcontroller development board | Microchip Technology | PIC18F57Q43 Curiosity Nano | U2 | Process microphone data and communicate with the team |
| External power supply | Unbranded | 0930, 9 V DC / 3 A | External | Supply input power to the subsystem |
| Eight-pin team connector | Unidentified | Generic eight-pin connector | J3 | Provide electrical connections between subsystems |

Passive components, indicator LEDs, and pushbuttons are documented in the Bill of Materials.

[Bill of Materials](../03-BOM/BOM.md)

---

## 7. MPLAB Code Configurator (MCC)

The PIC18F57Q43 Curiosity Nano was configured using MPLAB Code Configurator in MPLAB X IDE v6.35.

### Configured Peripherals

- ADC: Microphone signal acquisition on RA0.
- DAC1: Analog signal reproduction on RA2.
- UART1: Team subsystem communication.
- UART2: Additional configured receive input on RB7.
- UART3: USB serial debugging through PuTTY.
- GPIO: Pushbuttons, LEDs, and digital output.

UART2 remains configured in MCC but is not required for the final microphone-to-speaker communication.

### ADC Configuration

| Parameter | Configuration |
|---|---|
| Input channel | ANA0 / RA0 |
| Resolution | 12-bit |
| Positive reference | VDD |
| Negative reference | VSS |
| Result alignment | Right |
| Computation mode | Basic |
| ADC clock | 1 MHz |
| Acquisition count | 10 |

### DAC Configuration

| Parameter | Configuration |
|---|---|
| Peripheral | DAC1 |
| Output pin | RA2 |
| Resolution | 8-bit |
| Positive reference | VDD |
| Negative reference | VSS |

The 12-bit ADC reading is converted to an 8-bit DAC value by shifting the ADC result four bits to the right.

Although DAC1 is configured to output through RA2, the manufactured PCB does not contain an electrical connection between RA2 and J3 pin 1.

The DAC configuration remains part of the final firmware, but the final team communication operates independently through UART1.

### UART Configuration

| Parameter | Team Communication | PuTTY Debugging |
|---|---|---|
| Peripheral | UART1 | UART3 |
| Baud rate | 9600 | 9600 |
| Data bits | 8 | 8 |
| Stop bits | 1 | 1 |
| Parity | None | None |
| TX pin | RC6 | RF0 |
| RX pin | RC7 | RF1 |
| Flow control | None | None |
| STDIO redirect | Disabled | Enabled |

### MCC Pin Assignments

| PIC Pin | Package Pin | Peripheral | Direction | Custom Name | Function |
|---|---|---|---|---|---|
| RA0 | 21 | ADC | Input | IO_RA0 | Microphone analog input |
| RA1 | 22 | GPIO | Output | INT_OUT | Additional digital output |
| RA2 | 23 | DAC1 | Output | IO_RA2 | Configured analog output |
| RC6 | 48 | UART1 | Output | IO_RC6 | Team UART transmit |
| RC7 | 1 | UART1 | Input | IO_RC7 | Team UART receive |
| RD1 | 43 | GPIO | Input | BUTTON | PCB pushbutton |
| RD2 | 44 | GPIO | Output | RED_LED | PCB red LED |
| RB4 | 16 | GPIO | Input | NANO_BUTTON | Nano pushbutton |
| RB7 | 19 | UART2 | Input | IO_RB7 | Additional configured UART receive |
| RF3 | 39 | GPIO | Output | NANO_LED | Nano yellow LED |
| RF0 | 36 | UART3 | Output | IO_RF0 | PuTTY transmit |
| RF1 | 37 | UART3 | Input | IO_RF1 | PuTTY receive |

RA0 and RA2 are configured as analog pins. All UART and remaining GPIO pins are configured as digital signals.

The package pin numbers in this table refer to the PIC18F57Q43 microcontroller package rather than the Curiosity Nano development board header numbering.

### Final MCC Pin Configuration Screenshot

The following screenshot documents the final MCC pin configuration for the PIC18F57Q43 microphone subsystem.

![MCC Pin Configuration](Screenshot%202026-12-07%20091418.png)

*Figure 1. Final MPLAB Code Configurator pin assignments for the microphone subsystem.*

---

## 8. Team Connector Configuration

The microphone subsystem includes an eight-pin connector, J3, for interfacing with other team subsystems.

The following table distinguishes the intended connector signals from the electrical connections implemented on the manufactured PCB.

| Connector Pin | Signal Label | Intended PIC Connection | Signal Type | Manufactured PCB Connection |
|---|---|---|---|---|
| 1 | DAC_OUT | RA2 | Analog output | Not connected to RA2 |
| 2 | RA0_ADC | RA0 | Analog signal | Connected |
| 3 | UART_TX | RC6 | Digital output | Connected |
| 4 | UART_RX | RC7 | Digital input | Connected |
| 5 | INT_OUT | RA1 | Digital output | Connected |
| 6 | BTN | RD1 | Digital input | Connected |
| 7 | LED | RD2 | Digital output | Connected |
| 8 | GND | Common ground | Ground | Connected |

J3 pin 1 is labeled DAC_OUT in the electrical schematic. However, the corresponding RA2 connection was not implemented in the manufactured PCB.

The remaining seven connector pins are connected to their designated signals according to the manufactured schematic.

RA1 is initialized LOW in the final firmware and is not required for the final team communication.

The final team communication uses UART1 to transmit the calculated sound level from the microphone subsystem to the speaker subsystem.

The primary connections used during team integration were:

- J3 Pin 3: UART_TX from RC6.
- J3 Pin 8: Common ground.

The UART communication was configured for 9600 baud, eight data bits, no parity, and one stop bit.

The transmitted message consists of a single numerical byte representing a relative sound level between 1 and 100.

Communication between the microphone subsystem and Stellan's speaker subsystem was successfully demonstrated during team integration.

The missing DAC connection did not prevent successful team communication or the required microphone subsystem operation.

Completing the RA2 connection to J3 pin 1 is documented as a proposed improvement for Hardware V2.0.

[View Hardware V2.0 Recommendations](../08-Hardware-V2/hardware-v2.md)

---

## 9. Final Hardware Verification

The custom microphone subsystem PCB was manufactured, assembled, programmed, and tested.

The final microcontroller firmware performs the following functions:

- Reads the amplified microphone signal using RA0.
- Converts the 12-bit ADC reading to an 8-bit DAC value.
- Updates the configured DAC1 peripheral.
- Collects 2,000 ADC samples.
- Determines the minimum and maximum ADC readings.
- Calculates the peak-to-peak microphone signal amplitude.
- Converts the amplitude into a sound level between 1 and 100.
- Transmits the calculated sound level using UART1.
- Provides debugging information through UART3 and PuTTY.
- Controls the PCB red LED using the PCB pushbutton.
- Controls the Nano LED using the Nano pushbutton.

### Sound-Level Processing

The peak-to-peak amplitude is calculated using:

$$
A_{PP}=ADC_{MAX}-ADC_{MIN}
$$

The calculated amplitude is then converted into a sound level between 1 and 100 for communication with the speaker subsystem.

This allows the team system to receive a simplified representation of the detected sound rather than continuously processing raw ADC samples.

The calculated sound level represents relative microphone signal amplitude rather than a calibrated decibel measurement.

### Final Team Integration

The microphone subsystem was connected to Stellan's speaker subsystem during final team integration.

The speaker subsystem receives information from both the microphone subsystem and Ramon's pressure-sensor subsystem.

The microphone subsystem successfully transmitted sound-level information to the speaker subsystem using UART1.

The final manufactured microphone subsystem completed individual hardware verification and successful team communication.

[Microcontroller Code](../07-Microcontroller-Code/microcontroller-code.md)

---

## 10. Final Component Selection Conclusions

The final microphone subsystem uses an electret condenser microphone, Microchip MCP6004-I/P operational amplifier, STMicroelectronics L7805ABV voltage regulator, and Microchip PIC18F57Q43 Curiosity Nano.

The subsystem is powered by a model 0930 external 9 V DC wall adapter.

The final component selection eliminates the need for a separate 3.3 V voltage regulator and simplifies PCB assembly.

The selected components provide the sound detection, analog signal conditioning, power regulation, digital processing, and UART communication required by the team's interactive cat-toy project.

The manufactured subsystem successfully completed individual hardware verification and communication with the speaker subsystem during final team integration.

The final component selections were retained because they supported the required subsystem functionality and were successfully implemented in the manufactured PCB.

The DAC connector limitation is documented separately as a proposed Hardware V2.0 improvement and does not affect the successful UART-based team communication.

---

## Related Documentation

- [Block Diagram](../01-Block-Diagram/Block-Diagram.md)
- [Bill of Materials](../03-BOM/BOM.md)
- [Electrical Schematic](../04-Schematic/schematic.md)
- [Power Budget](../05-Power-Budget/Power-Budget.md)
- [PCB Design](../06-PCB-Design/pcb-design.md)
- [Microcontroller Code](../07-Microcontroller-Code/microcontroller-code.md)
- [Hardware V2.0](../08-Hardware-V2/hardware-v2.md)
- [Resources](../09-Resources/resources.md)

---

## References

1. Solid State System, 3SM121MZB1UA MEMS Microphone Datasheet.
2. Solid State System, 3SM122KZB1VD-002-R MEMS Microphone Datasheet.
3. Syntiant, SPH11C3LR5H-1 FALCON Datasheet.
4. Microchip Technology, MCP6004 Operational Amplifier Datasheet.
5. Microchip Technology, PIC18F57Q43 Microcontroller Documentation.
6. STMicroelectronics, L78 Series Voltage Regulator Datasheet.
7. Traco Power, TSR 1 Series Switching Regulator Documentation.
8. Texas Instruments, LM7805 Series Voltage Regulator Documentation.
9. Model 0930 AC/DC adapter manufacturer label.
10. EGR 304 Individual Component Selection assignment instructions.
