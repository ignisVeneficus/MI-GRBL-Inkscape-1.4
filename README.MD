# MI GRBL Servo Controller – Inkscape 1.4

A compatibility port of the original MI GRBL Servo Controller extension for Inkscape 1.4.x and Python 3.

Originally used with the [Drawing Robot](https://www.thingiverse.com/thing:2349232) project.

## Changes

- Python 3 compatibility.
- Inkscape 1.4 extension API compatibility.
- Fixed SVG viewBox scaling and unit conversion.
- Fixed Y-axis origin calculation.
- Preserved the original biarc interpolation, G-code generation and servo control.

## Installation

1. Copy `servo.py` and `servo.inx` into your Inkscape extensions directory.
2. Restart Inkscape.

The user extensions directory can be found under **Edit → Preferences → System**.

## Status

G-code generation, geometry and scaling have been verified with a sample SVG. Physical plotter testing and further SVG compatibility tests are pending.

## Original sources

- [MI GRBL Z-AXIS Servo Controller](https://github.com/ikae/MI-GRBL-Z-AXIS-Servo-Controller)
- [Drawing Robot – Thingiverse](https://www.thingiverse.com/thing:2349232)

## License

GNU General Public License v2.0 or later (GPL-2.0-or-later).

Original authorship and copyright notices are preserved in the source code.