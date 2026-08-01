# Frame By Plane effect reference

Frame By Plane 7.1.18 registers **106 managed effects** in Blender 5.2:

| Registry family | Effects |
|---|---:|
| 2D image and stylization | 53 |
| 3D and Geometry Nodes | 24 |
| Base and compositing utilities | 12 |
| Masks | 17 |

The Grease Pencil Effect Stack additionally supports **27 Blender-native modifier and Shader Effect backends**. The menus inside the installed add-on remain the authoritative list for the selected object type and Blender context.

## Distortion, geometry and camera examples

- Pixelate, Hex Pixelate and Mosaic Jitter
- Swirl, Bulge / Pinch, Lens Warp, Wave Warp and Ripple Distortion
- Kaleidoscope, Wind Bender and Mirror
- Cutout Outline, Thickness, Image Solids and Image Relief
- Accordion Fold, Array, Sculpt Waves and Kinetic Tiles
- Camera Scale Lock, Camera Billboard, Surface Conform and Image Projector

## Color, light and detail examples

- Recolor, White Balance, Curves and Color Isolate
- Gradient Light, Rim, Shadow, False Color, Solarize and Tritone
- Depth Blur, Gaussian Blur, Directional Blur, Triangle Blur and Tilt Shift
- Unsharp Mask, Chromatic Aberration, Emboss and Digital Noise

## Stylization examples

- Edge Detect, Smooth Toon and Adaptive Threshold
- Ink, Edge Work, Pencil Sketch, Poster Edges and Crosshatch
- Halftone, Dot Matrix, Dither, ASCII Matrix, ASCII and Text Matrix

## Masks and compositing examples

- Alpha Matte, Luma Matte and Layer Blend
- Square, Circle and Triangle masks
- Clipping, Imported, Color, Luminance and Channel masks
- Gradient, Noise and Grease Pencil masks
- Chroma Key and alpha-aware cutouts

Controls differ by effect. Some expose seed, evolution, stepped timing, viewport quality or render quality. See [[Effects and Masks]] and [[Grease Pencil Effects]] for workflow guidance.
