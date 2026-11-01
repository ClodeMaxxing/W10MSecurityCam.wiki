# Features

The phone screen and the web settings page (`http://PHONE-IP:5001/camera`) share one look (black with green accents,
the version at the top right) and the same sections. Sections fold away with a click on their header.

![The web settings page](https://raw.githubusercontent.com/wiki/ClodeMaxxing/W10MSecurityCam/images/web-page.png)

## Status

A status card shows the state with a pulsing dot (**Streaming**, **Stopped** or **Heat protection** in red), the
resolution, uptime and viewer count, large fps and Mbps figures, and nine tiles:

| Tile | Shows |
|---|---|
| Battery | Level and charging state, with a battery bar (amber below 40%, red below 20% or when falling) |
| Wi-Fi | Signal as 4 bars |
| Temp | **Healthy**, **Paused** (amber, charging just paused), **Hot** or **Protect** (red) badge (see [[Heat and power]]) |
| CPU phone / CPU app | Whole-phone and app CPU with meters |
| Memory | App memory against the 1536 MB limit |
| Engine | **Fast** (the low-latency engine) or **Safe mode** (the fallback MP4 engine, 1080p cap) |
| Latency | Sensor-to-encoded delay inside the phone (about 100-115 ms at 4K) |
| Into battery / Battery draw | Watts into the battery while charging, or the phone's draw on battery, on a 0-15 W bar |

![Status card](https://raw.githubusercontent.com/wiki/ClodeMaxxing/W10MSecurityCam/images/web-status.png)

An amber notice appears while the default login (admin / admin) is in use, and a red one for heat. On the web page,
hover or tap a tile or a small (i) icon for an explanation.

![Hover notes](https://raw.githubusercontent.com/wiki/ClodeMaxxing/W10MSecurityCam/images/web-tooltip.png)

## Video

Resolution and frame rate (up to 3840 x 2160 at 30 fps), bitrate (auto or 1-24 Mbps), and **High BW**, which unlocks up
to 60 Mbps (needs 5 GHz Wi-Fi or USB). Start/Stop stream. **Stream addresses** opens a pop-up with every address to
copy: Wi-Fi and USB stream, this page over USB, and the live log.

![Stream addresses](https://raw.githubusercontent.com/wiki/ClodeMaxxing/W10MSecurityCam/images/web-stream-addresses.png)

Changing the resolution or bitrate restarts the stream; viewers reconnect within a second or two. Keyframes come every
second. Microphone audio (AAC, 48 kHz mono) can be added on the phone or with `audio=on`.

## Camera

Automatic focus, exposure and white balance, each with its own Auto box and slider, and **Focus once and lock**. Leave
everything on Auto for a camera that follows the daylight. The **flashlight** works only while streaming and switches
itself off after 30 seconds, because the LED heats the phone quickly and cannot be dimmed on this phone.

## Power

**Black out the phone screen**, and **Power-saving camera features**: stabilization off (for a fixed mount) and focus
held once it has settled. Untick the box to choose each.

## The phone screen

![The phone app streaming (1.3): Stop RTSP stream, the service pills, the status card](https://raw.githubusercontent.com/wiki/ClodeMaxxing/W10MSecurityCam/images/phone-screen-1.3.webp)

The whole settings panel, every section open (stitched from screenshots; the phone's address replaced with PHONE-IP):

![Every section of the phone's settings panel](https://raw.githubusercontent.com/wiki/ClodeMaxxing/W10MSecurityCam/images/phone-settings.png)

While streaming, the phone screen is black (zero brightness, black OLED pixels) and the camera preview is off, whatever
you change on the web page. The main screen holds Start/Stop, the status card, **Show camera picture (60 s)**, **Black
out the screen now** and any warning. Video, Camera (with the flashlight), Power, Network and login, and Details and log
fold away.

- Tap the black screen to read the status for 15 seconds.
- **Show camera picture (60 s)**, or touching a camera control, shows the picture until 60 seconds after your last touch.
- **Black out the screen now** ends it at once.

The preview can only start or stop while the stream is stopped (changing it mid-stream stalled the 4K pipeline), so each
of these restarts the stream once, a gap of a second or two for the NVR. Keeping the preview running behind the black
screen was measured and rejected: it doubled the app's CPU use. The short chirp at each start and stop is Windows' own
recording sound; it follows the phone's Ringer + notifications volume.

## Login and security

One login protects the stream, the settings page, `/status`, the log, `/config` and snapshots, on every port, the USB
cable included: any program or web page on the PC the phone is plugged into can reach the USB port. It uses Digest
authentication (the password itself is never sent). Change it on the settings page, on the phone (Network and login),
or over USB with `tools\Set-Camera-Login.cmd`. An empty password resets it to admin / admin; it is never removed. A
forgotten password can be replaced on the phone. Changes need the header `X-Requested-With: W10MSecurityCam` and the
phone's address as `Host`, so another website cannot change settings through your browser. Traffic is not encrypted:
use a network you trust.

A new password needs at least 8 characters (a shorter one set before 1.2 keeps working until you change it). After 5
wrong logins from one address within a minute, that address is refused for 30 seconds (the web pages answer
`429 Too Many Requests`, the stream 401). The login challenge is renewed every 5 minutes; browsers, VLC and NVRs take
the new one by themselves without asking for the password. The pages cannot be shown inside a frame on another site.

The RTSP ports take 8 connections at once, the last one only from the PC over USB. A connection that has not started
playing is closed when it sends no complete request for 30 seconds. The web port (5001) answers at most 16 connections
at once; more get "503 Busy, try again".

## Endpoints

| What | Address |
|---|---|
| Stream (Wi-Fi) | `rtsp://PHONE-IP:8554/live` |
| Stream (USB) | `rtsp://127.0.0.1:8020/live` |
| Settings page | `http://PHONE-IP:5001/camera` or just `http://PHONE-IP:5001` (USB: `http://127.0.0.1:8020/camera`); readable without the login, changes need it |
| Health (JSON) | `http://PHONE-IP:5001/status` |
| Live log | `http://PHONE-IP:5001/log` (with the *Log page* switch on) |
| Stats | `http://PHONE-IP:5001/stats`, graphs of the last 12 hours (with the *Stats page* switch on) |
| Snapshot | `/snapshot.jpg` (off by default; not possible on the Lumia 950 while recording) |

Optional extras, off by default: RTP over UDP (TCP is more reliable on Wi-Fi), snapshots, Basic authentication for old
NVRs. Every setting, and the fields that can be sent over USB, are on [[Settings Reference]].

## Service pills (1.3)

Under **Start/Stop RTSP stream** sit three pills that say what streams where, one line each: **RTSP Wi-Fi PHONE-IP:8554**
(with its viewers), **RTSP USB 127.0.0.1:8020** (viewers) and **Web page ON/OFF**. The dots are green while streaming and
grey when stopped; a tap opens *Network and login*, where the addresses and switches are.

## Preview and black screen: one rule set

The same rules run in W10MSecurityCam, W10MDashcam and W10MWebCam (`MainPage.Display.cs`, kept in step by Sync-Core):

| Switch | Where | Default | What it does |
|---|---|---|---|
| **Preview on the phone** | Camera | Off | The picture while stopped, and while streaming unless the screen is blacked out. |
| **Black screen while streaming** | Power | On | Black overlay, brightness 0, and the preview stopped. Tap the black screen to read the status for 15 s. |
| **Keep the preview running behind the black screen** | Power | Off | The preview stays alive under the overlay, so a tap shows the picture at once. Costs CPU and heat (about twice the app's CPU); heat protection switches it off until charging resumes. |

**Adjusting** (switching *Automatic* off, moving a slider, *Focus once*, *Show camera picture (60 s)*, or a tap on the dark
preview area) lifts the black screen and shows the picture until 60 s after the last touch. The preview can only start or
stop while no recording runs, so while streaming each change costs one stream restart (automatic ones at most once a
minute, button presses always). A preview that disagrees with the black screen is fixed with one restart within a second,
so the screen is never black with the preview still running unless the override above says so. The manual focus,
exposure and white balance sliders are always on screen, greyed while automatic.
