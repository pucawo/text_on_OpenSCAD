# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

text_on_OpenSCAD is an OpenSCAD library for placing customizable text on 3D shapes. It wraps OpenSCAD's built-in `text()` primitive to enable text placement on spheres, cylinders, cubes, and circles with support for multiple fonts, languages/scripts, and text directions.

This is a rewrite of write.scad v3 to use OpenSCAD's internal text() primitive (requires OpenSCAD v2014.xx+).

## Working with OpenSCAD Files

### Rendering and Testing

OpenSCAD files are rendered visually, not executed programmatically. To test changes:

```bash
# Render an example file to PNG (requires OpenSCAD CLI)
openscad --enable=text -o output.png examples/text_on_sphere.scad

# Open in OpenSCAD GUI for interactive preview
openscad --enable=text examples/text_on_sphere.scad
```

**Important**: The `--enable=text` flag is required as the text() module is experimental in OpenSCAD.

### Example Files

All examples are in `/examples` and demonstrate usage patterns:
- `text_on_sphere.scad` - Text on spheres with rounded/non-rounded options
- `text_on_cylinder.scad` - Text on cylinder sides and top/bottom faces
- `text_on_cube.scad` - Text on cube faces
- `text_on_circle.scad` - Text on circles
- `text_on_font.scad` - Font variations
- `text_on_surface.scad` - Advanced surface text
- `text_extrude.scad` - Basic text extrusion

Examples use `use <text_on/text_on.scad>` assuming library installation. For local testing, change to `use <../text_on.scad>`.

### Creating Releases

```bash
cd development
./make_release_zip.sh
```

Creates `release/text_on_release.zip` with library and examples.

## Code Architecture

### Module Hierarchy

All text_on_* modules eventually call `text_extrude()`, which wraps OpenSCAD's `text()` primitive:

```
text_on_sphere() ────┐
text_on_cylinder() ──┼──> text_extrude() ──> text() [OpenSCAD primitive]
text_on_cube() ──────┤
text_on_circle() ────┘
```

**Key architectural principle**: Each shape module handles positioning, rotation, and character-by-character placement, then delegates to `text_extrude()` for actual text rendering.

### Public Modules

Located in `text_on.scad`:

- **`text_on_sphere()`** (line 400): Places text on sphere surface with latitude/longitude positioning
  - Uses `__internal_text_on_sphere_helper()` for character iteration
  - Supports `rounded` parameter to curve text along sphere surface

- **`text_on_cylinder()`** (line 119): Places text on cylinder side or top/bottom
  - Delegates to `text_on_circle()` for top/bottom faces
  - Uses `__internal_text_on_cylinder_side()` for side text
  - Handles truncated cones (r1 != r2)

- **`text_on_cube()`** (line 549): Places text on cube faces (top/bottom/left/right/front/back)
  - Simple translation and rotation to position text on selected face

- **`text_on_circle()`** (line 215): Places text around circle perimeter
  - Character-by-character rotation and placement
  - Supports clockwise/counter-clockwise (`ccw` parameter)

- **`text_extrude()`** (line 614): Core module that wraps OpenSCAD's `text()` with linear extrusion
  - All other modules call this to render individual characters or strings
  - Handles `buffer_width` for letter thickening via `offset()`

### Parameter Conventions

#### Shared Parameters (all modules)

All text_on_* modules accept:
- Text primitive params: `t`, `size`, `spacing`, `font`, `direction` (ltr/rtl/ttb/btt), `language`, `script`, `halign`, `valign`
- Rendering params: `extrusion_height`, `rotate`, `center`, `scale`
- Special: `buffer_width` (letter buffering/thickening)

#### Shape-Specific Parameters

- Sphere: `r`, `northsouth`, `eastwest`, `spin`, `rounded`
- Cylinder: `r`/`r1`/`r2`, `h`, `face` (side/top/bottom), `updown`, `eastwest`, `middle`, `ccw`, `cylinder_center`
- Cube: `size`, `face` (top/bottom/left/right/front/back), `updown`, `rightleft`
- Circle: `r`, `eastwest`, `middle`, `ccw`

#### Default Values Pattern

Default values are defined as constants at the top of text_on.scad (lines 47-79):
```
default_t = "text_on";
default_size = 4;
default_font = "Liberation Mono";
...
```

Modules use `undef` for optional text() parameters to allow OpenSCAD defaults to pass through. The `default_if_undef()` helper function (line 609) handles this pattern.

### Mathematical Helpers

Key functions for circular text placement:

- `rotation_for_character()` (line 103): Calculates rotation angle for each character on a circle/sphere/cylinder based on character width and radius
- `rotation_for_center_text_string()` (line 108): Calculates offset to center text on curved surface
- `width_of_text_string()` (line 96): Estimates text width (approximate for proportional fonts, accurate for monospace)

**Important**: Width calculations use `internal_space_fudge = 0.80` (line 86) to approximate character spacing. This works well for monospace fonts but may be inaccurate for proportional fonts.

### Internal Constants

- `internal_pi` (line 82): High-precision PI constant (more accurate than OpenSCAD's built-in)
- `debug = true` (line 88): Global debug flag (currently not actively used)

## Common Patterns

### Character-by-Character Iteration

Sphere and cylinder-side modules iterate through text character-by-character, positioning each letter individually. See `__internal_text_on_sphere_helper()` (line 490) for the pattern:
- Loop through string with recursion
- Calculate rotation for current character
- Call `text_extrude()` for single character
- Recurse for remaining characters

### Direction Handling

Text direction (`ltr`, `rtl`, `ttb`, `btt`) is handled with sign multipliers:
```openscad
rtl_sign = (direction == "rtl") ? -1 : 1;
```

### Centering with `cylinder_center`

Cylinders have a `cylinder_center` parameter separate from text `center` because:
- `cylinder_center`: whether the base cylinder object is centered
- `center`: whether the text itself is centered on the face

Helper functions `cylinder_center_adjusted_top/bottom()` (lines 98-99) handle position calculations.

### Unsupported Parameter Warnings

Modules echo warnings for unsupported parameter combinations:
```openscad
if((halign != undef) || (valign != undef)) {
    echo(str("text_on_circle:","WARNING halign and valign are NOT supported."));
}
```

## Implementation Notes

### Limitations

- `halign` and `valign` are NOT supported on circular surfaces (sphere, cylinder, circle) because centering is handled differently
- `middle` parameter not supported on cylinder sides (line 181-185)
- Monospace fonts (e.g., Liberation Mono) recommended for accurate text positioning

### TODOs in Code

The codebase contains several TODO comments indicating planned features:
- Better centering options (`object_center`, line 30)
- Renaming `locn_vector` to `translate_vector` (line 34)
- Support for different default sizes (line 53)
- XYZ rotation parameters in text_extrude (line 613)

When implementing features, check for related TODOs in the code.

## Usage Pattern

Typical usage combines a semi-transparent base shape with text_on_* module:

```openscad
use <text_on/text_on.scad>

%sphere(r=15);  // % makes object semi-transparent for preview
text_on_sphere("Hello World", r=15, size=5);
```

The `%` prefix on the base shape is OpenSCAD's modifier for transparency, used in all examples to show the underlying geometry.
