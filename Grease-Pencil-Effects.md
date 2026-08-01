# Grease Pencil effects in Frame By Plane

The Grease Pencil Effect Stack exposes Blender-native Grease Pencil modifiers and Shader Effects through one consistent Frame By Plane workflow.

## What changed in 7.1.18

Blender 5.2 rejects custom-property writes on some native effect items. Frame By Plane now keeps its ownership and UI metadata on the Grease Pencil object when the native item cannot store it directly.

This restores reliable:

- add, remove, reorder and reset actions;
- duplicate detection and repair;
- persisted inline open or closed state;
- ownership for all 27 supported native effect backends.

Use **Expand All** and **Collapse All** in the stack header to open or close every active effect at once.

## Safe ownership

Frame By Plane cleans up only effects that carry its ownership metadata. Artist-authored modifiers and Shader Effects remain outside automatic duplicate repair and removal.

If a file edited with 7.1.17 contains duplicates, open the stack and use **Repair Duplicates** when the warning appears. Save a copy of an important production file before any structural repair.
