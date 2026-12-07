---
title: Power Budget
tags:
- power budget
- microphone
---

# Power Budget — Microphone Subsystem

**EGR 304 | Team 203 | Joseph White**

**Status: Final — December 7, 2026**

## Overview

The microphone subsystem uses a model 0930 AC/DC wall adapter providing 9 V DC at a rated output current of 3 A.

An STMicroelectronics L7805ABV linear voltage regulator provides a nominal regulated 5 V supply for the PIC18F57Q43 Curiosity Nano, MCP6004 operational amplifier, microphone bias circuit, reference voltage circuit, and indicator LEDs.

The following power budget accounts for the components included in the final manufactured microphone subsystem.

The power supply was selected to support microphone signal conditioning, microcontroller operation, digital signal processing, debugging components, and UART communication with the speaker subsystem.

Current values are engineering estimates and conservative design allowances rather than measured operating currents.

---

## Section A — Component Current Requirements

| Component | Reference | Supply Voltage | Estimated Current |
|---|---|---:|---:|
| PIC18F57Q43 Curiosity Nano | U2 | 5 V | 100 mA |
| MCP6004 operational amplifier | U3 | 5 V | 5 mA |
| Electret microphone bias circuit | MK1, R6 | 5 V | 2.3 mA |
| Reference voltage divider | R11, R12 | 5 V | 25 mA |
| 10 kΩ potentiometer | RV1 | 5 V | 0.5 mA |
| Green power indicator LED | D2, R1 | 5 V | 5 mA |
| Red debug LED | D3, R10 | 5 V | 15.2 mA |
| Pushbutton circuit | SW1, R3, R7 | 5 V | 0.5 mA |
| Additional analog circuit allowance | — | 5 V | 2 mA |
| **Total Estimated Load** | | | **155.5 mA** |

The microcontroller current estimate includes a conservative allowance for development board operation, ADC sampling, DAC operation, digital processing, UART communication, and onboard debugging components.

The current allowances for the indicator LEDs are conservative because their forward voltage reduces the actual current through their series resistors.

### Reference Voltage Divider

The reference voltage divider consists of two 100 Ω resistors connected between the 5 V supply and ground.

The reference voltage is:

$$
V_{ref}=5\left(\frac{100}{100+100}\right)=2.5\text{ V}
$$

The divider current is:

$$
I=\frac{5}{100+100}=0.025\text{ A}
$$

$$
I=25\text{ mA}
$$

The reference voltage supports the DC biasing requirements of the microphone signal-conditioning circuit.

### Potentiometer Current

The 10 kΩ potentiometer is connected between 5 V and ground.

$$
I=\frac{5}{10000}=0.0005\text{ A}
$$

$$
I=0.5\text{ mA}
$$

The potentiometer allows adjustment of the amplifier operating point while contributing a relatively small current load.

### Microphone Bias Current

The microphone receives bias current through the 2.2 kΩ resistor R6.

The conservative upper-bound current is:

$$
I=\frac{5}{2200}\approx2.3\text{ mA}
$$

The actual microphone current depends on the microphone's operating voltage and electrical characteristics.

### Indicator LED Current

The green power indicator LED uses a 1 kΩ series resistor.

Ignoring the LED forward voltage provides a conservative current estimate:

$$
I_{D2}=\frac{5}{1000}=5\text{ mA}
$$

The red debugging LED uses a 330 Ω series resistor.

$$
I_{D3}=\frac{5}{330}\approx15.2\text{ mA}
$$

The actual LED currents are lower because of the LED forward voltage.

The red LED is activated by the PCB pushbutton, but its maximum estimated current is included in the power budget.

---

## Section B — Power Rail and Safety Margin

The subsystem uses one regulated 5 V power rail.

A 25% current margin is included to account for component variation and additional operating loads.

| Parameter | Value |
|---|---:|
| Estimated component current | 155.5 mA |
| Required safety margin | 25% |
| Safety margin current | 38.875 mA |
| **Total estimated current requirement** | **194.375 mA** |
| Rounded design current | 195 mA |
| Estimated margin-adjusted 5 V load power | 0.972 W |

The margin-adjusted current requirement is:

$$
I_{design}=155.5(1.25)
$$

$$
I_{design}=194.375\text{ mA}
$$

The corresponding regulated load power is:

$$
P=VI
$$

$$
P=(5)(0.194375)
$$

$$
P\approx0.972\text{ W}
$$

The estimated design current includes the additional safety margin and is used for evaluating the voltage regulator and external power supply.

---

## Section C — Voltage Regulator

The selected voltage regulator is the STMicroelectronics L7805ABV.

| Parameter | Specification |
|---|---|
| Manufacturer | STMicroelectronics |
| Part number | L7805ABV |
| Regulator type | Linear |
| Package | TO-220 |
| Nominal input voltage | 9 V DC |
| Regulated output voltage | 5 V DC |
| Rated output current | Up to 1.5 A, subject to thermal limitations |
| Estimated design load current | 194.375 mA |

[STMicroelectronics L78 Series Datasheet](https://www.st.com/resource/en/datasheet/l78.pdf)

The linear regulator was selected because the microphone subsystem requires a nominal 5 V supply and has a relatively low estimated current requirement.

The regulator provides a simple power architecture for the analog microphone circuit and digital microcontroller components.

### Regulator Power Dissipation

The approximate regulator power dissipation is:

$$
P_D=(V_{IN}-V_{OUT})I_{OUT}
$$

At the selected 9 V input:

$$
P_D=(9-5)(0.194375)
$$

$$
P_D=0.7775\text{ W}
$$

For comparison, at a 12 V input:

$$
P_D=(12-5)(0.194375)
$$

$$
P_D=1.360625\text{ W}
$$

| Input Voltage | Estimated Regulator Dissipation |
|---|---:|
| 9 V | 0.778 W |
| 12 V | 1.361 W |

These calculations exclude regulator quiescent current.

The selected 9 V adapter reduces regulator heat dissipation compared with a 12 V supply.

The approximate reduction in regulator power dissipation is:

$$
P_{reduction}=1.360625-0.7775
$$

$$
P_{reduction}\approx0.583\text{ W}
$$

Using the 9 V supply reduces the calculated regulator heat dissipation by approximately 42.9% compared with a 12 V supply at the same output current.

Although the regulator has sufficient nominal current capacity, its actual operating temperature depends on ambient temperature, PCB layout, airflow, and thermal resistance.

### Regulator Efficiency

The approximate ideal efficiency of the linear regulator is:

$$
\eta=\frac{V_{OUT}}{V_{IN}}\times100
$$

At 9 V input:

$$
\eta=\frac{5}{9}\times100
$$

$$
\eta\approx55.6\%
$$

Actual efficiency will be lower when regulator quiescent current is included.

Using the conservative 10 mA regulator current allowance, the estimated regulator efficiency becomes:

$$
\eta=\frac{P_{OUT}}{P_{IN}}\times100
$$

$$
\eta=\frac{0.971875}{1.839375}\times100
$$

$$
\eta\approx52.8\%
$$

A switching voltage regulator could improve efficiency and reduce heat dissipation in a future hardware revision.

---

## Section D — External Power Source

The subsystem is powered by an external AC/DC wall adapter connected through barrel jack J1.

### Selected Power Supply

| Parameter | Specification |
|---|---|
| Manufacturer | Unbranded |
| Model | 0930 |
| Type | AC/DC wall adapter |
| AC input | 100–240 VAC |
| Input frequency | 50/60 Hz |
| DC output voltage | 9 V |
| Rated output current | 3 A |
| Rated output power | 27 W |
| Connector polarity | Center positive |

The selected adapter provides the input voltage required by the L7805ABV voltage regulator and sufficient nominal current capacity for the microphone subsystem.

### Input Protection

A 1 A fast-acting fuse provides overcurrent protection for the subsystem power input.

| Component | Specification |
|---|---|
| Manufacturer | Littelfuse |
| Part number | 0217001.MXP |
| Fuse rating | 1 A |
| Fuse dimensions | 5 × 20 mm |

The fuse rating is greater than the estimated normal operating current and provides protection against excessive input current.

### External Supply Current Budget

A conservative additional 10 mA allowance is included for voltage regulator quiescent current.

| Parameter | Value |
|---|---:|
| Margin-adjusted regulated load | 194.375 mA |
| Regulator current allowance | 10 mA |
| **Estimated adapter current requirement** | **204.375 mA** |
| Adapter rated output current | 3000 mA |
| Remaining adapter current capacity | 2795.625 mA |
| Input fuse rating | 1000 mA |

The estimated DC power supplied by the adapter is:

$$
P_{IN}=VI
$$

$$
P_{IN}=(9)(0.204375)
$$

$$
P_{IN}\approx1.839\text{ W}
$$

The estimated percentage of the adapter's rated current capacity used by the subsystem is:

$$
\frac{204.375}{3000}\times100
$$

$$
\approx6.81\%
$$

The selected adapter provides sufficient nominal current capacity for the estimated subsystem requirements.

Although the adapter is rated for 3 A, the subsystem draws current according to its electrical load.

The input circuit is protected by the 1 A fuse. The remaining adapter capacity does not represent additional usable current through the fused subsystem.

The calculated 1.839 W represents the estimated DC power delivered to the microphone subsystem and does not include losses inside the AC/DC wall adapter.

### Power Architecture

**9 V DC Wall Adapter → J1 → F1 → L7805ABV → Regulated 5 V Supply**

The regulated supply powers:

- PIC18F57Q43 Curiosity Nano.
- MCP6004 operational amplifier.
- Electret microphone bias circuit.
- Reference voltage divider.
- Adjustable potentiometer.
- Indicator LEDs.
- Pushbutton circuit.

The microphone subsystem communicates with the speaker subsystem through UART1 using a shared ground reference.

The power budget represents the microphone subsystem only and does not include the power requirements of the speaker or motor subsystems.

---

## Section E — Battery Life

Battery life is not applicable to the final manufactured microphone subsystem because it uses an external AC/DC wall adapter.

The external power supply architecture was retained in the final manufactured design.

A battery-powered architecture could be evaluated as a potential future improvement if portability becomes a product requirement.

No battery capacity or operating time is claimed for the final manufactured microphone subsystem.

---

## Section F — Power Budget Summary

| Parameter | Value |
|---|---:|
| External input voltage | 9 V DC |
| External adapter capacity | 3 A |
| Regulated output voltage | 5 V DC |
| Estimated circuit load | 155.5 mA |
| Current safety margin | 25% |
| Margin-adjusted load | 194.375 mA |
| Rounded design current | 195 mA |
| Estimated adapter current | 204.375 mA |
| Estimated regulated load power | 0.972 W |
| Estimated DC input power | 1.839 W |
| Approximate regulator dissipation, excluding quiescent current | 0.778 W |
| Approximate regulator dissipation, including current allowance | 0.868 W |
| Approximate ideal regulator efficiency | 55.6% |
| Estimated efficiency including current allowance | 52.8% |
| Adapter rated current utilization | 6.81% |
| Input fuse rating | 1 A |
| Battery life | Not applicable |

---

## Hardware Verification

The microphone subsystem PCB was manufactured, assembled, programmed, and tested.

Individual hardware verification was demonstrated to the instructor on November 25, 2026.

The final microphone subsystem successfully performed the following operations:

- Microphone signal acquisition.
- Analog signal amplification and conditioning.
- ADC sampling and DAC peripheral operation.
- Collection of 2,000 ADC samples.
- Peak-to-peak signal amplitude calculation.
- Conversion of microphone amplitude into a sound level between 1 and 100.
- UART1 communication with the speaker subsystem.
- UART3 debugging through PuTTY.
- PCB pushbutton and red LED operation.
- Onboard Curiosity Nano pushbutton and yellow LED operation.

DAC1 remains configured for RA2 in the final firmware. However, RA2 is not electrically connected to J3 pin 1 on the manufactured PCB.

The microphone subsystem successfully transmitted sound-level information to Stellan's speaker subsystem during final team integration.

The manufactured power architecture supported the demonstrated microphone subsystem functionality.

The power budget represents calculated design allowances rather than measured operating currents.

Actual operating current, regulator temperature, and power supply efficiency were not recorded as part of this power budget.

Successful hardware operation verifies subsystem functionality but does not independently verify the calculated current consumption or thermal performance.

---

## Final Power Budget Spreadsheet

The final Excel workbook documents the estimated power requirements of the manufactured microphone subsystem.

The workbook retains the original instructor-provided power budget template and includes an additional worksheet containing detailed component current estimates and formula-driven calculations.

### Workbook Contents

| Worksheet | Description |
|---|---|
| Power Budget | Updated instructor-provided template containing component current requirements, regulated power rail, voltage regulator, external power supply, and battery-life information |
| Final Calculations | Detailed component current estimates, safety margin, regulator power dissipation, efficiency, adapter current requirements, and power calculations |

The final workbook includes the following updated calculations:

- Total estimated component current of 155.5 mA.
- A 25% current safety margin.
- Margin-adjusted regulated current of 194.375 mA.
- Rounded design current of 195 mA.
- Regulator quiescent current allowance of 10 mA.
- Estimated adapter current requirement of 204.375 mA.
- Estimated regulated load power of 0.972 W.
- Estimated DC input power of 1.839 W.
- Estimated regulator power dissipation and efficiency.
- Available external adapter current capacity.

The final spreadsheet calculations correspond to the revised power budget documented on this page.

### Final Excel Download

**[Download the Final Microphone Subsystem Power Budget (.xlsx)](EGR304_JW_Power_Budget_FINAL.xlsx)**

The final workbook supersedes the preliminary spreadsheet for evaluating the manufactured microphone subsystem.

---

## Original Power Budget Spreadsheet Images

The following images document the preliminary power budget developed during the external design review.

The revised calculations presented above and in the final Excel workbook supersede the preliminary component current estimates.

### Component Current Requirements and 5 V Rail

![Power Budget Sections A and B](PowerBudget_A_B.png)

*Figure 1. Preliminary component current requirements and regulated power rail.*

### Voltage Regulators and External Supply

![Power Budget Sections C and D](PowerBudget_C_D.png)

*Figure 2. Preliminary voltage regulator and external power supply evaluation.*

### External Power Supply, Battery Life, and Notes

![Power Budget Sections D and E](PowerBudget_D_E.png)

*Figure 3. Preliminary external power supply and battery-life documentation.*

### Preliminary Excel Download

[Download the original preliminary microphone subsystem power budget (.xlsx)](EGR304_JW_Power_Budget_PRELIMINARY.xlsx)

The preliminary workbook is retained to document the original design process and the progression from preliminary estimates to the final manufactured design.

---

## Design Conclusions

The final manufactured microphone subsystem uses a single nominal regulated 5 V supply.

The estimated component current requirement is 155.5 mA.

Including a 25% safety margin, the estimated regulated current requirement is approximately 195 mA.

The selected STMicroelectronics L7805ABV regulator and model 0930 external 9 V DC wall adapter provide sufficient nominal current capacity for the estimated load.

The selected 9 V input reduces calculated regulator heat dissipation compared with a 12 V input.

The 1 A input fuse provides overcurrent protection for the subsystem.

The final manufactured power architecture supported individual hardware verification and successful UART communication with the speaker subsystem.

Potential improvements for a future hardware revision include:

- Measuring actual subsystem current consumption.
- Measuring voltage regulator operating temperature.
- Evaluating a switching voltage regulator to improve efficiency.
- Evaluating higher-value reference voltage divider resistors while maintaining the required reference stability.
- Evaluating battery operation if portability becomes a product requirement.

These proposed improvements are discussed further on the Hardware V2.0 page.

[Hardware V2.0 Recommendations](../08-Hardware-V2/hardware-v2.md)

The final power budget supports the electrical design decisions made for the manufactured microphone subsystem while identifying opportunities for improved efficiency and future hardware development.

The completed Excel workbook provides the supporting calculations for the final power budget.

**Status: Individual Hardware Verification Complete — Final Team Communication Complete — Final Power Budget Complete.**

---

## Related Documentation

- [Block Diagram](../01-Block-Diagram/Block-Diagram.md)
- [Component Selection](../02-Component-Selection/Component-Selection.md)
- [Bill of Materials](../03-BOM/BOM.md)
- [Electrical Schematic](../04-Schematic/schematic.md)
- [PCB Design](../06-PCB-Design/pcb-design.md)
- [Microcontroller Code](../07-Microcontroller-Code/microcontroller-code.md)
- [Hardware V2.0](../08-Hardware-V2/hardware-v2.md)
- [Resources](../09-Resources/resources.md)
