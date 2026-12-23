# MOS 6510->8501 adapter
<img src="images/module-assembled.jpg" width="700">

## Overview
This module implements the 6510 to 8501 CPU adapter for the Commodore 264-series of computers, designed by Andrew Challis (it also works with an 8500 CPU or adapting to a 7501 CPU too).  Please review Andrew's website: [HackJunk.com](https://hackjunk.com/2017/06/23/commodore-16-plus-4-8501-to-6510-cpu-conversion/) for a design overview and limitations of the adapter.

The idea for producing this PCB came in late 2019 after watching a [video by Adrian Black](https://youtu.be/xRNb7NjgWTo).  In the video, Adrian demonstrates the assembly of an adapter by soldering headers and wires to a 6510 CPU.  I was in the process of troubleshooting my Commodore 16 and needed a CPU replacement for testing, but only had one 6510 and thus needed a more modular solution than the one presented.

The PCB design for the given module has a form factor that is designed for the Commodore 16 computer.  It is unlikely to fit in the Commodore 116 or Plus/4 as the keyboard rests very close to the system board and will likely make contact with the adapter.  Furthermore, the PCB includes pins for controlling the datasette motor and accessing the address lines A14 and A15, the latter of which is helpful for those modifying their Commodore 16 to support 64KB of RAM.

This repo contains the module schematics, bill of materials, and gerber files so that you can make your own hardware.  If you'd like to purchase a fully assembled kit for the Commodore 16 or Plus/4, please visit [Andrew Challis' store on eBay](https://www.ebay.co.uk/usr/hackjunkcom).

## Assembly and Usage
Assembly of the adapter module is straightforward: install the 1x20 pin headers and DIP-40 socket in an alternating order (they overlap), then optionally install any 1x2 pin header or cable connector in the utility footprints.  See [photos](images/) for more details.

As noted on [Andrew's website](https://hackjunk.com/2017/06/23/commodore-16-plus-4-8501-to-6510-cpu-conversion/), the two main drawbacks to using this adapter are:
- The need for a custom kernal ROM that understands the remapped I/O pins.
- The loss of automatic motor control for the datasette.

The replacement kernal ROM is available from Andrew's web site above, and may be programmed to a 27C128 or compatible ROM.  Please note the PAL and NTSC versions of the kernal and install the correct one for your computer's region!

---
Shield: [![CC BY-SA 4.0][cc-by-sa-shield]][cc-by-sa]

This work is licensed under a
[Creative Commons Attribution-ShareAlike 4.0 International License][cc-by-sa].

[![CC BY-SA 4.0][cc-by-sa-image]][cc-by-sa]

[cc-by-sa]: http://creativecommons.org/licenses/by-sa/4.0/
[cc-by-sa-image]: https://licensebuttons.net/l/by-sa/4.0/88x31.png
[cc-by-sa-shield]: https://img.shields.io/badge/License-CC%20BY--SA%204.0-lightgrey.svg
