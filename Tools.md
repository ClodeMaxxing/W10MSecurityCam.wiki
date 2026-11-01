# Tools

All PC scripts are in the repository's `tools` folder. Put the phone's IP address in `tools\phone-ip.txt` (one line, not
committed); the scripts read it.

| Script | What it does |
|---|---|
| `Build-And-Deploy.cmd` | Builds Release ARM and installs it on the phone (USB first, then Wi-Fi). Finds Visual Studio 2019's MSBuild with vswhere (the 2019 Community path if vswhere is missing). Log in `tools\build-deploy-log.txt` |
| `Install-Only.cmd` | Reinstalls the last build |
| `Soak-Monitor.ps1` | Long-run recorder with graphs: see [[Soak testing]] |
| `Monitor-Portal.ps1` | Logs whole-phone CPU, GPU and battery from Device Portal once a minute to `tools\portal-monitor.csv`. Pair once with `-Pair PIN` |
| `Get-Phone-Log.cmd` | Downloads the phone log to `tools\phone-log.txt` (USB first, then Wi-Fi). Needs the *Log page* switch on (Network and login); no login |
| `Set-Camera-Login.cmd` | Sets or resets the stream login over USB (asks for the current login first; an empty new password resets it to admin / admin) |
| `set-camera-config.ps1` | Sends settings over USB, for example `-Body "format=3840x2160@30&bitrate=12"`. Takes the current login with `-User`/`-Password` or `W10M_USER`/`W10M_PASSWORD`, otherwise asks |
| `Test-RTSP.cmd`, `Test-USB-Video.cmd` | Play the stream for 15 s over Wi-Fi or USB, check it and save it |
| `test-rtsp.ps1` | The RTSP test itself: `-Seconds`, `-User`/`-Password`, `-Udp`, `-NoSave`, `-Abrupt`, `-NoAudio` |
| `check-http.ps1`, `check-snapshot.ps1` | Check the web endpoints, fetch snapshots |
| `Crash-Dumps.ps1` | Windows crash dumps through Device Portal: `-Pair PIN` once, `-Enable` (again after each app update), `-List`, `-Get` (downloads W10MSecurityCam's dumps to `tools\dump\`), `-Disable` |
| `Enable-Crash-Dumps.cmd`, `Get-Crash-Dump.cmd` | Switch crash dumps on and list them / download them |
| `Sync-Core.ps1` | Compares the source files W10MSecurityCam, W10MDashcam and W10MWebCam share (`-Check`) or copies one app's copy over the others (`-Fix -From APP`); needs all three repositories |
| `Remove-Dead-IpOverUsb-Keys.cmd` | Optional, as admin: removes leftover LumiaCam IP-over-USB registry entries |

## Device Portal

Device Portal (Settings > Update & security > For developers) pairs with a PIN, like the deploy tool. Besides installing
apps it gives CPU, GPU and battery readings and the app's **crash dumps**. Crash dumps were how the 1.9.7 start-up crash
was found (an exception escaping the native sink's worker thread). `Monitor-Portal.ps1 -Pair PIN` pairs and stores the
session cookie outside the repository; `Soak-Monitor.ps1` then adds a GPU graph. `Crash-Dumps.ps1` uses the same kind
of pairing (one made by a sister app's tools is reused). Windows only keeps dumps for the app after collection is
switched on, and the switch is per installed version: run `Enable-Crash-Dumps.cmd` again after each update.

## Settings over USB and HTTP

`/camera/set` takes form fields such as `stream=start|stop|restart`, `format=WIDTHxHEIGHT@FPS`, `bitrate=MBPS|auto`,
`camera=auto|manual`, `focus=auto|once|0-100`, `exposure=auto|MS`, `wb=auto|KELVIN`, `powersave=on|off`,
`savepower=on|off`, `torch=on|off`, `user`, `password`. It needs the login on every port, the USB cable included (any
program or web page on the PC the phone is plugged into can reach the USB port), plus the header
`X-Requested-With: W10MSecurityCam` and the phone's address as `Host` (127.0.0.1 or localhost over USB, an IP address
over Wi-Fi). `/config` (USB only, same login and header) also takes `audio`, `udp`, `snapshot` and `basic`; see
[[Settings Reference]].
