# Effects and Masks

Frame By Plane 6.1 includes **62 built-in effects** covering distortion, color, blur, stylization, masks, compositing and geometry utilities.

## Adding an effect

1. Select a compatible Frame By Plane plane.
2. Open the **Effects** section.
3. Add an effect from the effect menu.
4. Adjust its parameters.
5. Reorder or temporarily disable it from the Effects List.

Effects are designed to remain editable. Their final appearance can depend on the render engine, source alpha, plane scale and effect order.

## Effect order

Effects are evaluated as a stack. Moving an effect above or below another can produce a different result.

For example:

```text
Pixelate → Edge Work → Recolor
```

will not look the same as:

```text
Recolor → Pixelate → Edge Work
```

## Masks

Masks can restrict an effect to selected areas. Available approaches include geometric shapes, image-based masks, clipping relationships, alpha/luma mattes and procedural masks.

Useful mask types include:

- Square, Circle and Triangle masks;
- Clipping and Imported masks;
- Color, Luminance and Channel masks;
- Gradient and Noise masks;
- Alpha and Luma mattes.

## Alpha-aware geometry

Geometry effects such as cutout and thickness tools can use the source image alpha to generate more convincing 2.5D shapes. Transparent source images and adequate resolution produce the best results.

See [[Effect Reference]] for the complete built-in list.
