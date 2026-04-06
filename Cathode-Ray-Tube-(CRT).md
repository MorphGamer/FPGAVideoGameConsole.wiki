## Table of Contents
- [Modern Displays act like a CRT](#modern-displays-act-like-a-crt)
- [How a CRT Works](#how-a-crt-works)
- [VGA Timings](#vga-timings)
- [Code Snippet](#code-snippet)

## Modern Displays act like a CRT

While not in use anymore, in order modern displays to work with HDMI or DisplayPort, they essentially have to preserve the backwards compatibility of how the VGA used to work. In other words, the manner in which images are drawn on screen today is still similar to how CRTs used to display images back then. Even though the images are now digital, they are still in essence drawn like a CRT display would handle them.

## How a CRT Works

A CRT draws an image line-by-line with the electron gun that is located inside the display. However, the electron gun isn't only displaying the viewable screen resolution. In order to stay in sync with itself, it also draws an extra unviewable portion called the blanking interval. Within this blanking interval, signal syncs up with itself. The vertical front/back porch and horizontal back/porch are responsible for maintaining a stable image and drawing "pixels" within the active (viewable) area. The Horizontal Sync denotes a line that has been drawn completely whereas a vertical sync denotes that an entire frame has been drawn. With both the porch and sync, the CRT is able to ensure that the image is stable, centered, and not distorted. [1]

Since all of this takes places outside of the viewable area, this is normally where any extra information is processed such as Closed Captions on top of the image being synced up.

The corporation that normally places the standards for all of these timings is typically [VESA](https://vesa.org/).

While not required, this is a great video to have a deeper understanding of [how CRTs work](https://www.youtube.com/watch?v=l4UgZBs7ZGo).

## VGA Timings

Now that there a baseline understanding of how CRTs work, it is much easier to understanding the meaning behind all of these timings. For this project a resolution of 640x480 will be used. The reason for this is that this was a typical resolution used for VGA.

All of the info for the VGA timings can be found here [2].

A pixel clock of 25.2MHz will be used. The reason for this is that this will grant a refresh rate of exactly 60Hz rather than 59.5Hz at 25MHz.

For Horizontal Timings:

- Display area in pixels: 640
- Front Porch: 16
- Back Porch: 48
- Retrace Width: 96
- Maximum value of Horizontal counter: 799

For Vertical Timings:

- Display area in pixels: 480
- Front Porch: 10
- Back Porch: 33
- Retrace Width: 2
- Maximum value of Horizontal counter: 524

## Code Snippet

> [!TIP]
> 
> Here is an example of how the above VGA timings can be implemented within SystemVerilog:
> 
> ```systemverilog
> module vga_controller(
>     input clk_100MHz,   // from Basys 3
>     input reset,        // system reset
>     output video_on,    // ON while pixel counts for x and y and within display area
>     output hsync,       // horizontal sync
>     output vsync,       // vertical sync
>     output p_tick,      // the 25MHz pixel/second rate signal, pixel tick
>     output [9:0] x,     // pixel count/position of pixel x, max 0-799
>     output [9:0] y      // pixel count/position of pixel y, max 0-524
>     );
>     
>     // Based on VGA standards found at vesa.org for 640x480 resolution
>     // Total horizontal width of screen = 800 pixels, partitioned  into sections
>     parameter HD = 640;             // horizontal display area width in pixels
>     parameter HF = 16;              // horizontal front porch width in pixels
>     parameter HB = 48;              // horizontal back porch width in pixels
>     parameter HR = 96;              // horizontal retrace width in pixels
>     parameter HMAX = HD+HF+HB+HR-1; // max value of horizontal counter = 799
>     // Total vertical length of screen = 525 pixels, partitioned into sections
>     parameter VD = 480;             // vertical display area length in pixels 
>     parameter VF = 10;              // vertical front porch length in pixels  
>     parameter VB = 33;              // vertical back porch length in pixels   
>     parameter VR = 2;               // vertical retrace length in pixels  
>     parameter VMAX = VD+VF+VB+VR-1; // max value of vertical counter = 524   
> ```

> [!TIP]
> 
> In order to implement both the horizontal and vertical counter for the image to display on a monitor, something like this could be done:
> 
> ```systemverilog
>     // Register Control
>     always @(posedge clk_100MHz or posedge reset)
>         if(reset) begin
>             v_count_reg <= 0;
>             h_count_reg <= 0;
>             v_sync_reg  <= 1'b0;
>             h_sync_reg  <= 1'b0;
>         end
>         else begin
>             v_count_reg <= v_count_next;
>             h_count_reg <= h_count_next;
>             v_sync_reg  <= v_sync_next;
>             h_sync_reg  <= h_sync_next;
>         end
>          
>     //Logic for horizontal counter
>     always @(posedge w_25MHz or posedge reset)      // pixel tick
>         if(reset)
>             h_count_next = 0;
>         else
>             if(h_count_reg == HMAX)                 // end of horizontal scan
>                 h_count_next = 0;
>             else
>                 h_count_next = h_count_reg + 1;         
>   
>     // Logic for vertical counter
>     always @(posedge w_25MHz or posedge reset)
>         if(reset)
>             v_count_next = 0;
>         else
>             if(h_count_reg == HMAX)                 // end of horizontal scan
>                 if((v_count_reg == VMAX))           // end of vertical scan
>                     v_count_next = 0;
>                 else
>                     v_count_next = v_count_reg + 1;
> ```

Both the horizontal and vertical counter need to be contained within a flip-flop that will be able to sync at the rising edge of the clock.

### Horizontal Counter

For the Horizontal Counter, whenever the clock is reset, one sets the next horizontal counter to 0. Else, if the register that holds the horizontal counter is at its maximum value (including the front and back porch), then the next horizontal counter is set to 0. Else, it is incremented by 1 from the horizontal counter register that is moving from right to left.

### Vertical Counter

In a similar note, For the Vertical Counter, whenever the clock is reset, one sets the next vertical counter to 0. Else, if the register that holds the horizontal counter is at its maximum value (including the front and back porch), then when the register that holds the vertical counter is at its maximum value, then the next vertical counter it set to 0. Else, it is incremented by 1 from the vertical counter register that is moving from top to bottom.

The vertical counter is a little more involved, but essentially, the vertical counter will only increment by 1 once the horizontal counter has reached its max value (or resolution) to the right most value. Only then will the vertical counter increment by 1 and thus draw the next line.

Once the vertical and horizontal counter have reached the bottom right corner of the image, will they jump back to the top left of the image in order to repeat the process and draw the next frame.

[← Previous Page](https://github.com/MorphGamer/FPGAVideoGameConsole/wiki/VGA-%28Video-Graphics-Array%29) [Next Page →](https://github.com/MorphGamer/FPGAVideoGameConsole/wiki/Uploading-Code)

---

[↑ Back to Top](#table-of-contents)

---

### References

[1] https://digilent.com/reference/programmable-logic/basys-3/reference-manual#how_crt_displays_work-_theory

[2] https://projectf.io/posts/video-timings-vga-720p-1080p/