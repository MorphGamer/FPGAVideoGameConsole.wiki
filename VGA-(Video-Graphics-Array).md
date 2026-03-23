## Table of Contents
- [Introduction](#introduction)
- [Requirements](#requirements)
- [Functionality](#functionality)
- [Installation](#installation)
- [Documentation](#documentation)

## Introduction

The amount of colors and pixels that the VGA port can display to a monitor are dependent on the capabilities of the FPGA board. For the Basys 3, it has a 12-bit VGA output that is able to handle 4-bits per color. In order to accomplish this, the Basys 3 uses 14 FPGA signals to create a VGA output with all RGB colors and Horizontal Sync and Vertical Sync for the display. [1]

## Pin Layout

Each of the pins are used in the following manner:

- Pin 1: Red
- Pin 2: Green
- Pin 3: Blue
- Pin 4: Not Used
- Pins 5-10: Ground
- Pins 11-12: Not Used
- Pins 13: Horizontal Sync
- Pins 14: Vertical Sync
- Pin  15: Not Used

## Functionality

## Installation

## Documentation

[← Previous Page](https://github.com/MorphGamer/FPGAVideoGameConsole/wiki/FPGA-vs.-Microcontroller) [Next Page →](https://github.com/MorphGamer/FPGAVideoGameConsole/wiki/Cathode-Ray-Tube-%28CRT%29)

---

[↑ Back to Top](#table-of-contents)

---

### References

[1] https://digilent.com/reference/programmable-logic/basys-3/reference-manual#vga_port

[2] https://www.microchip.com/en-us/product/pic16f1618