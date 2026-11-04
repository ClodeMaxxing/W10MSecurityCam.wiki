# W10MSecurityCam

W10MSecurityCam turns a **Microsoft Lumia 950 (Windows 10 Mobile)** into an always-on network security camera. It
serves an **RTSP** stream (H.264 video, optional AAC audio) that an NVR such as Frigate, Blue Iris or Synology
Surveillance Station, or a player such as VLC, can pull over the home Wi-Fi or a USB cable. It started as a fork of
[W10MWebCam](https://github.com/ClodeMaxxing/W10MWebCam) (formerly LumiaCam) and keeps its low-latency camera engine.

![Web settings page: status card](https://raw.githubusercontent.com/wiki/ClodeMaxxing/W10MSecurityCam/images/web-status.png)

**Latest release:** [1.3 (build 1.9.33.0)](https://github.com/ClodeMaxxing/W10MSecurityCam/releases/latest),
ready-built (see [[Installation]]). Since 1.1.1 changes need the login over the USB cable too; since 1.2 a new password
needs at least 8 characters.

**New in 1.4.1**: fixes for a blurred picture after *Focus once* (repaired by itself when the app opens), the Heat
protection switch now ends a running protection at once, and the phone no longer stays at 1080p after Safe mode. See
the [release notes](https://github.com/ClodeMaxxing/W10MSecurityCam/releases/tag/v1.4.1).

**New in 1.3** (feature parity with W10MWebCam and W10MDashcam): the battery tile turns red the moment the battery drains
on a "Charging" phone (PC USB port), with a charger-insufficient notice; a three-level Temp badge; a chime and vibration
for heat protection; service pills under the start button; web, log and stats page switches with a new stats page
(`/stats`); the pages are readable without the login (changes need it, and a login change needs the current password);
the addresses follow network changes; a Return to normal mode button on the phone. Details in the
[changelog](https://github.com/ClodeMaxxing/W10MSecurityCam/blob/main/CHANGELOG.md).

## Compatibility

| | |
|---|---|
| **Tested on** | **Microsoft Lumia 950** only |
| **Windows 10 Mobile** | Version 1709 (Fall Creators Update), OS build **10.0.15254.603**, ARM |
| **Unknown** | Lumia 950 XL and every other Windows 10 Mobile phone: nothing else has been tried |
| **Minimum OS** | Windows 10 build 14393 (1607) in the package; only 15254 has been tested |
| **PC** | A Windows PC with a browser to install the app, and an NVR or player that reads RTSP |

Check your phone's build under *Settings > System > About* (OS build). Reports from other phones are welcome.

## Is it for you?

It fits if:
- you have a **Lumia 950** (or 950 XL, untested) lying around and want to give it a second life as a camera;
- you run, or plan to run, an **NVR or recorder that takes RTSP** (Frigate, Blue Iris, Synology, Home Assistant,
  ffmpeg, VLC);
- the phone can stay **indoors on a wall charger** with a view through a window or of a room, entrance or workshop;
- you are happy to sideload an app with Windows Device Portal or `WinAppDeployCmd` (developer mode).

It is **not** a fit if you need:
- a battery-powered or outdoor camera (it must stay plugged in and the app must stay open on screen);
- motion detection, recording or alerts on the phone itself (that is the NVR's job);
- automatic start after a power cut (Windows 10 Mobile cannot start an app at boot; someone has to open it once);
- encrypted transport (plain RTSP/HTTP with a Digest login: use a trusted network);
- anything safety-critical. It is a hobby-grade camera with no warranty.

## What it does

- RTSP server with Digest login, 1080p to **4K30**, 1-24 Mbps (up to 60 Mbps in high bandwidth mode), keyframe every 1 s.
- Streams over Wi-Fi (`rtsp://PHONE-IP:8554/live`) or the USB cable (`rtsp://127.0.0.1:8020/live`).
- Camera controls: automatic or manual focus, exposure and white balance, focus once and lock, flashlight (30 s limit).
- A web settings page and a matching phone screen with live status: fps, bitrate, viewers, battery, Wi-Fi, temperature
  state, CPU, memory, engine, encoder latency and power in watts.
- Power and heat safety nets: a screensaver while streaming, image stabilization off for a fixed mount, and **heat
  protection** (a switch, on by default) that lowers the video and locks the flashlight when the phone gets too hot
  to charge.
- Self-healing: stall watchdog, crash guards, safe mode, startup self-check.
- PC tools for building, deploying, testing and **long-run soak monitoring** with graphs.

## Pages

- Getting started: [[Installation]] · [[Running it as a camera]]
- Using it: [[Features]] (with screenshots) · [[Heat and power]] · [[Soak testing]]
- Help: [[Troubleshooting and limits]]
- Reference: [[Settings Reference]] · [[Tools]] · [[Building from Source]]

## The family

W10MSecurityCam is one of three apps for old Lumia phones:

- [W10MWebCam](https://github.com/ClodeMaxxing/W10MWebCam) (formerly LumiaCam) is the original: a low-latency 4K
  webcam over USB or Wi-Fi. W10MSecurityCam forked from it at version 1.0, and its version 1.1 took back this app's
  crash fix, power monitor, heat detection and camera controls.
- [W10MDashcam](https://github.com/ClodeMaxxing/W10MDashcam) is a 4K dashcam, forked from W10MSecurityCam 1.1.

Each has its own identity, so they install side by side, but only one of them can use the camera at a time.
