# Car Black Box

## Overview
The Car Black Box is an Embedded C-based project developed using the PIC18F4580 microcontroller. It monitors vehicle parameters such as speed and gear changes, detects collision events, and stores event details with timestamps in external EEPROM for future reference.

## Features
- Monitors vehicle speed using ADC.
- Detects gear changes and collision events through a matrix keypad.
- Displays vehicle information and event logs on CLCD.
- Maintains real-time information using DS1307 RTC.
- Stores event details such as time, speed, and gear information in external EEPROM.
- Supports circular storage to overwrite older records when EEPROM memory is full.
- Provides menu options to view, download, and clear event logs.
- Allows the user to set RTC time using the keypad.
- Transfers stored event logs to a PC through UART.

## Hardware Components
- PIC18F4580 Microcontroller
- Matrix Keypad
- Character LCD (CLCD)
- Potentiometer
- DS1307 RTC
- External EEPROM

## Technologies Used
- Embedded C
- PIC18F4580
- ADC
- I2C Protocol
- UART Communication
- GPIO
- Timers
- MPLAB X IDE
- XC8 Compiler

## Working Principle
1. The potentiometer is used to simulate vehicle speed, which is read through the ADC.
2. Keypad inputs simulate gear changes and collision events.
3. The DS1307 RTC provides the current time.
4. When an event occurs, its time, speed, and event details are stored in external EEPROM.
5. The CLCD displays vehicle information and provides menu navigation.
6. The user can view stored logs on the LCD or download them to a PC using UART.
7. Circular storage is implemented to overwrite older records when the allocated EEPROM memory becomes full.

## Applications
- Vehicle event monitoring systems.
- Basic automotive data logging.
- Embedded system learning and peripheral interfacing.
