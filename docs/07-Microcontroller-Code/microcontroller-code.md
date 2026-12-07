---
title: Microcontroller Code
tags:
- Microcontroller
- Firmware
- PIC18F57Q43
- UART
- ADC
- DAC
---

# Microcontroller Code — Microphone Subsystem

**EGR 304 | Team 203 | Joseph White**

**Updated: December 7, 2026**

## Overview

The microphone subsystem uses the Microchip PIC18F57Q43 Curiosity Nano to acquire, process, and transmit microphone signal information for the automated cat-toy system.

The final firmware reads the amplified and filtered microphone signal, calculates its peak-to-peak amplitude, converts the amplitude into a relative sound level between 1 and 100, and transmits the calculated value to Stellan's speaker subsystem.

The firmware also maintains the individual hardware verification functions and provides serial debugging through PuTTY.

---

## Software Development Tools

| Software | Purpose |
|---|---|
| MPLAB X IDE | Firmware development and programming |
| XC8 Compiler | C source code compilation |
| MPLAB Code Configurator (MCC) | Peripheral and pin configuration |
| PuTTY | Serial communication and debugging |
| Curiosity Nano Debugger | Microcontroller programming and hardware verification |

---

## Microcontroller Configuration

| Parameter | Configuration |
|---|---|
| Microcontroller | PIC18F57Q43 |
| Development Board | Curiosity Nano |
| System Clock | 64 MHz |
| Programming Language | C |
| ADC Resolution | 12-bit |
| ADC Range | 0–4095 |
| DAC Resolution | 8-bit |
| DAC Range | 0–255 |
| Samples per Measurement | 2,000 |
| Sound-Level Range | 1–100 |
| Team Communication | UART1 |
| Serial Debugging | UART3 |

---

## Pin Assignments

| Pin | MCC Function | Direction | Purpose |
|---|---|---|---|
| RA0 | ANA0 | Analog Input | Conditioned microphone signal |
| RA1 | INT_OUT | Digital Output | Reserved interrupt output |
| RA2 | DAC1OUT | Analog Output | DAC signal reconstruction |
| RC6 | UART1 TX | Output | Team communication |
| RC7 | UART1 RX | Input | UART1 receive |
| RF0 | UART3 TX | Output | PuTTY debugging |
| RF1 | UART3 RX | Input | UART3 receive |
| RD1 | BUTTON | Digital Input | PCB pushbutton |
| RD2 | RED_LED | Digital Output | PCB red LED |
| RB4 | NANO_BUTTON | Digital Input | Curiosity Nano pushbutton |
| RF3 | NANO_LED | Digital Output | Curiosity Nano yellow LED |

RA1 is initialized LOW and is not used for final team communication.

RA2 is configured for DAC operation in the firmware. However, the manufactured PCB does not route RA2 to J3 pin 1, which is labeled DAC_OUT.

This hardware limitation does not affect the UART1 communication required for final team integration.

RB7 was configured as UART2 RX in MCC but was not required by the final microphone communication firmware.

---

## Firmware Functionality

The final firmware performs the following operations:

1. Initializes the microcontroller and MCC-generated peripherals.
2. Checks the PCB pushbutton and controls the red LED.
3. Checks the onboard Nano pushbutton and controls the yellow LED.
4. Reads the amplified microphone signal using the 12-bit ADC.
5. Converts the ADC reading into an 8-bit DAC value.
6. Updates the minimum and maximum ADC readings.
7. Collects 2,000 microphone samples.
8. Calculates the peak-to-peak microphone signal amplitude.
9. Converts the amplitude into a relative sound level between 1 and 100.
10. Transmits the calculated sound level through UART1.
11. Displays measurement information through UART3 in PuTTY.
12. Resets the sampling window and repeats the process.

---

## Analog-to-Digital Conversion

The amplified and filtered microphone signal enters the microcontroller through RA0.

The 12-bit ADC converts the analog input voltage into a numerical value between 0 and 4095.

The firmware selects the ADC channel, starts the conversion, waits for completion, and retrieves the result.

```c
ADC_ChannelSelect(ADC_CHANNEL_ANA0);

ADC_ConversionStart();

while (!ADC_IsConversionDone());

analog_in = ADC_ConversionResultGet();
```

The ADC reading is used for both DAC conversion and microphone amplitude measurement.

---

## Digital-to-Analog Conversion

The microcontroller contains an 8-bit DAC.

Because the ADC produces a 12-bit value, the ADC reading must be reduced to an 8-bit value before being supplied to the DAC.

This conversion is performed by shifting the ADC reading four bits to the right.

```c
analog_out = analog_in >> 4;

DAC1_SetOutput(analog_out);
```

The mathematical relationship is:

$$
DAC=\left\lfloor\frac{ADC}{16}\right\rfloor
$$

| ADC Reading | DAC Reading |
|---:|---:|
| 0 | 0 |
| 1024 | 64 |
| 2048 | 128 |
| 3072 | 192 |
| 4095 | 255 |

The DAC functionality was retained from the individual hardware verification firmware.

The final team communication does not depend on the DAC output.

---

## Microphone Amplitude Measurement

The amplified microphone signal contains a DC bias that allows the alternating microphone waveform to remain within the ADC input voltage range.

A single ADC reading does not directly represent the loudness of the detected sound.

Instead, the firmware records the minimum and maximum ADC readings across a sampling window of 2,000 samples.

```c
if (analog_in < adc_min)
{
    adc_min = analog_in;
}

if (analog_in > adc_max)
{
    adc_max = analog_in;
}
```

After collecting 2,000 samples, the peak-to-peak amplitude is calculated.

$$
A_{pp}=ADC_{max}-ADC_{min}
$$

Where:

- $A_{pp}$ is the peak-to-peak amplitude in ADC counts.
- $ADC_{max}$ is the highest ADC reading in the sampling window.
- $ADC_{min}$ is the lowest ADC reading in the sampling window.

A smaller amplitude generally represents a quieter sound, while a larger amplitude represents a louder sound.

Calculating the difference between the maximum and minimum readings removes the effect of a constant DC bias.

---

## Sound-Level Calculation

The team required the microphone subsystem to transmit a numerical sound level between 1 and 100.

The measured amplitude is converted into this range using:

$$
L=1+\left\lfloor\frac{99A_{pp}}{4095}\right\rfloor
$$

Where:

- $L$ is the calculated relative sound level.
- $A_{pp}$ is the measured peak-to-peak ADC amplitude.
- 4095 is the maximum possible 12-bit ADC amplitude.
- 99 represents the difference between the minimum and maximum sound-level values.

The calculation is implemented in C as:

```c
sound_level = 1 +
    ((uint32_t)amplitude * 99 / 4095);
```

The amplitude is converted to a 32-bit unsigned integer before multiplication to prevent arithmetic overflow.

### Example Sound-Level Calculations

| Peak-to-Peak Amplitude | Calculated Sound Level |
|---:|---:|
| 0 | 1 |
| 30 | 1 |
| 638 | 16 |
| 1024 | 25 |
| 2048 | 50 |
| 3072 | 75 |
| 4095 | 100 |

The calculated sound level is a relative measurement of microphone signal amplitude.

It is not a calibrated sound pressure level or decibel measurement.

---

## UART1 — Team Communication

UART1 is used to transmit the calculated microphone sound level to Stellan's speaker subsystem.

### UART1 Configuration

| Parameter | Configuration |
|---|---|
| Peripheral | UART1 |
| Baud Rate | 9600 |
| Data Bits | 8 |
| Parity | None |
| Stop Bits | 1 |
| Flow Control | None |
| Transmit Pin | RC6 |
| Receive Pin | RC7 |
| Message Size | 1 byte |
| Minimum Message Value | 1 |
| Maximum Message Value | 100 |

### Physical Connections

| Microphone Connector | Signal | Purpose |
|---|---|---|
| J3 Pin 3 | UART_TX | Transmits sound level to speaker subsystem |
| J3 Pin 4 | UART_RX | Available receive connection |
| J3 Pin 8 | GND | Common communication ground |

The final microphone-to-speaker communication uses J3 pin 3 and J3 pin 8.

### Message Structure

The microphone subsystem transmits a single numerical byte containing the calculated sound level.

The transmitted value is not an ASCII character string.

| Sound Level | Decimal Byte Value | Hexadecimal Byte Value |
|---:|---:|---|
| 1 | 1 | 0x01 |
| 16 | 16 | 0x10 |
| 25 | 25 | 0x19 |
| 50 | 50 | 0x32 |
| 75 | 75 | 0x4B |
| 100 | 100 | 0x64 |

The firmware checks whether UART1 is ready before transmitting the calculated value.

```c
if (UART1_IsTxReady())
{
    UART1_Write(sound_level);
}
```

Stellan's microcontroller receives the numerical byte and interprets it as an integer representing the microphone sound level.

A new sound-level measurement is calculated after each sampling window of 2,000 ADC samples.

---

## UART3 — PuTTY Debugging

UART3 provides serial debugging independently of UART1 team communication.

MCC redirects standard input/output functions to UART3, allowing the firmware to use `printf()` to display microphone measurements in PuTTY.

### UART3 Configuration

| Parameter | Configuration |
|---|---|
| Peripheral | UART3 |
| Baud Rate | 9600 |
| Data Bits | 8 |
| Parity | None |
| Stop Bits | 1 |
| Flow Control | None |
| Transmit Pin | RF0 |
| Receive Pin | RF1 |
| Standard I/O Redirection | Enabled |

### Debugging Output

| Displayed Value | Description |
|---|---|
| ADC | Current 12-bit microphone reading |
| DAC | Current converted 8-bit value |
| MIN | Minimum ADC reading in the sampling window |
| MAX | Maximum ADC reading in the sampling window |
| AMP | Calculated peak-to-peak amplitude |
| LEVEL | Calculated relative sound level |

The debugging output is generated using:

```c
printf("ADC: %u | DAC: %u | MIN: %u | MAX: %u | "
       "AMP: %u | LEVEL: %u\r\n",
       (unsigned int)analog_in,
       (unsigned int)analog_out,
       (unsigned int)adc_min,
       (unsigned int)adc_max,
       (unsigned int)amplitude,
       (unsigned int)sound_level);
```

Using separate UART peripherals allows microphone measurements to be monitored without inserting debugging text into the team communication data stream.

---

## Pushbutton and LED Functionality

The final firmware retains the individual hardware verification functions.

### PCB Pushbutton and Red LED

The PCB pushbutton is connected to RD1 and is active-low.

The PCB red LED is connected to RD2 and is active-high.

When the pushbutton is pressed, the red LED turns on.

When the pushbutton is released, the red LED turns off.

### Curiosity Nano Pushbutton and Yellow LED

The onboard Curiosity Nano pushbutton is connected to RB4.

The onboard yellow LED is connected to RF3 and is active-low.

When the onboard pushbutton is pressed, the yellow LED turns on.

When the pushbutton is released, the yellow LED turns off.

| Input | Output | Pressed State | Released State |
|---|---|---|---|
| PCB Pushbutton — RD1 | Red LED — RD2 | ON | OFF |
| Nano Pushbutton — RB4 | Yellow LED — RF3 | ON | OFF |

These functions operate independently of the microphone amplitude calculation and UART communication.

---

## Final Firmware Source Code

The following C code implements the final microphone subsystem functionality.

The complete MPLAB X project, including the original fully commented source code and MCC-generated peripheral files, is available in the Project Files section.

```c
#include "mcc_generated_files/system/system.h"
#include "mcc_generated_files/adc/adc.h"
#include "mcc_generated_files/dac/dac1.h"
#include "mcc_generated_files/uart/uart1.h"
#include <stdint.h>
#include <stdio.h>

/*
 * EGR 304 - Embedded Systems Design
 * Joseph White - Team 203
 * Microphone Subsystem
 *
 * Microcontroller: PIC18F57Q43 Curiosity Nano
 *
 * Program Functions:
 * 1. Read the amplified analog microphone signal.
 * 2. Convert the analog signal into a 12-bit digital value.
 * 3. Output the microphone signal through the 8-bit DAC.
 * 4. Calculate the microphone signal amplitude.
 * 5. Convert the amplitude into a sound level from 1-100.
 * 6. Transmit the sound level to Stellan using UART1.
 * 7. Display microphone readings in PuTTY using UART3.
 * 8. Maintain PCB and Nano button/LED functionality.
 *
 * Pin Assignments:
 * RA0 - Microphone analog input (ADC)
 * RA1 - Digital interrupt output
 * RA2 - Analog output (DAC)
 * RC6 - UART1 TX (Team communication)
 * RC7 - UART1 RX
 * RF0 - UART3 TX (PuTTY)
 * RF1 - UART3 RX
 * RD1 - PCB pushbutton
 * RD2 - PCB red LED
 * RB4 - Nano pushbutton
 * RF3 - Nano yellow LED
 *
 * UART Communication:
 * Baud Rate: 9600
 * Data Bits: 8
 * Parity: None
 * Stop Bits: 1
 */

int main(void)
{
    // VARIABLE DECLARATIONS

    adc_result_t analog_in = 0;
    uint8_t analog_out = 0;
    uint16_t counter = 0;
    uint16_t adc_min = 4095;
    uint16_t adc_max = 0;
    uint16_t amplitude = 0;
    uint8_t sound_level = 1;

    // SYSTEM INITIALIZATION

    SYSTEM_Initialize();

    ADC_Initialize();

    RED_LED_SetLow();

    NANO_LED_SetHigh();

    INT_OUT_SetLow();

    // MAIN PROGRAM LOOP

    while (1)
    {
        // PCB PUSHBUTTON AND RED LED

        if (BUTTON_GetValue() == 0)
        {
            RED_LED_SetHigh();
        }
        else
        {
            RED_LED_SetLow();
        }

        // NANO PUSHBUTTON AND YELLOW LED

        if (NANO_BUTTON_GetValue() == 0)
        {
            NANO_LED_SetLow();
        }
        else
        {
            NANO_LED_SetHigh();
        }

        // MICROPHONE ANALOG-TO-DIGITAL CONVERSION

        ADC_ChannelSelect(ADC_CHANNEL_ANA0);

        ADC_ConversionStart();

        while (!ADC_IsConversionDone());

        analog_in = ADC_ConversionResultGet();

        // DIGITAL-TO-ANALOG CONVERSION

        analog_out = analog_in >> 4;

        DAC1_SetOutput(analog_out);

        // MICROPHONE AMPLITUDE MEASUREMENT

        if (analog_in < adc_min)
        {
            adc_min = analog_in;
        }

        if (analog_in > adc_max)
        {
            adc_max = analog_in;
        }

        // SAMPLE COUNTER

        counter++;

        if (counter >= 2000)
        {
            counter = 0;

            // CALCULATE PEAK-TO-PEAK AMPLITUDE

            amplitude = adc_max - adc_min;

            // SCALE AMPLITUDE FROM 1 TO 100

            sound_level = 1 +
                ((uint32_t)amplitude * 99 / 4095);

            // UART1 - COMMUNICATION WITH STELLAN

            if (UART1_IsTxReady())
            {
                UART1_Write(sound_level);
            }

            // UART3 - PUTTY DEBUGGING

            printf("ADC: %u | DAC: %u | MIN: %u | MAX: %u | "
                   "AMP: %u | LEVEL: %u\r\n",
                   (unsigned int)analog_in,
                   (unsigned int)analog_out,
                   (unsigned int)adc_min,
                   (unsigned int)adc_max,
                   (unsigned int)amplitude,
                   (unsigned int)sound_level);

            // RESET SAMPLING WINDOW

            adc_min = 4095;
            adc_max = 0;
        }
    }

    return 0;
}
```

---

## Firmware Development and Improvements

The original individual hardware verification firmware focused on reading the microphone signal, converting ADC readings into DAC values, transmitting microphone information, and verifying the pushbutton and LED functions.

The final firmware was expanded to meet the communication requirements of the automated cat-toy system.

| Improvement | Purpose |
|---|---|
| Minimum ADC tracking | Records the lowest microphone reading |
| Maximum ADC tracking | Records the highest microphone reading |
| Peak-to-peak amplitude calculation | Reduces the effect of constant DC bias |
| Sound-level scaling | Provides the team-required range of 1–100 |
| Separate UART communication | Separates team data from debugging text |
| Expanded PuTTY output | Displays additional microphone measurement information |
| Sampling window reset | Allows the measured sound level to decrease after a loud sound stops |

The final firmware retains the original hardware verification functions while providing the additional signal processing required for team integration.

---

## Hardware Verification

Individual subsystem hardware verification was demonstrated in person with the instructor on November 25, 2026.

The verification included microphone signal acquisition, ADC and DAC firmware operation, serial debugging, and pushbutton and LED functionality.

Additional firmware testing was performed during final team integration.

### Microphone Measurement Results

During microphone testing, the following representative amplitude and sound-level readings were observed.

| Test Condition | Peak-to-Peak ADC Amplitude | Calculated Sound Level |
|---|---:|---:|
| Quiet environment | 30 | 1 |
| Louder sound | 638 | 16 |

The results demonstrate that the calculated sound level increases as the measured microphone signal amplitude increases.

These measurements represent relative microphone responses and are not calibrated decibel measurements.

---

## Final Team Integration

The microphone subsystem was successfully connected to Stellan's speaker subsystem using UART1.

The microphone subsystem transmitted a single numerical byte representing the calculated sound level.

The speaker subsystem received the microphone data and used it as part of the automated cat-toy system operation.

The final microphone firmware met the team's communication requirements without requiring the speaker subsystem to process raw ADC readings or debugging text.

| Verification Item | Status |
|---|---|
| Microphone signal acquisition | Complete |
| ADC signal processing | Complete |
| DAC firmware functionality | Complete |
| Peak-to-peak amplitude calculation | Complete |
| Sound-level conversion | Complete |
| PCB pushbutton and LED | Complete |
| Nano pushbutton and LED | Complete |
| UART3 PuTTY debugging | Complete |
| UART1 team communication | Complete |
| Final team integration | Complete |

---

## Project Files

### Final MPLAB X Project

The final MPLAB X project contains the microphone subsystem firmware, original commented C source code, MCC-generated peripheral files, and project configuration files.

This is the final firmware used for team communication and subsystem integration.

[Download Final Microphone Subsystem MPLAB X Project (ZIP)](EGR304_JW_Microphone_FINAL.zip)

### Original Hardware Verification Project

The original MPLAB X project is retained for reference and documents the earlier individual hardware verification firmware.

This version does not contain the final peak-to-peak amplitude calculation and sound-level communication functionality.

[Download Original Hardware Verification Project (ZIP)](Microphone_Lab.zip)

---

## Conclusion

The final microphone subsystem firmware successfully combines analog signal acquisition, digital signal processing, DAC conversion, pushbutton and LED control, serial debugging, and team communication.

The firmware processes 2,000 ADC samples to determine the peak-to-peak microphone signal amplitude and converts the result into a relative sound level between 1 and 100.

UART1 transmits the calculated sound level to the speaker subsystem, while UART3 provides independent debugging information through PuTTY.

The final firmware successfully supported individual hardware verification and final team integration for the automated cat-toy project.

**Status: Firmware Development Complete — Individual Hardware Verification Complete — Final Team Integration Complete.**

---

## Related Documentation

- [Block Diagram](../01-Block-Diagram/Block-Diagram.md)
- [Component Selection](../02-Component-Selection/Component-Selection.md)
- [Bill of Materials](../03-BOM/BOM.md)
- [Electrical Schematic](../04-Schematic/schematic.md)
- [Power Budget](../05-Power-Budget/Power-Budget.md)
- [PCB Design](../06-PCB-Design/pcb-design.md)
