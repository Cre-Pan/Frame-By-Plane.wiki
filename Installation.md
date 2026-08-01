# Install Frame By Plane in Blender 5.2

Frame By Plane 7.1.18 supports Blender 5.2.x LTS on Windows, macOS and Linux.

## Choose the correct package

| Computer | GitHub release asset |
|---|---|
| Most Windows PCs | `frame_by_plane-7.1.18-windows_x64.zip` |
| Windows on ARM | `frame_by_plane-7.1.18-windows_arm64.zip` |
| Apple Silicon Mac | `frame_by_plane-7.1.18-macos_arm64.zip` |
| Intel Mac | `frame_by_plane-7.1.18-macos_x64.zip` |
| 64-bit Linux | `frame_by_plane-7.1.18-linux_x64.zip` |

Do not use GitHub's automatically generated **Source code (zip)** archive. The platform package includes the native Python dependencies required for PSD and Procreate import.

## Install from disk

1. Download the matching asset from the [latest GitHub release](https://github.com/Cre-Pan/Frame-By-Plane/releases/latest).
2. In Blender, open **Edit > Preferences > Get Extensions**.
3. Open the menu at the top right and choose **Install from Disk**.
4. Select the ZIP without extracting it.
5. Search for **Frame By Plane** and enable it if needed.

The Frame By Plane tab appears in the 3D View sidebar.

## Update cleanly

For a normal patch update, install the new ZIP over the existing extension and restart Blender. If Blender keeps loading an older version, remove Frame By Plane from Preferences, restart Blender, then install the new package.

Check the installed version in **Preferences > Add-ons/Extensions > Frame By Plane**. It should report **7.1.18**.
