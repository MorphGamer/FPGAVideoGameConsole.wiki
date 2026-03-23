While a microcontroller and an FPGA board look similar at first glance, they serve different purposes. There are many reasons why an FPGA was chosen instead of a microcontroller for this project. These are outlined below.

## Table of Contents
- [FPGA](#FPGA)
- [Microcontroller](#microcontroller)
- [Similarities](#similarities)
- [Differences](#differences)
- [Why FPGA was Chosen](#why-fpga-was-chosen)

## FPGA

A Field-Programmable Gate Array (FPGA) is unique in the sense that once the board has been manufactured, it can be reprogrammed. The chip that is contained within these boards have thousands of logic units. In the case of the Basys 3, it contains 33,280 logic cells in 5200 slices (in which each slice contains four 6 Look-Up Tables [LUTs] and 8 flip-flops) [1]. Rather than using the C programming language, these use a Hardware Description Language (HDL) that is either VHDL or SystemVerilog.

### Advantages of FPGA
- **Parallel Processing:** Rather than a microcontroller who executes instructions sequentially, FPGAs execute instructions in parallel. This helps speed up that task that would otherwise be slower on a microcontroller.
- **Low Latency:** Due to the parallel processing and hardware-level programming, FPGAs can minimize any delays that may occur.
- **Prototyping:** FPGAs can help prototype an ASIC (Application-Specific Integrated Circuit) Design.

## Microcontroller

## Similarities

## Differences

## Why FPGA was Chosen

[← Previous Page](https://github.com/MorphGamer/FPGAVideoGameConsole/wiki/Controller-Joystick-Communication-Protocol) [Next Page →](https://github.com/MorphGamer/FPGAVideoGameConsole/wiki/VGA-%28Video-Graphics-Array%29)

---

[↑ Back to Top](#table-of-contents)

---

### References

[1] https://digilent.com/shop/basys-3-amd-artix-7-fpga-trainer-board-recommended-for-introductory-users/

[2] https://www.microchip.com/en-us/product/pic16f1618