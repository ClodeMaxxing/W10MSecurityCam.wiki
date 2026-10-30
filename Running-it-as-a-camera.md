# Running it as a camera

## Placement and power

- Keep the phone on a **wall charger** with **W10MSecurityCam open** on screen. Windows 10 Mobile takes the camera away
  when the screen locks or another app opens; the app keeps the screen on but black.
- A wall charger works better than a PC USB port. The original 15 W charger is about the limit at 4K: the phone itself
  uses several watts, so the battery only gains slowly (the Power tile shows the real balance).
- Keep the phone out of direct sun and give it some air. Heat is the main limit (see [[Heat and power]]).
- After a reboot or power cut someone has to open the app once; it then starts streaming by itself.

## Choosing settings

| Use | Suggested |
|---|---|
| Lowest heat, longest life | 1080p at 24-25 fps, 4-6 Mbps |
| General use | 1080p30 at 6-8 Mbps, or 4K25 at 12-16 Mbps |
| Most detail | 4K30 at 16-24 Mbps (runs warmer; the NVR must decode 4K) |

4K30 has been tested over 2.4 GHz home Wi-Fi at 8, 12, 16 and 24 Mbps with a full 30 fps and no lost packets.

## Phone settings that save power

An app cannot change these, but you can: turn on Battery Saver, turn off background apps, use airplane mode with Wi-Fi
switched back on, turn off Bluetooth, NFC and location, turn off "Hey Cortana" and the glance screen, turn off sync and
automatic updates, use 5 GHz Wi-Fi, close every other app, and switch Device Portal off when you do not need it.

## NVR setup

Use `rtsp://USER:PASSWORD@PHONE-IP:8554/live` and choose **TCP** as the transport if the NVR asks (Frigate/ffmpeg:
`-rtsp_transport tcp`). The stream has one H.264 video track, plus an AAC audio track when microphone audio is on.
Watch `http://PHONE-IP:5001/status` from your monitoring tool if you want alerts.

## Safety nets

- **Stall watchdog:** if the encoder stops delivering frames the stream restarts; after two stalls the app switches to
  the slower MP4 engine (**Safe mode**, 1080p cap) until it is reopened or you press **Return to normal mode**.
- **Crash guards:** if the app dies while starting the stream or applying camera settings, the next start uses safe
  defaults. Two failed launches in a row clear the saved settings (the login is kept); the log says "SELF-CHECK".
- **Heat protection:** see [[Heat and power]].
