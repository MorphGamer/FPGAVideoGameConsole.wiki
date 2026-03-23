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
- **Prototyping:** FPGAs can help prototype an ASIC (Application-Specific Integrated Circuit) Design. [2]

## Microcontroller

A microcontroller is a compact system-on-a-chip (SoC) which includes a processor, memory, input/output, peripherals, etc. within a single IC chip. Unlike an FPGA this IC chip is fixed once it has been manufactured. It typically uses either C or C++ to execute instructions.

### Advantages of Microcontroller
- **Sequential Processing:** A microcontroller executes instructions sequentially. In other words, it executes instructions line-by-line rather than all at the same time.
- **Instruction Set:** Depending on how the Microcontroller was manufactured, they follow a specific instruction set such as ARM Cortex-M, RISC-V, among others. [3]
- **Low Power Consumption:** Unlike FPGAs, microcontrollers consume less power, which can make them ideal for wearable applications such as a smartwatch in order to retain a longer battery life.
- **Cost:** They are typically cheaper than an FPGA.

## Similarities

- Both are designed to interact with sensors with a communication protocol such as I2C, SPI.
- Both can be used in embedded systems depending on the application.

## Differences

- FPGAs are programmed at the hardware level.
- Microcontrollers are programmed at the software level.
- Due to their reprogrammable nature, FPGAs are much more flexible than a microcontroller in order to reroute high-speed data.
- Microcontrollers consume less power than FPGAs.
- FPGAs do not rely on a fixed instruction set. [4]

## Why FPGA was Chosen

An FPGA was chosen for this project because the goal was to develop a retro-style videogame in order to serve as a teaching aid. The project will leverage the benefits of FPGA implementation in order to demonstrate digital logic concepts, with a focus on real-time rendering and low-latency user input. This will ultimately create a complete and reproducible video game console experience.

[← Previous Page](https://github.com/MorphGamer/FPGAVideoGameConsole/wiki/Controller-Joystick-Communication-Protocol) [Next Page →](https://github.com/MorphGamer/FPGAVideoGameConsole/wiki/VGA-%28Video-Graphics-Array%29)

---

[↑ Back to Top](#table-of-contents)

---

### References

[1] https://digilent.com/shop/basys-3-amd-artix-7-fpga-trainer-board-recommended-for-introductory-users/

[2] https://www.geeksforgeeks.org/computer-organization-architecture/difference-between-fpga-and-microcontroller/

[3] https://www.mclpcb.com/blog/fpga-vs-microcontroller/

[4] https://www.wevolver.com/article/fpga-vs-microcontroller