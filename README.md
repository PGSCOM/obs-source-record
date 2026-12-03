# Source Record filter for OBS Studio

Plugin for OBS Studio to make sources available to record via a filter

## TakeSync fork

This fork is the build used by [TakeSync](https://github.com/PGSCOM/TakeSync), which syncs Ableton Live takes with OBS video. Changes on top of Source Record 0.5.0:

- Writes `<video>.json` next to each recording, with the Unix time of the first video frame and the frame rate.
- Adds the obs-websocket vendor request `takesync_version`.
- Releases the source from the filter's private view when a recording stops, so OBS can free it when switching scene collections (in 0.5.0 the source, filter and view kept each other alive).

The `TakeSync build` workflow compiles the Windows x64 plugin inside the OBS 33.0.1 source tree. Every push keeps the zip as a build artifact, and a tag like `0.5.0-takesync.3` publishes it as a release with its SHA-256. TakeSync pins one of these releases and checks the hash when it builds its installer.

# Download

https://obsproject.com/forum/resources/source-record.1285/

# Build
1. In-tree build
    - Build OBS Studio: https://obsproject.com/wiki/Install-Instructions
    - Check out this repository to plugins/source-record
    - Add `add_subdirectory(source-record)` to plugins/CMakeLists.txt
    - Rebuild OBS Studio

1. Stand-alone build (Linux only)
    - Verify that you have package with development files for OBS
    - Check out this repository and run `cmake -S . -B build -DBUILD_OUT_OF_TREE=On && cmake --build build`

# Donations
https://www.paypal.me/exeldro
