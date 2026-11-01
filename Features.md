# Features

The phone screen and the web page (`http://PHONE-IP:5001/camera`) are one design since 1.4: black with green accents,
the same status card, bar buttons and drawers in the same order, so what you learn on one you know on the other. The web
page differs in two things only: it has a *Log in* button, and its own *Web page* switch is locked (the page cannot cut
itself off). A tap on a view-only page goes to the login. Drawers open and close with a tap on their head; the web page
remembers the choice in that browser.

![The web page](https://raw.githubusercontent.com/wiki/ClodeMaxxing/W10MSecurityCam/images/web-page.png)

## The status card

The card sits first, with the app name as its top band and the version at the right. Its header row is the **stream
button**: a tall bar with a green edge light while streaming, a red light that pulses, **STREAMING** / **START STREAM**
(or **HEAT PROTECTION** in red) and the format pill (`4K30`; `SAFE` in safe mode). The button keeps its height whatever
the state. Under it three stream tiles and nine phone tiles:

| Tile | Shows |
|---|---|
| FPS / MBPS / VIEWERS | What the encoder sends right now and how many players are connected (dashes while stopped) |
| Battery | Level and charging state, with a battery bar (amber below 40%, red below 20% or when falling) |
| Wi-Fi | Signal as 4 bars |
| Temp | **Healthy**, **Paused** (amber, charging just paused), **Hot** or **Protect** (red) badge, and **HOT, no protection** when the Heat protection switch is off (see [[Heat and power]]) |
| CPU phone / CPU app | Whole-phone and app CPU with meters |
| Memory | App memory against the 1536 MB limit |
| Engine | **Fast** (the low-latency engine) or **Safe mode** (the fallback MP4 engine, 1080p cap) |
| Latency | Sensor-to-encoded delay inside the phone (about 100-115 ms at 4K) |
| Into battery / Battery draw | Watts into the battery while charging, or the phone's draw on battery, on a 0-15 W bar |

![Status card](https://raw.githubusercontent.com/wiki/ClodeMaxxing/W10MSecurityCam/images/web-status.png)

An amber notice appears while the default login (admin / admin) is in use and when the charger cannot keep up (with the
watts), a red one for heat; **Return to normal mode** appears in safe mode. On the web page, hover or tap a tile or a
small (i) icon for an explanation.

![Hover notes](https://raw.githubusercontent.com/wiki/ClodeMaxxing/W10MSecurityCam/images/web-tooltip.png)

## Service groups

Two boxes under the card, **RTSP** and **WEB UI**, each with a **Wi-Fi** and a **USB** row and the full address to paste.
The dot is green when that way in works: the RTSP rows while streaming (with the viewer count on the right), the Wi-Fi
rows while the phone has an address, the USB rows once a PC has connected over the cable. The phone cannot see the cable
itself (IP over USB arrives as loopback), so a USB row reads amber *cable?* while the phone is on external power but
nothing has connected yet, and grey *no USB* otherwise. A tap opens *Network and login*.

## Preview, Screensaver, Flashlight

Three full-width bar buttons with a short edge light that is green while on, and the state on the right.

- **Preview** shows the camera picture. While streaming with the screensaver on it shows it for 60 s (*ON · 20 s* counts
  down) and the screensaver comes back; otherwise the picture stays until the button is pressed again. Lit, the button
  ends any picture. Touching a camera control or the dark preview area does the same as a press. With *Preview on
  always* set (Power) the bar reads *ON · ALWAYS* and there is no countdown.
- **Screensaver** (on by default) blacks the screen out while streaming: zero brightness, black OLED pixels, the preview
  off. Tap the black screen to read the status for 15 seconds. Preview and Screensaver exclude each other; heat
  protection holds the screensaver on (*ON · HEAT PROTECTION*).
- **Flashlight** (the camera LED) works whenever the camera is open, streaming or not, and switches itself off after
  30 seconds (*ON · 12 s*) because the LED heats the phone fast and cannot be dimmed on this phone. With the stream
  stopped the preview is started quietly to carry the LED and ended with it. Locked by heat protection.

The preview can only start or stop while the stream is stopped (changing it mid-stream stalled the 4K pipeline), so a
Preview press while streaming restarts the stream once, a gap of a second or two for the NVR. The short chirp at each
start and stop is Windows' own recording sound; it follows the phone's Ringer + notifications volume.

## Video

Resolution and frame rate, bitrate and keyframe interval as **picker tiles** (tap one for a themed list), then the
**High bandwidth (over 24 Mbps)** row (up to 60 Mbps; needs 5 GHz Wi-Fi or USB) and **Microphone audio (AAC)** (48 kHz
mono). The default is the highest format the camera offers (3840 x 2160 at 30 fps on the Lumia 950) at 24 Mbps; the
bitrate follows the resolution across the 1080p line (4 Mbps at 1080p and below). Changing the resolution or bitrate
restarts the stream; viewers reconnect within a second or two.

## Camera

Four rows and three tiles:

- **Automatic focus, exposure and white balance**: on for a camera that follows the daylight.
- **Image stabilization** (on by default): off saves processing and heat on a fixed mount; changing it restarts the
  stream once.
- **Focus once and lock**: an on/off row. Off, a press focuses once and locks the lens there (*ON · LOCKED*; *ON · HELD*
  when a hold came from elsewhere); pressed while on, it releases to continuous autofocus.
- **Focus**, **Exposure** and **White balance** tiles, each with an Auto / Manual segment, the current value (the exposure
  tile adds the ISO) and a slider; greyed while automatic.

## Power

- **Heat protection** (on by default): when the phone is hot, 1080p / 6 Mbps, screensaver on, preview and stabilization
  off, flashlight locked, until it charges normally again. Switching it off asks first, because a hot phone on a weak
  charger then drains until it dies; off, a hot phone gets a distinct **HOT, no protection** warning (badge, Power
  alert, web page, log, chime) and nothing else. See [[Heat and power]].
- **Preview on always** (off by default): the preview runs even behind the screensaver, so a tap shows the picture at
  once. Switching it on starts the preview. Costs CPU and heat (about twice the app's CPU); heat protection switches it
  off until charging resumes.

## Network and login, Viewer setup, Details and log

**Network and login** holds the stream address, the *Web page*, *Log page* and *Stats page* switches with their
addresses, *Start streaming when the app opens*, *Allow RTP over UDP*, *Snapshots* and the login. **Viewer setup** gives
the addresses to paste (with the login) and the settings for an NVR (Blue Iris, Frigate, Synology: generic RTSP, TCP
transport, the login, the keyframe note), VLC, OBS Studio and ffplay. **Details and log** shows the technical status
line and the app's log.

## The phone screen

![The phone app streaming (1.3 layout)](https://raw.githubusercontent.com/wiki/ClodeMaxxing/W10MSecurityCam/images/phone-screen-1.3.webp)

The phone shows the camera area on the left and the panel on the right: the status card, the service groups, the three
bars and the drawers, exactly as the web page. While streaming the screen is black with the preview off (Screensaver),
whatever you change on the web page; a tap shows the status for 15 seconds without a restart. The screenshots above are
from 1.3; the 1.4 panel is the web page's layout.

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
| State (JSON) | `http://PHONE-IP:5001/camera/state`, everything the page shows |
| Health (JSON) | `http://PHONE-IP:5001/status` |
| Live log | `http://PHONE-IP:5001/log` (with the *Log page* switch on) |
| Stats | `http://PHONE-IP:5001/stats`, graphs of the last 12 hours (with the *Stats page* switch on) |
| Snapshot | `/snapshot.jpg` (off by default; not possible on the Lumia 950 while recording) |

Optional extras, off by default: RTP over UDP (TCP is more reliable on Wi-Fi), snapshots, Basic authentication for old
NVRs. Every setting, and the fields that can be sent over USB, are on [[Settings Reference]].

## Preview and screensaver: one rule set

The same rules run in W10MSecurityCam, W10MDashcam and W10MWebCam (`MainPage.Display.cs`, kept in step by Sync-Core):

| Control | Where | Default | What it does |
|---|---|---|---|
| **Preview** bar | Main screen | Off | The picture: 60 s while streaming behind the screensaver, otherwise until pressed again. Lit, it ends any picture. |
| **Screensaver** bar | Main screen | On | Black overlay, brightness 0, and the preview stopped while streaming. Tap the black screen to read the status for 15 s. Excludes Preview. |
| **Preview on always** | Power | Off | The preview stays alive under the overlay, so a tap shows the picture at once; the Preview bar reads *ON · ALWAYS*. Costs CPU and heat; heat protection switches it off until charging resumes. |

**Adjusting** (switching *Automatic* off, moving a slider, *Focus once*, or a tap on the dark preview area) does the same
as a Preview press. The preview can only start or stop while no recording runs, so while streaming each change costs one
stream restart (automatic ones at most once a minute, presses always). A preview that disagrees with the screensaver is
fixed with one restart within a second, so the screen is never black with the preview still running unless *Preview on
always* says so. The manual focus, exposure and white balance tiles are always on screen, greyed while automatic.
