# Frame By Plane 7.2 pre-release

Frame By Plane 7.2.0 is a public Blender 5.2 LTS test build for image-sequence animation, Grease Pencil frame-by-frame drawing, storyboarding, layered PSD and Procreate artwork, 2.5D multiplane scenes, compositing and non-destructive effects.

## What to test

- Grease Pencil Stroke and Fill colors in Draw, Vertex Paint and Edit modes.
- `X` color swap, continuous `Shift+X` Stroke sampling and Draw-only `G` Close Gap.
- Repeated `Ctrl+Z` and `Ctrl+Shift+Z` after color edits and newly drawn strokes.
- Camera aspect presets, horizontal/vertical swap, linked pixels and saved format presets.
- The Frame By Plane layer panel in Object Data Properties.
- Managed compositor render opt-in with existing artist nodes and links.
- Image-plane and Grease Pencil effect lists, grouped icon menus and reorder/reset controls.
- Import after New, Open, Revert and Animation or Storyboarding template changes.

## Downloads

Choose the ZIP for your operating system and CPU from the [GitHub 7.2.0 pre-release](https://github.com/Cre-Pan/Frame-By-Plane/releases/tag/v7.2.0). Do not install GitHub's automatic Source code archive.

The release includes packages for Windows x64, Windows ARM64, macOS Intel, macOS Apple Silicon and Linux x64, plus SHA-256 checksums.

## Reporting a regression

Open a [GitHub issue](https://github.com/Cre-Pan/Frame-By-Plane/issues) and include:

1. Blender version and operating system.
2. Frame By Plane version 7.2.0 and the package architecture.
3. A minimal ordered list of actions that reproduces the issue.
4. Whether the problem remains after restarting Blender with a new file.
5. A screenshot, traceback or small test `.blend` when available.

Keep backups of production files while testing this pre-release.
