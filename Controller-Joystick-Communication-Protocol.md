## Table of Contents
- [Introduction](#introduction)
- [Requirements](#requirements)
- [Functionality](#functionality)
- [Installation](#installation)
- [Documentation](#documentation)

## Introduction

All of the info listed here can be found [here.](https://digilent.com/reference/pmod/pmodjstk2/reference-manual)

The joystick that is utilized for this project has the functionality of a trigger button, two-axis joystick on a center button, and a programmable RGB LED that is able to output 24-bit color. For this game, the only function that will be used is the two-axis joystick. 

The joystick uses two potentiometers that changes the output voltage measured by the 10-bit ADC located within the embedded microcontroller of the joystick itself.

The typical recommended operating voltage should be around 3.3V

## Communicating with the Joystick

The joystick communicates with the FPGA board using the SPI protocol with SPI Mode 0. There are mainly two types of data packets that one can use to program the joystick. These are the Standard Data Packet or an Extended Data Packet.

### Standard Data Packet

The Standard data Packet contains five bits of data.

## Functionality

## Installation

## Documentation

[Next Page →](https://github.com/MorphGamer/FPGAVideoGameConsole/wiki/FPGA-vs.-Microcontroller)

### References

1. https://digilent.com/reference/pmod/pmodjstk2/reference-manual

---

[↑ Back to Top](#table-of-contents)

---