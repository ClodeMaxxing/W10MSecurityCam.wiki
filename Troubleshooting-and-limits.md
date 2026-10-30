# Troubleshooting and limits

## Common problems

| Symptom | What to do |
|---|---|
| The install is refused ("same identity" or older version) | Each install needs a higher version number. Uninstall first, or install a newer build |
| `WinAppDeployCmd` asks for a PIN | Settings > For developers > Pair on the phone, then add `-pin PIN` |
| The NVR cannot connect | Check the login in the address, choose TCP, check the phone's IP (fixed address in the router) |
| The stream stops when the phone locks | Keep the app open; the black screen is not a lock. Do not press the power button |
| Temperature shows Unstable | The phone is too hot to charge. Lower resolution or bitrate, give it air, keep it out of the sun |
| Engine shows Safe mode | The encoder stalled twice or the app crashed. Press **Return to normal mode** on the web page |
| Settings reset after two failed starts | The self-check cleared them (the log says SELF-CHECK). The login is kept |
| A chirp at every stream start and stop | Windows' recording sound; turn down the phone's Ringer + notifications volume |
| The web page says the default login is in use | Change it in the Login section |

## Known limits

- Lumia 950 only (950 XL untested). Windows 10 Mobile build 10.0.15254 tested.
- The app must stay open and on screen; no start at boot.
- No temperature reading on Windows 10 Mobile; heat is inferred from paused charging.
- The preview can only change while the stream is stopped, so showing or hiding the picture restarts the stream once.
- No snapshots while recording on the Lumia 950.
- Plain RTSP/HTTP (Digest login, no encryption); unicast only.
- One phone camera user at a time: W10MSecurityCam and LumiaCam cannot both use it.

## Getting the log

Open `http://PHONE-IP:5001/log` (it holds the current run and the end of the previous one), or run
`tools\Get-Phone-Log.cmd` over USB. Include the log when reporting a problem.
