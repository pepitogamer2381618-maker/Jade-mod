# Jade 2.2081 — porting workspace

This repository is a workspace for investigating a compatibility port of **Jade Installer v1.2.2** to:

- Geometry Dash **2.2081**
- Geode **5.11.2**
- Android **64-bit** (primary target)

## Current source material

The supplied `jade.installer (1).geode` package contains compiled binaries and resources, including:

- `jade.installer.android64.so`
- `jade.installer.android32.so`
- `jade.installer.dll`
- `jade.installer.dylib`
- `jade.installer.ios.dylib`
- `mod.json`

Its metadata targets Geometry Dash **2.2091** and Geode **6.0.0**.

## Important limitation

A `.geode` package is a compiled mod package, not the original C++ project. It does not provide the source files needed to rebuild Jade for another Geode/GD version. This repository therefore does **not** claim to contain a completed port or a working 2.2081 build.

A real source-based port needs the original project files (for example, `CMakeLists.txt`, `src/`, headers, and any required build configuration), or permission and sufficient technical information to create a clean-room replacement. Compiled binaries alone cannot be reliably converted back into the original source.

## Next steps

1. Obtain the Jade source project or an authorized source archive.
2. Inspect Geode 5.11.2 APIs and GD 2.2081 compatibility.
3. Update the project metadata and source as needed.
4. Add Android64 build automation.
5. Build and test the resulting `.geode` on a real GD 2.2081 installation.

## Attribution

Jade and Jade Installer belong to their respective creators. This repository is an independent compatibility investigation and is not an official Jade release.
