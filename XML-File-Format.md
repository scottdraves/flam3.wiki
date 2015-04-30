This documents the file format used by the standard implementation to specify individual images and animations. The XML meta-format is used to facilitate predictable parsing and compatibility. No formal DTD is available, but the important part is the semantics of the recognized elements and attributes, and those are given here.

The basic template is:
```
<flame> <xform/> <xform/> ... <color/> <color/> ... </flame>
```

The attributes of the flame element are:

| __Name__ | __Type__ | __Description__ |
|----------|----------|------------------|
||| //*General Attributes*// |
| **time** | float | Time (frame number) when these parameters are realized. |
| **name** | string | name of flame |
| **url** | string | Website of designer |
| **nick** | string | Name or nickname of designer |
| **interpolation** | string | how flames change over time. "smooth" enables catmull-rom interpolation, "linear" for piecewise straight lines, see [[Interpolation|here]] . |
| **palette_interpolation** | string | "hsv" (default) or "sweep" methods of interpolating between colormaps |
| palette_mode | string | "step" (default) or "linear". how to interpolate between entries in the palette. |
| **interpolation_type** | string | method for [[Interpolation|interpolating]] xform positions: options are "log","linear","old" |
||| //**Camera Attributes**// |
| **size** | int int | The width and height in pixels of the output image. |
| **center** | float float | The coordinates of the center of the output image |
| **scale** | float | The number of pixels per unit in the image plane. |
| **rotate** | float | Global camera rotation angle of the image plane. |
| **zoom** | float | Scale the image (the camera, not the number of pixels) by this power of two. Also scales the quality to compensate. Together the size, center, scale, and zoom attributes specify the camera that maps the image plane to output image. |
||| //**Temporal and Spatial Filter Attributes**// |
| **filter_shape** | string | Shape of redux filter to use. Defaults to "gaussian" but other options are hermite, box, triangle, bspline, mitchell, blackman, hanning, hamming, quadratic. See [[Image Reduction Kernels]]. |
| **filter** | non-negative float | The multiplier on the size of the kernel for the filter used to resize the oversampled image down to the output image. |
| **temporal_filter_type** | string | Kernel used to describe the relative importance of certain time steps within a motion blur. "box" (default), "exp" or "gaussian" |
| **temporal_filter_width** | float | length of motion blur in units of frames |
| **temporal_filter_exp** | float | exponent controlling direction and rate of motion blur for "exp" mode temporal filter type. |
||| //**Color Attributes**// |
| **background** | float float float | The color of the background as an RGB triple with each component in {{{[0, 1]}}}. |
| **brightness** | positive float | Linear scale on luminance. |
| **gamma** | positive float | The inverse exponent. Values larger than one brighten the dark parts of the image. Usually between 2 and 4. |
| **vibrancy** | float | Blend between applying gamma to each channel independently (zero) for pastel and ghostly white images, and applying gamma from the alpha channel to each channel (one) for saturated colors. |
| **palette** | int | One of 701 standard color-maps that are delivered with flam3. |
| **hue** | float | Added to the hue component of the colors from the palette. 0.5 means to rotate 180 degrees in color space. |
| **gamma_threshold** | float default=0.01 | Linearization threshold, see [[Gamma Threshold]] |
||| //**Rendering Attributes**// |
| **quality** | positive float | The number of samples per pixel on average. |
| **supersample** | positive integer | The degree of spatial oversampling on both axes. Memory use is quadratic in this parameter. Typically less than 4. |
| **oversample** | positive integer | Deprecated, old name for supersample. Do not use. |
| **temporal_samples** | integer | The number of time samples used for motion blur. |
| **passes** | positive integer | The number of temporal sub-samples, though also useful for preventing clamping even when not doing animation. Larger values reduce the resolution of the logarithm. Unless you understand this feature very clearly, you should probably be using temporal_samples. |
||| //**[[Density Estimation]]**// |
| **estimator_radius** | integer default=9 | MaxKernelRadius, 0=disabled |
| **estimator_minimum** | integer default=0 | MinKernelRadius |
| **estimator_curve** | float default=0.4 | Alpha |