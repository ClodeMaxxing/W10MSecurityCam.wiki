# Installation

## What you need

- A **Lumia 950** on Windows 10 Mobile (tested on build 10.0.15254.603). The 950 XL should work but is untested.
- A **wall charger** for the phone and a stand or mount.
- A **Windows PC** on the same network (or connected by USB) to install the app.
- An **NVR or player** that reads RTSP (Frigate, Blue Iris, Synology Surveillance Station, Home Assistant, VLC, ffmpeg).

## 1. Prepare the phone

1. Settings > Update & security > For developers: turn on **Developer mode** and **Device discovery**.
2. Note the phone's IP address: Settings > Network & Wireless > Wi-Fi > your network > Properties.
3. In your router, give the phone a **fixed address** (DHCP reservation) so the NVR always finds it.

## 2. Install the release

Download `W10MSecurityCam_1.1_ARM.zip` from
[Releases](https://github.com/ClodeMaxxing/W10MSecurityCam/releases) and check it against the SHA256 in the release
notes. Unzip it. It contains the app package, its three Microsoft runtime packages, the test certificate and
`INSTALL.txt`.

**Option A: Device Portal (no SDK needed).** On the phone, turn on Device Portal (Settings > Update & security > For
developers). Open the address it shows in a browser on the PC, pair with the PIN the phone shows, go to
**Apps > Install app**, and add the three `Dependencies\*.appx` files and `W10MSecurityCam_1.9.29.0_ARM.appx`.

**Option B: WinAppDeployCmd** (part of the Windows 10 SDK,
`C:\Program Files (x86)\Windows Kits\10\bin\<version>\x86\WinAppDeployCmd.exe`). In the unzipped folder:

```
WinAppDeployCmd install -file W10MSecurityCam_1.9.29.0_ARM.appx -ip PHONE-IP -dependency Dependencies\Microsoft.NET.Native.Framework.1.7.appx Dependencies\Microsoft.NET.Native.Runtime.1.7.appx Dependencies\Microsoft.VCLibs.ARM.14.00.appx
```

Add `-pin 123456` (the PIN the phone shows) if it asks to pair.

The package is signed with a self-made test certificate; developer mode accepts it. W10MSecurityCam has its own
identity, so it installs beside LumiaCam (only one of them can use the camera at a time).

## 3. First start

1. Open **W10MSecurityCam** on the phone and allow the camera (and the microphone if you turn audio on later).
2. It starts streaming by itself after a few seconds and blacks out the screen.
3. Open `http://PHONE-IP:5001/camera` on the PC and sign in with **admin / admin**.
4. **Change the login** in the Login section. Your browser asks you to sign in again.
5. Add the camera to the NVR: `rtsp://USER:PASSWORD@PHONE-IP:8554/live`. Choose TCP if the NVR asks.

Quick check from the PC: `ffplay -rtsp_transport tcp rtsp://USER:PASSWORD@PHONE-IP:8554/live`, or open the address in VLC.

## Updating

Install a newer release the same way; the version number must be higher than the installed one. An update keeps the
settings. Uninstalling clears the settings but keeps the login (it is stored in the Windows password vault).

## Building from source

The PC needs Visual Studio 2019 with the UWP, C++ UWP and ARM tools, Windows SDK 10.0.19041, and IP over USB.
Clone the repository, put the phone's IP address in `tools\phone-ip.txt`, and run `tools\Build-And-Deploy.cmd`
(build Release ARM and install over USB, falling back to Wi-Fi). Bump the version in
`W10MSecurityCam/Package.appxmanifest` and `Properties/AssemblyInfo.cs` for every install. See [[Tools]].
