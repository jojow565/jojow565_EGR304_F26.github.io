---
title: Resources
tags:
  - Resources
  - Project Files
  - Firmware
  - KiCad
  - Manufacturing
---

# Resources — Microphone Subsystem

**EGR 304 | Team 203 | Joseph White**

**Updated: December 7, 2026**

## Overview

This page provides a centralized location for the engineering documentation, block diagrams, electrical design files, manufacturing files, microcontroller firmware, power budget calculations, and supporting resources developed for the microphone subsystem of the automated cat-toy project.

These resources document the design, manufacturing, assembly, programming, hardware verification, and final team integration of the microphone subsystem.

---

## Final Project Resources

| Resource | File Type | Description |
|---|---|---|
| Individual Block Diagram | PNG | Final microphone subsystem architecture |
| Team Block Diagram | PNG | Team 203 system-level architecture |
| Block Diagram Source Files | ZIP | Supporting block diagram source files |
| Electrical Schematic | PDF | Final electrical schematic |
| KiCad Project | ZIP | Editable schematic and PCB design files |
| Gerber Manufacturing Files | ZIP | PCB fabrication files |
| PCB Layout | PDF | Top and bottom PCB copper layers |
| Final Power Budget | XLSX | Final component current estimates and power calculations |
| Preliminary Power Budget | XLSX | Original power budget and preliminary design estimates |
| Final Microcontroller Project | ZIP | Final MPLAB X project and firmware |
| Original Verification Project | ZIP | Earlier hardware verification firmware |
| PCB Layout Images | PNG | Top and bottom PCB layouts |
| Manufactured PCB Photographs | WEBP | Bare and assembled PCB photographs |
| Design Rules Check | PNG | Final KiCad DRC results |

---

## 1. Block Diagram Resources

The individual block diagram documents the microphone subsystem architecture, major hardware components, analog signal conditioning, microcontroller connections, and primary interface signals.

Additional power distribution, peripheral configuration, and connector assignments are documented in the Block Diagram and Schematic sections.

The team block diagram documents the relationship between the microphone, speaker, and motor subsystems.

[View Block Diagram Documentation](../01-Block-Diagram/Block-Diagram.md)

### Block Diagram Images

- [Download Final Individual Block Diagram](../01-Block-Diagram/Individual.drawio.png)
- [Download Team 203 Block Diagram](../01-Block-Diagram/Team203Diagram.drawio.png)

### Block Diagram Source Files

The source archive provides supporting files for future editing and development of the individual microphone subsystem block diagram.

**[Download Block Diagram Source Files (ZIP)](../01-Block-Diagram/Block_Diagram_Source.zip)**

The team block diagram represents the system-level architecture developed during the project. Final individual component identification and electrical connections are documented separately in the microphone subsystem documentation.

---

## 2. Component Selection and Bill of Materials

The component selection documentation describes the major electronic components selected for the microphone subsystem and the engineering decisions supporting their selection.

The bill of materials identifies the components required to assemble the microphone subsystem PCB.

- [Component Selection Documentation](../02-Component-Selection/Component-Selection.md)
- [Bill of Materials](../03-BOM/BOM.md)

### Major Components

| Component | Manufacturer or Identification |
|---|---|
| Microcontroller | Microchip PIC18F57Q43 Curiosity Nano |
| Operational Amplifier | Microchip MCP6004-I/P |
| Voltage Regulator | STMicroelectronics L7805ABV |
| Adjustable Potentiometer | XCHC Electron 3296W-103 |
| Microphone | Two-wire electret condenser microphone |
| External Power Supply | 9 V DC, 3 A, Model 0930 |

---

## 3. Electrical Schematic Resources

The electrical schematic documents the power regulation circuit, microphone signal-conditioning circuit, microcontroller connections, debugging components, test points, and team communication interface.

### Schematic PDF

[Download Final Electrical Schematic (PDF)](../04-Schematic/EGR304_JW_Microphone_Subsystem.pdf)

### Editable Electrical Design

The editable electrical schematic and PCB layout are included in the KiCad project archive.

[Download Complete KiCad Project (ZIP)](../06-PCB-Design/EGR304_JW_Team203_KiCad.zip)

[View Electrical Schematic Documentation](../04-Schematic/schematic.md)

---

## 4. Power Budget Resources

The power budget documents the estimated current requirements of the microphone subsystem, external power supply capacity, voltage regulator power dissipation, efficiency, and design margin.

The calculations are based on estimated component current requirements rather than measured total subsystem current.

### Final Power Budget Spreadsheet

The final Excel workbook retains the instructor-provided power budget template and includes an additional worksheet containing detailed component current estimates and formula-driven calculations.

| Worksheet | Description |
|---|---|
| Power Budget | Updated instructor-provided power budget template |
| Final Calculations | Detailed current, power, efficiency, and regulator dissipation calculations |

### Final Power Budget Summary

| Parameter | Estimated Value |
|---|---:|
| External input voltage | 9 V DC |
| Regulated output voltage | 5 V DC |
| Estimated component current | 155.5 mA |
| Design margin | 25% |
| Margin-adjusted load current | 194.375 mA |
| Rounded design current | 195 mA |
| Estimated adapter current | 204.375 mA |
| Estimated regulated load power | 0.972 W |
| Estimated DC input power | 1.839 W |
| Estimated regulator dissipation, excluding quiescent current | 0.778 W |
| Estimated regulator dissipation, including current allowance | 0.868 W |
| Ideal regulator efficiency | 55.6% |
| Estimated efficiency including current allowance | 52.8% |
| External adapter rated current | 3 A |
| Input fuse rating | 1 A |
| Battery life | Not applicable |

The final workbook supersedes the preliminary power budget for evaluating the manufactured microphone subsystem.

**[Download Final Microphone Subsystem Power Budget (XLSX)](../05-Power-Budget/EGR304_JW_Power_Budget_FINAL.xlsx)**

### Preliminary Power Budget Spreadsheet

The original preliminary workbook is retained to document the initial design estimates and progression toward the final manufactured subsystem.

[Download Original Preliminary Power Budget (XLSX)](../05-Power-Budget/EGR304_JW_Power_Budget_PRELIMINARY.xlsx)

### Preliminary Power Budget Images

- [Component Current Requirements and 5 V Rail](../05-Power-Budget/PowerBudget_A_B.png)
- [Voltage Regulators and External Supply](../05-Power-Budget/PowerBudget_C_D.png)
- [External Power Supply, Battery Life, and Notes](../05-Power-Budget/PowerBudget_D_E.png)

### Power Budget Documentation

[View Final Power Budget Documentation](../05-Power-Budget/Power-Budget.md)

---

## 5. PCB Design Resources

The microphone subsystem PCB was designed using KiCad and manufactured as a two-layer FR-4 board.

### Editable KiCad Project

The KiCad project archive includes:

- Electrical schematic.
- PCB layout.
- KiCad project configuration.
- Component list.
- Custom footprint files.
- Library configuration tables.

[Download Complete KiCad Project (ZIP)](../06-PCB-Design/EGR304_JW_Team203_KiCad.zip)

### Gerber Manufacturing Files

The Gerber manufacturing archive includes:

- Top copper layer.
- Bottom copper layer.
- Top soldermask layer.
- Bottom soldermask layer.
- Top silkscreen layer.
- Bottom silkscreen layer.
- Board outline.
- Plated through-hole drill files.
- Non-plated through-hole drill files.
- Gerber job file.

[Download Gerber Manufacturing Files (ZIP)](../06-PCB-Design/EGR304_JW_Team203%20%282%29.zip)

### PCB Layout PDF

[Download Top and Bottom PCB Layout (PDF)](../06-PCB-Design/Team203_PCB_top%20and%20bottom.pdf)

### PCB Layout Images

- [Top Copper Layer](../06-PCB-Design/EGR304_JW_PCB_Top.png)
- [Bottom Copper Layer](../06-PCB-Design/EGR304_JW_PCB_Bottom.png)

### Design Verification

[View Final KiCad Design Rules Check](../06-PCB-Design/Screenshot%202026-12-07%20104011.png)

The final Design Rules Check reported zero errors, zero design rule violations, zero unconnected items, and four schematic parity warnings.

Five design rule tests were ignored in the reported DRC configuration.

[View PCB Design Documentation](../06-PCB-Design/pcb-design.md)

---

## 6. Manufactured Hardware Photographs

The following photographs document the manufactured PCB before and after component assembly.

### Bare PCB — Front

![Bare PCB Front](../06-PCB-Design/PCB_Bare_Front.webp)

**Figure 1:** Front side of the manufactured PCB before assembly.

### Bare PCB — Back

![Bare PCB Back](../06-PCB-Design/PCB_Bare_Back.webp)

**Figure 2:** Back side of the manufactured PCB before assembly.

### Assembled PCB — Front

![Assembled PCB Front](../06-PCB-Design/PCB_Assembled_Front.webp)

**Figure 3:** Front side of the completed microphone subsystem PCB.

### Assembled PCB — Back

![Assembled PCB Back](../06-PCB-Design/PCB_Assembled_Back.webp)

**Figure 4:** Back side of the completed microphone subsystem PCB.

---

## 7. Microcontroller Firmware Resources

### Final MPLAB X Project

The final MPLAB X project contains the microphone subsystem firmware used during final team integration.

The project includes:

- Fully commented C source code.
- MPLAB X project configuration.
- MCC-generated system files.
- ADC peripheral files.
- DAC peripheral files.
- UART peripheral files.
- Microcontroller pin configuration.
- Supporting generated firmware files.

The final firmware provides:

- 12-bit ADC microphone acquisition.
- 8-bit DAC conversion.
- Collection of 2,000 microphone samples.
- Minimum and maximum ADC tracking.
- Peak-to-peak amplitude calculation.
- Relative sound-level conversion from 1 to 100.
- Single-byte UART1 communication with the speaker subsystem.
- UART3 PuTTY debugging.
- PCB pushbutton and red LED functionality.
- Curiosity Nano pushbutton and yellow LED functionality.

DAC1 remains configured for RA2 in the final firmware. However, RA2 is not electrically connected to J3 pin 1 on the manufactured PCB.

The missing DAC connector connection does not affect the required UART1 communication with the speaker subsystem.

[Download Final Microphone Subsystem MPLAB X Project (ZIP)](../07-Microcontroller-Code/EGR304_JW_Microphone_FINAL.zip)

### Original Hardware Verification Project

The original firmware is retained for reference and documents the earlier individual hardware verification stage.

This version does not include the final peak-to-peak amplitude calculation and sound-level communication functionality.

[Download Original Hardware Verification Project (ZIP)](../07-Microcontroller-Code/Microphone_Lab.zip)

### Firmware Documentation

[View Final Microcontroller Code Documentation](../07-Microcontroller-Code/microcontroller-code.md)

---

## 8. Hardware V2.0 Resources

The Hardware V2.0 documentation describes proposed improvements identified during the design, manufacturing, assembly, and testing of the original microphone subsystem.

The proposed improvements include:

- Completing the DAC output connection to J3 pin 1.
- Improving voltage regulation efficiency.
- Separating microphone gain and bias adjustments.
- Improving analog signal quality.
- Improving PCB layout and assembly.
- Improving schematic and PCB design verification.

These recommendations have not been manufactured or tested.

[View Hardware V2.0 Documentation](../08-Hardware-V2/hardware-v2.md)

---

## 9. Mechanical CAD Resources

No separate mechanical CAD model was developed as part of the individual microphone subsystem.

The physical hardware design is documented through the KiCad PCB project, PCB layout files, and manufactured hardware photographs.

---

## 10. Development Software

| Software | Application |
|---|---|
| KiCad | Electrical schematic and PCB design |
| MPLAB X IDE | Microcontroller firmware development |
| XC8 Compiler | C source code compilation |
| MPLAB Code Configurator | Microcontroller peripheral configuration |
| PuTTY | Serial communication and debugging |
| Draw.io | Individual and team block diagrams |
| JLCDFM | PCB manufacturing file analysis |
| GitHub | Project file storage and version control |
| GitHub Pages | Engineering documentation website |
| Microsoft Excel | Power budget documentation and calculations |

---

## Project File Summary

| Project Resource | Status |
|---|---|
| Individual Block Diagram | Complete |
| Team Block Diagram | Available |
| Block Diagram Source Archive | Uploaded |
| Electrical Schematic | Complete |
| Component Selection | Complete |
| Bill of Materials | Complete |
| Final Power Budget | Complete |
| Final Power Budget Excel Workbook | Complete |
| Preliminary Power Budget Documentation | Archived |
| KiCad Project | Complete |
| Gerber Manufacturing Files | Complete |
| PCB Layout Documentation | Complete |
| Manufactured PCB Photographs | Complete |
| Final Microcontroller Firmware | Complete |
| Final MPLAB X Project | Complete |
| Individual Hardware Verification | Complete |
| Final Team Integration | Complete |
| Hardware V2.0 Recommendations | Documented |

---

## Conclusion

The resources provided on this page document the development of the microphone subsystem from preliminary design through manufacturing, assembly, firmware development, hardware verification, and final team integration.

The block diagrams, supporting source files, electrical design files, manufacturing files, final power budget workbook, and final MPLAB X project provide engineering resources necessary to review and continue development of the microphone subsystem.

The original preliminary power budget and hardware verification firmware are retained separately from the final project files to document the development process.

The final power budget calculations represent engineering estimates rather than measured operating current, regulator temperature, or power supply efficiency.

The manufactured microphone subsystem successfully completed individual hardware verification and UART communication with the speaker subsystem during final team integration.

---

## Related Documentation

- [Project Homepage](../index.md)
- [Block Diagram](../01-Block-Diagram/Block-Diagram.md)
- [Component Selection](../02-Component-Selection/Component-Selection.md)
- [Bill of Materials](../03-BOM/BOM.md)
- [Electrical Schematic](../04-Schematic/schematic.md)
- [Power Budget](../05-Power-Budget/Power-Budget.md)
- [PCB Design](../06-PCB-Design/pcb-design.md)
- [Microcontroller Code](../07-Microcontroller-Code/microcontroller-code.md)
- [Hardware V2.0](../08-Hardware-V2/hardware-v2.md)
