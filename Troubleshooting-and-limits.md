# Troubleshooting and limits

## Common problems

| Symptom | What to do |
|---|---|
| The install is refused (*same identity but different contents*, or an older version) | The version number is unchanged or lower. Install a newer release, or uninstall first (this resets the settings; the login is kept) |
| `WinAppDeployCmd` asks for a PIN | Settings > For developers > Pair on the phone, then add `-pin PIN` |
| The NVR cannot connect | Check the login in the address, choose TCP, check the phone's IP (fixed address in the router) |
| The stream stops when the phone locks | Keep the app open; the black screen is not a lock. Do not press the power button |
| Temperature shows Hot (or Paused) | The phone is too hot to charge. Lower resolution or bitrate, give it air, keep it out of the sun |
| The picture is blurred (sharp for a second after each start) | The focus was locked at the lens's nearest point (lights look like round discs). 1.4.1 switches such a saved focus back to automatic when the app opens; otherwise set Focus to Auto under Camera |
| Stuck at 1080p | Heat protection is on (switch it off under Power for your settings back at once), or Safe mode is running. Before 1.4.1 Safe mode's 1080p could be saved as your resolution: pick 4K once under Video |
| Engine shows Safe mode | The encoder stalled twice or the app crashed. Press **Return to normal mode** on the web page |
| Settings reset after two failed starts | The self-check cleared them (the log says SELF-CHECK). The login is kept |
| A chirp at every stream start and stop | Windows' recording sound; turn down the phone's Ringer + notifications volume |
| The web page says the default login is in use | Change it in the Login section |
| Forgotten password | Set a new one on the phone (Network and login); an empty password resets it to admin / admin |
| A USB tool or `127.0.0.1:8020` asks for a login, or says the phone refused it | Since 1.1.1 the USB cable needs the login too. Give the stream login (`-User`/`-Password` or `W10M_USER`/`W10M_PASSWORD`) |
| A new password is refused ("needs at least 8 characters") | Since 1.2 a new password needs 8-64 characters. A shorter one set before keeps working until you change it |
| "Too many wrong logins - try again in 30 seconds" (429), or the NVR is refused although the login is now right | 5 wrong logins from one address within a minute lock that address out for 30 seconds. Wait 30 s and use the right login |
| VLC or the NVR is disconnected after 30 s without playing | A connection that has not started playing is closed when it sends no complete request for 30 seconds. Since 1.2 this frees the place for other clients. Connect again and start playing; a playing stream is not affected |
| The NVR is refused: "too many connections" in the log | The RTSP ports take 8 connections, the last one only from the PC over USB, so Wi-Fi clients get 7. Close streams you don't need (record and detect streams count separately) |
| The web page says "Busy, try again" (503) | More than 16 connections to port 5001 at once. Close other tabs or monitoring tools polling the phone |

## Known limits

- Lumia 950 only (950 XL untested). Tested only on Windows 10 Mobile 1709, OS build 10.0.15254.603 (ARM).
- The app must stay open and on screen; no start at boot.
- No temperature reading on Windows 10 Mobile; heat is inferred from paused charging.
- The preview can only change while the stream is stopped, so showing or hiding the picture restarts the stream once.
- No snapshots while recording on the Lumia 950.
- Plain RTSP/HTTP (Digest login, no encryption); unicast only.
- One phone camera user at a time: W10MSecurityCam, W10MWebCam (formerly LumiaCam) and W10MDashcam cannot use it at
  the same time.

## Getting the log

Open `http://PHONE-IP:5001/log` (it holds the current run and the end of the previous one), or run
`tools\Get-Phone-Log.cmd` (USB first, then Wi-Fi). Both need the login. Include the log when reporting a problem.
