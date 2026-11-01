# Installation

> **Compatibility:** tested only on the **Lumia 950** with Windows 10 Mobile 1709, OS build **10.0.15254.603**, ARM
> (*Settings > System > About*). Other phones are untested; see [[Home]].

The release is ready-built: no compiling and nothing else to download. It is installed ("sideloaded") from a PC
through the phone's **Device Portal**, a web page the phone serves in developer mode.

## What you need

- A **Lumia 950** on Windows 10 Mobile (see the compatibility note above).
- A **wall charger** for the phone and a stand or mount.
- A **Windows PC** on the same network (or connected by USB) to install the app.
- An **NVR or player** that reads RTSP (Frigate, Blue Iris, Synology Surveillance Station, Home Assistant, VLC, ffmpeg).

## 1. Download

From the **[latest release](https://github.com/ClodeMaxxing/W10MSecurityCam/releases/latest)**, download
`W10MSecurityCam_<version>_ARM.zip` and unzip it. It holds:

| File | What it is |
|---|---|
| `W10MSecurityCam_<package version>_ARM.appx` | The app (the package version has four parts, for example 1.9.31.0 for release 1.2) |
| `Dependencies\Microsoft.NET.Native.Framework.1.7.appx` | Required: .NET Native framework 1.7 (ARM) |
| `Dependencies\Microsoft.NET.Native.Runtime.1.7.appx` | Required: .NET Native runtime 1.7 (ARM) |
| `Dependencies\Microsoft.VCLibs.ARM.14.00.appx` | Required: Visual C++ runtime 14.00 (ARM), for the native encoder sink |
| `W10MSecurityCam_<package version>_ARM.cer` | The self-made test certificate the app is signed with |
| `INSTALL.txt` | These steps in short |
| `LICENSE` | The MIT licence |

The three dependencies are Microsoft's redistributable runtime packages, the same ones Visual Studio puts next to every
sideload package; they are included so you don't need Visual Studio.

The release also has `SHA256SUMS.txt`. To check the zip against it, in PowerShell:

```
Get-FileHash .\W10MSecurityCam_<version>_ARM.zip -Algorithm SHA256
```

or `certutil -hashfile W10MSecurityCam_<version>_ARM.zip SHA256` in a command prompt.

## 2. Prepare the phone

1. Settings > Update & security > For developers: turn on **Developer mode**, **Device discovery** and
   **Device Portal**. Note the address Device Portal shows.
2. Note the phone's IP address: Settings > Network & Wireless > Wi-Fi > your network > Properties.
3. In your router, give the phone a **fixed address** (DHCP reservation) so the NVR always finds it.

## 3. Install the app

**Device Portal (no SDK needed).** Open the address Device Portal shows in a browser on the PC and pair with the PIN
the phone shows. Go to **Apps > Install app**, choose `W10MSecurityCam_<package version>_ARM.appx`, add **all three**
files from the `Dependencies` folder, and press **Go**.

**Alternative: WinAppDeployCmd** (part of the Windows 10 SDK,
`C:\Program Files (x86)\Windows Kits\10\bin\<version>\x86\WinAppDeployCmd.exe`). In the unzipped folder:

```
WinAppDeployCmd install -file W10MSecurityCam_<package version>_ARM.appx -ip PHONE-IP -dependency Dependencies\Microsoft.NET.Native.Framework.1.7.appx Dependencies\Microsoft.NET.Native.Runtime.1.7.appx Dependencies\Microsoft.VCLibs.ARM.14.00.appx
```

Add `-pin 123456` (the PIN the phone shows) if it asks to pair.

The package is signed with a self-made test certificate; developer mode accepts it. W10MSecurityCam has its own
identity, so it installs beside [W10MWebCam](https://github.com/ClodeMaxxing/W10MWebCam) (formerly LumiaCam) and
[W10MDashcam](https://github.com/ClodeMaxxing/W10MDashcam); only one of them can use the camera at a time.

## 4. First start

1. Open **W10MSecurityCam** on the phone and allow the camera (and the microphone if you turn audio on later).
2. It starts streaming by itself after a few seconds and blacks out the screen.
3. Open `http://PHONE-IP:5001/camera` on the PC and sign in with **admin / admin**.
4. **Change the login** in the Login section (the new password needs 8-64 characters). Your browser asks you to sign
   in again.
5. Add the camera to the NVR: `rtsp://USER:PASSWORD@PHONE-IP:8554/live`. Choose TCP if the NVR asks.

Quick check from the PC: `ffplay -rtsp_transport tcp rtsp://USER:PASSWORD@PHONE-IP:8554/live`, or open the address in VLC.

The login is needed over the USB cable too (`http://127.0.0.1:8020/...`), since 1.1.1.

## Updating

Download the newer release and install the newer package the same way; settings are kept. If Device Portal refuses
with *same identity but different contents*, the version number is unchanged: uninstall the app first (this resets its
settings; the login is kept, it is stored in the Windows password vault).

## Building from source

Most people should use the release above. To build it yourself, see [[Building from Source]].
