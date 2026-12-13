# FluidSynth external build

The formula builds FluidSynth 2.6.3 from a pinned upstream archive. CMake
verifies the source and GCEM downloads with SHA-256. Both downloads live under
the workspace's sibling `operating_system/external_build` directory.

Run the port helper from the integration workspace. On macOS, a
`build-storage-macos.txt` marker in the sibling `operating_system` directory
selects a local build for the Xcode wrapper. Otherwise the wrapper installs the
prebuilt package.

```sh
application_build_helper --build port/audio/fluidsynth arm64 Release --operating-system=macos
```

The formula produces `libfluidsynth.dylib` on macOS and
`libfluidsynth.dll` with its import library on Windows. The installed SDK has
`binary`, `library`, and `include` directories. On Windows, use the
appropriate Visual Studio target architecture when configuring with CMake.
The `port_libfluidsynth` CMake target is available to in-tree ca2 consumers.

The Xcode port target publishes the dylib in DerivedData.
`music_midi_fluidsynth` owns the port dependency. Applications such as Waven
embed the dylib from Xcode's products directory.

The original port history is in `cpp-port/collection-fluidsynth`.
