## Table of Contents
- [Overview](#overview)
- [Pin Layout](#pin-layout)
- [VGA Timings](#vga-timings)

## Overview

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

With these pins and the number of bits allocated, there can be 4096 different colors that can be shown on screen.

In order to properly output to the display, a VGA controller unit must be used within the FPGA. In order to do this, the proper timings for the desired resolution need to be set.

## VGA Timings

In order to understand the timings better, explaining and understanding how the Cathode Ray Tube (CRT) works is important. As an example of how it can be implement within SystemVerilog, see the example code belwo. Follow the next page for more information on how this works.

```systemverilog
module vga_controller(
    input clk_100MHz,   // from Basys 3
    input reset,        // system reset
    output video_on,    // ON while pixel counts for x and y and within display area
    output hsync,       // horizontal sync
    output vsync,       // vertical sync
    output p_tick,      // the 25MHz pixel/second rate signal, pixel tick
    output [9:0] x,     // pixel count/position of pixel x, max 0-799
    output [9:0] y      // pixel count/position of pixel y, max 0-524
    );
    
    // Based on VGA standards found at vesa.org for 640x480 resolution
    // Total horizontal width of screen = 800 pixels, partitioned  into sections
    parameter HD = 640;             // horizontal display area width in pixels
    parameter HF = 16;              // horizontal front porch width in pixels
    parameter HB = 48;              // horizontal back porch width in pixels
    parameter HR = 96;              // horizontal retrace width in pixels
    parameter HMAX = HD+HF+HB+HR-1; // max value of horizontal counter = 799
    // Total vertical length of screen = 525 pixels, partitioned into sections
    parameter VD = 480;             // vertical display area length in pixels 
    parameter VF = 10;              // vertical front porch length in pixels  
    parameter VB = 33;              // vertical back porch length in pixels   
    parameter VR = 2;               // vertical retrace length in pixels  
    parameter VMAX = VD+VF+VB+VR-1; // max value of vertical counter = 524   
```

[← Previous Page](https://github.com/MorphGamer/FPGAVideoGameConsole/wiki/FPGA-vs.-Microcontroller) [Next Page →](https://github.com/MorphGamer/FPGAVideoGameConsole/wiki/Cathode-Ray-Tube-%28CRT%29)

---

[↑ Back to Top](#table-of-contents)

---

### References

[1] https://digilent.com/reference/programmable-logic/basys-3/reference-manual#vga_port