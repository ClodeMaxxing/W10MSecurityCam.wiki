# Settings Reference

Every setting is remembered across restarts (the login is kept in the Windows password vault, the rest in the app's
settings). Labels are as they appear on the phone and on the web settings page (`http://PHONE-IP:5001/camera`); some
settings are only on the phone, or only over USB (`/config`, see the end of this page). Changing resolution or bitrate
while streaming restarts the stream; viewers reconnect within a second or two.

## Video

| Setting (phone / web page) | Choices | Default | What it does |
|---|---|---|---|
| **Resolution** (picker tile) | Whatever the camera offers (Lumia 950: up to 3840 x 2160 @ 30 fps) | The highest format the camera offers (4K30 on the Lumia 950) | The video format. Starts the stream, or restarts it if it is running. |
| **Bitrate** (picker tile) | Auto, 1, 2, 3, 4, 6, 8, 12, 16, 20, 24 Mbps; with high bandwidth also 30, 40, 50, 60 | 24 Mbps above 1080p, 4 Mbps at or below; follows the resolution across that line | Encoder target. *Auto* scales with resolution and frame rate: 2-16 Mbps, up to 40 Mbps in high bandwidth mode. |
| **High bandwidth (over 24 Mbps)** | On / Off | Off | Unlocks bitrates above 24 Mbps. Needs 5 GHz Wi-Fi or USB-C; drops frames on 2.4 GHz. Turning it off while a higher bitrate is set goes back to Auto. |
| **Keyframe every** (picker tile) | 0.5, 1, 2, 3, 4 s | 2 s | The keyframe interval asked of the encoder. The Lumia 950's encoder sends one every second anyway at longer settings. |
| **Microphone audio (AAC)** | On / Off | Off | Adds an AAC track (48 kHz mono). The camera restarts; the first time, the phone asks for the microphone. Not in safe mode. |

Not settings: the **stream button** at the top of the status card (START STREAM / STREAMING), the **Preview**,
**Screensaver** and **Flashlight** bars, and (in safe mode) **Return to normal mode**, on the phone and on the web page
alike.

## Camera

| Setting (phone and web page) | Choices | Default | What it does |
|---|---|---|---|
| **Automatic focus, exposure and white balance** | On / Off | On | Off: each of the three tiles below gets its Auto / Manual segment and slider; each can be automatic on its own. |
| **Image stabilization** | On / Off | On | Off saves processing and heat when the phone does not move. Changing it restarts the stream once. |
| **Focus once and lock** | On / Off row | Off | Off: a press focuses once and keeps the lens there (*ON · LOCKED*; *ON · HELD* when a hold came from elsewhere). On: a press releases to continuous autofocus. |
| **Focus** tile | Auto, or 0 (near) - 100 (far) | Auto | Manual starts from where the camera was. |
| **Exposure** tile | Auto, or a time in ms (log-scale slider, limited by the frame rate); the ISO is shown | Auto | Manual starts from the camera's current exposure. |
| **White balance** tile | Auto, or Kelvin (2000-8000 K on the phone; the web page uses the camera's own range) | Auto | Manual starts from the camera's current value. |

The **Flashlight** bar on the main screen (web page too) is not a setting: it works whenever the camera is open,
streaming or not, switches itself off after 30 seconds (the LED heats the phone quickly and cannot be dimmed), and is
locked during heat protection. With the stream stopped the preview carries the LED.

## Power

| Setting (phone and web page) | Choices | Default | What it does |
|---|---|---|---|
| **Heat protection** | On / Off | On | When the phone is hot: 1080p / 6 Mbps, screensaver on, preview and stabilization off, flashlight locked, until it charges normally again. Off asks first and ends a running protection at once; off and hot, a *HOT, no protection* warning and nothing else. |
| **Preview on always** | On / Off | Off | The preview runs even behind the screensaver, so a tap shows the picture at once; switching it on starts the preview and the Preview bar reads *ON · ALWAYS*. Costs CPU and heat; heat protection switches it off until charging resumes. |

The **Screensaver** bar on the main screen (on by default) is the former *Black screen while streaming*: brightness to
zero, black screen and preview off while streaming; it excludes the **Preview** bar. Heat protection forces it on (see
[[Heat and power]]).

## Network and login (phone)

| Setting | Choices | Default | What it does |
|---|---|---|---|
| **Start streaming when the app opens** | On / Off | On | Starts the stream by itself after the app opens (skipped once after a crash while starting). |
| **Allow RTP over UDP** | On / Off | Off | Lets clients that ask for UDP get it. TCP is more reliable on Wi-Fi. |
| **Snapshots at /snapshot.jpg** | On / Off | Off | A still from `/snapshot.jpg`. Not possible on the Lumia 950 while it records. |
| **Login (stream and web page)**: user name, new password, **Save login** | User name and password | admin / admin | One login for the stream, the web page, `/status`, the log, `/config` and snapshots, over Wi-Fi and USB. A new password needs at least 8 characters (a shorter one set before 1.2 keeps working). An empty password resets it to admin / admin; it is never turned off. |

On the web page the **Login** section has *User name*, *New password*, *Repeat password* and **Change login** (8-64
characters; the user name may use letters, digits and `. _ -`). The browser asks you to sign in again afterwards.

## Over USB: /config

`http://127.0.0.1:8020/config` only answers over the USB cable. A POST needs the login (and the current password for a login change), over USB too; a GET is view only:
any program or web page on the PC the phone is plugged into can reach the USB port. A GET shows the current values and
the formats the camera offers. A POST with form fields changes them; it also needs the header
`X-Requested-With: W10MSecurityCam` and `127.0.0.1` or `localhost` as `Host`. `tools\set-camera-config.ps1` does this
(see [[Tools]]).

| Field | Values |
|---|---|
| `user`, `password` | The new login (a new password needs at least 8 characters). An empty `password` resets it to admin / admin |
| `basic` | `on` / `off`: also accept Basic authentication, for old NVRs (default off) |
| `stream` | `start`, `stop`, `restart` |
| `engine` | `normal`: leave safe mode |
| `format` | `WIDTHxHEIGHT@FPS`, one of the listed formats |
| `bitrate` | Mbps (0.5-24, or up to 80 with high bandwidth mode) or `auto` |
| `highbw` | `on` / `off` |
| `camera` | `auto` / `manual` (all three camera settings) |
| `focus` | `auto`, `manual`, `once`, or 0-100 |
| `exposure` | `auto`, `manual`, or milliseconds |
| `wb` | `auto`, `manual`, or Kelvin |
| `powersave` | `on` / `off`: the screensaver |
| `preview`, `keeppreview` | `on` / `off`: the Preview bar, Preview on always |
| `heatprotect` | `on` / `off`: heat protection (off is applied without the confirmation the phone shows) |
| `saveois` | `on` / `off`: stabilization off (`off` = Image stabilization on); `savepower` and `savefocus` are still accepted |
| `torch` | `on` / `off`: flashlight (whenever the camera is open) |
| `keyframe` | 0.5, 1, 2, 3, 4: keyframe interval in seconds |
| `autostart` | `on` / `off`: start streaming when the app opens |
| `audio` | `on` / `off`: microphone audio |
| `udp` | `on` / `off`: allow RTP over UDP |
| `snapshot` | `on` / `off`: snapshots |

During heat protection the screensaver and preview options, format, bitrate, high bandwidth and the flashlight are
refused until charging resumes. The web page's own changes go to `/camera/set`, which takes the same camera, video,
power and login fields but not `basic`.
