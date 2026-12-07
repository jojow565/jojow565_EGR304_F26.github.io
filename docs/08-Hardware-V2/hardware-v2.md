---
title: Hardware V2.0
tags:
- Hardware
- PCB
- Design Improvements
- Microphone
---

# Hardware V2.0 — Microphone Subsystem

**EGR 304 | Team 203 | Joseph White**

**Updated: December 7, 2026**

## Overview

The first version of the microphone subsystem successfully completed individual hardware verification and final team integration for the automated cat-toy project.

Although the manufactured PCB met the primary functional requirements, the design, assembly, and testing process identified several opportunities for improvement.

If a second version of the microphone subsystem were developed, I would focus on improving power efficiency, microphone sensitivity, signal quality, connector functionality, and hardware troubleshooting.

The following recommendations are based on the manufactured PCB, final electrical schematic, firmware development, and hardware testing.

These improvements are proposed for Hardware V2.0 and have not been manufactured or tested.

---

## Existing Hardware Design

The following images show the first version of the microphone subsystem that was manufactured, assembled, and tested.

![Original Assembled Microphone PCB](../06-PCB-Design/PCB_Assembled_Front.webp)

**Figure 1:** Original assembled microphone subsystem PCB.

![Original Microphone Subsystem Schematic](../04-Schematic/EGR304_JW_Microphone_Subsystem.png)

**Figure 2:** Electrical schematic used to manufacture the original microphone subsystem PCB.

The proposed improvements reference components and connections shown in the original electrical schematic.

---

## 1. Improve DAC Output Connectivity

### Existing Design

The PIC18F57Q43 microcontroller is configured to provide an analog DAC output through RA2.

The firmware converts the 12-bit ADC reading into an 8-bit DAC value and updates the DAC peripheral.

However, the original electrical schematic does not connect RA2 to J3 pin 1, even though the connector pin is labeled DAC_OUT.

This prevents the DAC signal from being accessed through the intended team connector.

The missing connection did not prevent successful team integration because the final microphone subsystem communicates using UART1.

### Proposed Improvement

For Hardware V2.0, I would:

- Connect RA2 to the DAC_OUT net.
- Route the DAC_OUT net to J3 pin 1.
- Add a dedicated DAC output test point.
- Verify electrical continuity between RA2 and J3 pin 1.
- Update the schematic and PCB layout.

### Expected Benefit

This improvement would make the reconstructed analog microphone signal accessible through the team connector and simplify analog signal verification using an oscilloscope.

It would also ensure that the connector labels accurately represent the physical electrical connections.

---

## 2. Improve Power Regulation Efficiency

### Existing Design

The original microphone subsystem uses the STMicroelectronics L7805ABV linear voltage regulator to convert the external 9 V DC supply into a nominal 5 V supply.

The linear regulator was selected because it provided a simple power regulation solution with a relatively small number of external components.

However, the voltage difference between the input and output is dissipated as heat.

The final power budget estimates a design current of approximately 194.375 mA, including a 25 percent design margin.

The estimated regulator power dissipation is:

$$
P_D=(V_{IN}-V_{OUT})I
$$

$$
P_D=(9-5)(0.194375)
$$

$$
P_D=0.7775\ W
$$

The ideal voltage conversion efficiency, excluding regulator quiescent current, is:

$$
\eta=\frac{V_{OUT}}{V_{IN}}\times100
$$

$$
\eta=\frac{5}{9}\times100=55.6\%
$$

These values are calculated estimates rather than measured operating results.

### Proposed Improvement

For Hardware V2.0, I would evaluate replacing U1, the L7805ABV linear regulator, with a regulated 5 V switching buck converter.

The replacement regulator would need to support the subsystem current requirements and maintain a stable output voltage.

I would also evaluate:

- Input and output capacitor requirements.
- Switching frequency.
- Output voltage ripple.
- Thermal performance.
- Electrical noise affecting the microphone amplifier.
- PCB layout requirements.

If switching noise negatively affected the microphone signal, additional filtering or a separate low-noise analog supply could be considered.

### Expected Benefit

A properly selected switching regulator could reduce power losses, decrease heat generation, and improve overall subsystem efficiency.

This would be particularly beneficial if a future version of the automated cat-toy system were designed for battery operation.

---

## 3. Improve Microphone Gain and Bias Adjustment

### Existing Design

The microphone signal-conditioning circuit uses the MCP6004-I/P operational amplifier.

The original amplifier uses R5 and R8 to establish the nominal inverting amplifier gain.

The resistor values are:

| Component | Resistance |
|---|---:|
| R5 | 1 kΩ |
| R8 | 100 kΩ |
| RV1 | 10 kΩ |

The nominal amplifier gain is calculated using:

$$
A_v=-\frac{R_8}{R_5}
$$

$$
A_v=-\frac{100000}{1000}
$$

$$
A_v=-100
$$

The 10 kΩ potentiometer RV1 allows adjustment of the amplifier operating point.

Although the original circuit successfully detected sound, the microphone response depends on the amplifier gain, DC bias, microphone characteristics, and surrounding noise.

A fixed amplifier gain may not be suitable for every operating environment.

### Proposed Improvement

For Hardware V2.0, I would separate the microphone gain adjustment from the DC bias adjustment.

The redesigned circuit would include:

- An adjustable amplifier gain.
- An independently adjustable or buffered reference voltage.
- Clearly labeled gain and bias adjustment controls.
- Test points for the microphone input and amplifier output.
- Component values selected using measured microphone signal levels.

I would evaluate the amplifier output using an oscilloscope under quiet and loud conditions to determine an appropriate gain range.

The amplifier would also be tested for clipping and saturation.

### Expected Benefit

Independent gain and bias adjustments would make the microphone subsystem easier to calibrate.

The adjustable gain would allow the microphone to operate in different environments without requiring resistor replacement.

Improved calibration could also allow the firmware to use more of the available ADC input range.

---

## 4. Improve Analog Signal Quality

### Existing Design

The original microphone subsystem includes an RC low-pass filter using R9 and C5.

| Component | Value |
|---|---:|
| R9 | 220 Ω |
| C5 | 0.22 µF |

The theoretical cutoff frequency is:

$$
f_c=\frac{1}{2\pi RC}
$$

$$
f_c=\frac{1}{2\pi(220)(0.22\times10^{-6})}
$$

$$
f_c\approx3288\ Hz
$$

The filter reduces higher-frequency signal components before the microphone signal enters the microcontroller ADC.

Because the automated cat-toy system also contains a speaker and motor subsystem, electrical noise and unwanted acoustic feedback could affect microphone measurements.

### Proposed Improvement

For Hardware V2.0, I would evaluate the microphone signal quality while all team subsystems are operating.

Potential improvements include:

- Additional power supply decoupling near the MCP6004.
- Shorter analog signal traces.
- Improved ground return paths.
- Greater separation between analog and digital signal routing.
- Improved filtering of the microphone power supply.
- Shielded microphone wiring where appropriate.
- Evaluation of a higher-order low-pass filter.

The final filter design would be selected after measuring the actual microphone signal and identifying unwanted frequency components.

### Expected Benefit

These improvements could reduce unwanted electrical noise and improve the consistency of the calculated sound level.

A cleaner microphone signal would also reduce the possibility of unintended system responses caused by electrical interference.

---

## 5. Improve PCB Layout and Assembly

### Existing Design

The original microphone subsystem was manufactured using a two-layer FR-4 PCB and manually assembled using through-hole components.

The PCB successfully supported the required hardware functions.

However, the assembly and troubleshooting process demonstrated the importance of component identification, test-point accessibility, and clear electrical documentation.

![Original PCB Assembly Back](../06-PCB-Design/PCB_Assembled_Back.webp)

**Figure 3:** Back side of the original manually assembled microphone subsystem PCB.

### Proposed Improvement

For Hardware V2.0, I would review the PCB layout before generating new manufacturing files.

The proposed layout improvements include:

- Larger and more accessible test points.
- Clearer component reference designators.
- Capacitor values printed on the silkscreen where space permits.
- Clear connector pin numbering.
- Improved component placement around the microphone amplifier.
- Improved voltage regulator thermal management.
- Additional mounting provisions where required.
- Improved separation between sensitive analog signals and digital communication traces.

I would also review the component footprints against the physical components before manufacturing.

### Expected Benefit

These changes would simplify assembly, reduce the likelihood of incorrect component installation, and improve access during troubleshooting.

Improved labeling would also make the PCB easier for another team member to assemble, test, and maintain.

---

## 6. Improve Schematic and PCB Design Verification

### Existing Design

The final KiCad Design Rules Check reported:

| Verification Parameter | Result |
|---|---:|
| Design Rule Violations | 0 |
| Errors | 0 |
| Unconnected Items | 0 |
| Schematic Parity Warnings | 4 |
| Ignored Tests | 5 |

The original PCB was successfully manufactured and used during hardware verification and team integration.

However, the schematic parity warnings and ignored tests should be reviewed before manufacturing another revision.

### Proposed Improvement

For Hardware V2.0, I would:

- Review all schematic parity warnings.
- Review the reason each design check was ignored.
- Verify schematic and PCB net assignments.
- Confirm all intended connector connections.
- Perform a complete Electrical Rules Check.
- Perform a complete Design Rules Check.
- Inspect the generated Gerber and drill files.
- Repeat the JLCDFM manufacturing analysis.

The goal would be to resolve all applicable errors and warnings before releasing the second hardware revision.

### Expected Benefit

A more complete verification process would reduce the possibility of manufacturing a PCB with unintended missing connections or documentation inconsistencies.

This would also improve the reliability of future hardware revisions.

---

## Hardware V2.0 Improvement Summary

| Priority | Proposed Improvement | Affected Components or Circuit | Expected Benefit |
|---|---|---|---|
| 1 | Complete DAC output connection | U2, RA2, J3 Pin 1 | Correct connector functionality |
| 2 | Improve voltage regulation | U1 and power supply circuit | Reduced heat and improved efficiency |
| 3 | Separate gain and bias adjustments | U3, R5, R8, RV1 | Improved microphone calibration |
| 4 | Improve analog signal filtering | U3, R9, C5, power decoupling | Reduced unwanted noise |
| 5 | Improve PCB layout and labeling | PCB, test points, connectors | Easier assembly and troubleshooting |
| 6 | Improve design verification | KiCad schematic and PCB | Reduced manufacturing and documentation errors |

---

## Proposed Hardware V2.0 Verification Plan

If Hardware V2.0 were manufactured, I would perform the following verification tests before integrating it into the complete automated cat-toy system.

| Test | Verification Objective |
|---|---|
| Power supply voltage | Confirm a stable nominal 5 V output |
| Power supply current | Compare measured current against the power budget |
| Regulator temperature | Evaluate thermal performance |
| Microphone bias voltage | Confirm a suitable ADC operating point |
| Amplifier gain | Verify adjustable gain operation |
| Amplifier clipping | Confirm the signal remains within the usable ADC range |
| Analog filtering | Evaluate unwanted noise and frequency response |
| DAC output | Verify the signal at RA2 and J3 pin 1 |
| PCB pushbutton and LED | Verify original hardware functionality |
| UART1 communication | Confirm transmission of numerical values from 1 to 100 |
| UART3 debugging | Confirm independent PuTTY output |
| Team integration | Verify operation with the speaker and motor subsystems |

The results would be compared against the original hardware to determine whether the proposed changes improved subsystem performance.

---

## Reflection

The development of the microphone subsystem demonstrated that designing a functional circuit involves more than selecting components and creating a PCB layout.

The manufacturing, assembly, programming, and testing stages helped identify areas that were not immediately apparent during the preliminary design.

One important lesson was the need to verify every intended electrical connection before manufacturing. A connector label alone does not guarantee that the corresponding signal is physically connected.

Another important lesson was that microphone sensitivity depends on both the analog hardware and the firmware used to interpret the signal.

The original design successfully met the primary team communication requirements. However, improving the amplifier adjustment, power regulation, and signal quality could make future versions more flexible and reliable.

If I were to repeat this project, I would spend more time verifying the schematic connections, measuring the analog signal characteristics, and reviewing the PCB layout before submitting the manufacturing files.

---

## Conclusion

The original microphone subsystem successfully completed individual hardware verification and final team integration.

Hardware V2.0 would retain the successful microphone signal-processing and UART communication functionality while addressing opportunities identified during development.

The proposed improvements focus on completing the DAC output connection, improving power efficiency, providing more flexible microphone adjustment, reducing unwanted noise, simplifying assembly, and improving design verification.

These changes would provide a stronger foundation for future development of the automated cat-toy system.

**Status: Hardware V2.0 Recommendations Complete — Proposed Design Improvements Only.**

---

## Related Documentation

- [Block Diagram](../01-Block-Diagram/Block-Diagram.md)
- [Component Selection](../02-Component-Selection/Component-Selection.md)
- [Bill of Materials](../03-BOM/BOM.md)
- [Electrical Schematic](../04-Schematic/schematic.md)
- [Power Budget](../05-Power-Budget/Power-Budget.md)
- [PCB Design](../06-PCB-Design/pcb-design.md)
- [Microcontroller Code](../07-Microcontroller-Code/microcontroller-code.md)
