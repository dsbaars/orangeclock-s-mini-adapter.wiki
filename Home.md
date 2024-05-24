# Instructions

OrangeClock is a [project by @marc3linho](https://github.com/marc3linho/OrangeClock).
The original hardware used to run the project is a Raspberry Pi Nano and a Waveshare ePaper HAT.
This PCB allows you to use a cheaper Wemos S2 Mini with WeAct ePaper displays.

## Installation instructions

You can follow the instructions from the [Orange-Clock website](https://orange-clock.com/#build-instructions) with a few modifications:
- Instead of the MicroPython firmware for the Pi Nano, use the firmware for the [Wemos S2 Mini](https://micropython.org/download/LOLIN_S2_MINI/) using the instructions on the firmware page.
- In `color_setup.py` change the pins as described in the [README](https://github.com/dsbaars/orangeclock-s-mini-adapter/blob/main/README.md) of this project
- In `src/phew/__init__.py` remove the line containing `STAT_CONNECT_FAIL` it should be around [line 34](https://github.com/marc3linho/OrangeClock/blob/1dd6339e2365c5e3c4f008571ac6a324af53a6a0/src/phew/__init__.py#L34)

