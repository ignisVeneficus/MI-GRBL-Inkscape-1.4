# Plotter SVG regression tests

Open each SVG separately in Inkscape, select nothing, and run the extension. Keep the original SVG unchanged. Repeat with Object to Path (Ctrl+Shift+C) on supported shapes, and compare. Run software-only first; inspect bounds before hardware. These are diagnostic fixtures, not a claim that every feature must be supported.

| File | Expected / purpose |
|---|---|
| 01 | Absolute and relative M L H V C S Q T Z; implicit repeats, separate subpaths, closure |
| 02 | A/a, four arc flags, rotated ellipse, radius correction, zero radius = line, identical endpoints = no arc, full circle via two arcs |
| 03 | Native shapes: compare raw and converted to path |
| 04 | Translation, scaling, rotation, nested transforms, reflection, matrix, skew, use clones |
| 05 | Fill-only, stroke+fill, gradient, evenodd vs nonzero holes, pattern, dash, thick stroke, invisible paths, clip. Decide semantics; hatching is not automatically implied by SVG fill. |
| 06 | Duplicate nodes, stationary tangents, cusp/loop, tiny segments, exponent notation, self-intersection, empty subpaths, duplicate reversed paths. No crash or NaN. |
| 07–11 | Same 20 x 20 mm square, G-code bounds X=10..30 Y=50..70, bottom-left origin assumed. |
| 12 | Nonuniform viewport: expected 20 x 16 mm, X=10..30 Y=56..72. |
| 13 | Text, text-on-path, clones; compare converted outlines. |
| 14 | Visible layer and root path; hidden layer should not plot for visual-rendering semantics. Compare selected-only mode. |

For every output check G21/G90, finite coordinates, arc radius consistency, bounds, correct pen-up travel, separate subpaths and no unwanted connections. For style tests record whether the extension ignores, rejects or implements the feature. No hardware execution until bounds and servo behavior are checked.
