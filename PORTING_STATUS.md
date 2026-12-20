# Porting status

- [x] Inspect the supplied `.geode` archive.
- [x] Record its original `mod.json` metadata.
- [ ] Obtain Jade's original source project.
- [ ] Adapt source and dependencies to Geode 5.11.2.
- [ ] Update supported GD version to 2.2081 where compatible.
- [ ] Add Android64 build workflow.
- [ ] Build and test on device.

## Inspection result

The supplied package is Jade Installer v1.2.2. Its metadata declares Geode 6.0.0 and Geometry Dash 2.2091 for Windows, macOS, Android, and iOS. It contains compiled platform binaries and image resources, but no C++ source tree or CMake project.

This is a tracking file, not evidence that the port has been built.
