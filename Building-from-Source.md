# Building from Source

The source is on [GitHub](https://github.com/ClodeMaxxing/W10MSecurityCam). Most people should use the ready-built
package from the [latest release](https://github.com/ClodeMaxxing/W10MSecurityCam/releases/latest) instead (see
[[Installation]]).

## What you need

- **Visual Studio 2019** with the UWP, C++ UWP and ARM build tools.
- **Windows 10 SDK 10.0.19041**.
- **IP over USB** (Microsoft's *Windows Phone IP over USB Transport* service, part of the phone developer tools) for
  installing and testing over the cable.
- The phone in developer mode, connected by USB (or on the same Wi-Fi).

The solution has two projects: **W10MSecurityCam** (C#, the app, ARM, minimum Windows 10 1607 / 14393) and
**W10MSecurityCam.Native** (C++/CX, the low-latency Media Foundation sink that hands encoded H.264 frames to the app).
It is the same PC setup as [W10MWebCam](https://github.com/ClodeMaxxing/W10MWebCam) (formerly LumiaCam).

## Signing key

The signing key (`W10MSecurityCam/W10MSecurityCam_TemporaryKey.pfx`) isn't in the repository. Make your own: open
`Package.appxmanifest` in Visual Studio > *Packaging* > *Choose Certificate* > *Create test certificate*, publisher
`CN=W10MSecurityCam`.

## Build and install

Clone the repository, put the phone's IP address in `tools\phone-ip.txt` (one line, not committed), and run
`tools\Build-And-Deploy.cmd`: it builds Release ARM and installs over USB, falling back to Wi-Fi. `tools\Install-Only.cmd`
reinstalls the last build. The script finds Visual Studio 2019's MSBuild with vswhere (the 2019 Community path if
vswhere is missing) and writes the one it used to its log. **Bump the version in
`W10MSecurityCam/Package.appxmanifest` and `Properties/AssemblyInfo.cs` for every install**, or the phone refuses a
package with the same identity but different contents. The other scripts are on [[Tools]].

## Shared code

Some source files are shared with [W10MDashcam](https://github.com/ClodeMaxxing/W10MDashcam) and
[W10MWebCam](https://github.com/ClodeMaxxing/W10MWebCam). With the three repositories side by side (default
`C:\Claude\...`, or `-SecurityCam`, `-Dashcam` and `-WebCam`), `tools\Sync-Core.ps1` compares them and exits with 1
when one has drifted; `-Fix -From APP` copies that app's copy over the others (the namespace renamed, each file keeps
its line endings). Files with intended differences are listed in the script and are never copied.

## More

- [NOTES.md](https://github.com/ClodeMaxxing/W10MSecurityCam/blob/main/NOTES.md): developer notes, the camera and
  encoder findings, and pitfalls.
- [CHANGELOG.md](https://github.com/ClodeMaxxing/W10MSecurityCam/blob/main/CHANGELOG.md): release history.
