There are several ways of interpolating between palettes.  A palette is a list of 256 RGB colors.

* **rgb** interpolate pairwise as RGB values.
* **hsv** interpolate pairwise as HSV values, treating Hue as an interval from [0,6).
* **hsv_circular** interpolate pairwise,  treating Hue as an angle, taking the shorter way around the circle.
* **sweep** interpolate by changing the palette values in order.