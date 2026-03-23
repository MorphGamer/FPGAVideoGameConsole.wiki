## Table of Contents
- [Introduction](#introduction)
- [Requirements](#requirements)
- [Functionality](#functionality)
- [Installation](#installation)
- [Documentation](#documentation)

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

## Installation

## Documentation

[← Previous Page](https://github.com/MorphGamer/FPGAVideoGameConsole/wiki/VGA-%28Video-Graphics-Array%29)

---

[↑ Back to Top](#table-of-contents)

---

### References

[1] https://digilent.com/reference/programmable-logic/basys-3/reference-manual#how_crt_displays_work-_theory

[2] https://projectf.io/posts/video-timings-vga-720p-1080p/