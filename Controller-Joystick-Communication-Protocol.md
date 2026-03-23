## Table of Contents
- [Introduction](#introduction)
- [Communicating with the Joystick](#communicating-with-the-joystick)
- [Timing](#timing)
- [Commands](#commands)

## Introduction

All of the info listed here can be found [here.](https://digilent.com/reference/pmod/pmodjstk2/reference-manual) [1]<ref name="multiple">Remember that when you refer to the same footnote multiple times, the text from the first reference is used.</ref>

The joystick that is utilized for this project has the functionality of a trigger button, two-axis joystick on a center button, and a programmable RGB LED that is able to output 24-bit color. For this game, the only function that will be used is the two-axis joystick. 

The joystick uses two potentiometers that changes the output voltage measured by the 10-bit ADC located within the embedded microcontroller of the joystick itself.

The typical recommended operating voltage should be around 3.3V

## Communicating with the Joystick

The joystick communicates with the FPGA board using the SPI protocol with SPI Mode 0. There are mainly two types of data packets that one can use to program the joystick. These are the Standard Data Packet or an Extended Data Packet.

- Standard Data Packet

The Standard data Packet contains five bytes of data. The Most Significant Byte (MSB) is designated to the command that one would either set or receive information from the joystick. The following four bytes can be used to set any interval values such as the calibration or RGB LED. On the other hand, a user may send a zero for the 1st MSB and 4 dummy bytes in order to receive the standard 5 bytes of data.

- Extended Data Packet

The Extended Data Packet/Protocol adds on an extra byte or two at the Least Significant Byte (LSB) to the standard data packet in order to allows for more data to be obtained. Some examples include checking the status of the module itself, or obtaining the current calibration values. Using the LSB, one can set both the X and Y-Axis positions for the joystick to be inverted. This would be a good example in case there was a flight sim game where traditionally, the Y-Axis is inverted in order to simulate the control stick of an airplane.

For the X-Axis, tilting the joystick to the left represents a value of 0 whereas tilting to the right represents a value of 1023. This relates to the 10-bits that the ADC can reliably measure. On a similar note, tilting the joystick down for the Y-Axis has a value of 0 whereas tilting it up represents a value of 1023.

## Timing

In order to properly transmit the data, the embedded [PIC16F1618](https://www.microchip.com/en-us/product/pic16f1618) microcontroller needs to have very strict timing requirements [2]. Since the SPI protocol is Active Low, At least 15μs must pass before sending any data when the "Chip Select" line is changed from high to low. Once all data is transferred, when the "Chip Select" is set to high, at least 25μs need to pass before it can be lowered again to send data and initiate once more.

## Commands

There are many commands that can be used for the joystick. Here are just a few examples.

### cmdSetInversion (0x88) -> [1|0|0|0|1|0|INVX|INVY]

inverts the X-Axis and/or Y-Axis of the joystick.

- INVX

1 = Enable X-axis Inversion

0 = Disable X-axis Inversion

- INVY

1 = Enable Y-axis Inversion

0 = Disable Y-axis Inversion

### cmdSetLed (0x80) -> [1|0|0|0|0|0|IGNORED|LEDST]

Turn the Green LED on or off.

- LEDST: Green LED On/Off State

1 = Turn on LED

0 = Turn off LED

- IGNORED: Ignored Bit

[Next Page →](https://github.com/MorphGamer/FPGAVideoGameConsole/wiki/FPGA-vs.-Microcontroller)

---

[↑ Back to Top](#table-of-contents)

---

### References

[1] https://digilent.com/reference/pmod/pmodjstk2/reference-manual

[2] https://www.microchip.com/en-us/product/pic16f1618

<html>
<body>
<!--StartFragment-->
<references /> |  
-- | --


<br class="Apple-interchange-newline"><!--EndFragment-->
</body>
</html>