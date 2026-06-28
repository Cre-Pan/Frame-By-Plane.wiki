# Troubleshooting

## The plane is pink

Pink usually means Blender cannot find an image.

- Confirm that the source file still exists.
- Avoid moving or renaming imported assets outside Blender.
- Use Blender's missing-file tools to relink the image.
- Reimport the sequence if its folder structure changed.

## The animation does not play correctly

- Check **Start Frame**, **FPS**, **Offset** and **Loop Mode**.
- Confirm that the filenames form a numbered sequence.
- Make sure the timeline includes the expected frame range.
- Test the source sequence in a new Blender file.

## Transparency is missing

- Confirm the source image contains alpha.
- Use PNG or another alpha-capable format.
- Check the selected blend mode and material settings.
- Temporarily disable effects to find the stage changing the alpha.

## An effect does not appear

- Confirm a compatible Frame By Plane plane is selected.
- Check the effect visibility toggle.
- Increase the effect amount from its default value.
- Reorder it in the stack.
- Test without masks.
- Compare Eevee and Cycles.

## Blender becomes slow

- Reduce source-image resolution while working.
- Disable expensive effects during layout.
- Avoid unnecessarily high geometry or alpha-cutout resolution.
- Hide unused layers.
- Use platform-specific packages rather than the larger universal package.

## Reporting a bug

Open a [Bug Report](../issues/new/choose) and include:

- Frame By Plane version;
- Blender version;
- operating system;
- short reproduction steps;
- screenshots or a small `.blend` file when possible;
- copied error or diagnostic text.
