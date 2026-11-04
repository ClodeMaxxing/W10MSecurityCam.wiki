# Heat and power

## Why heat matters

Streaming 4K keeps the camera, encoder and Wi-Fi busy, and a phone has no fan. When the battery gets hot, Windows pauses
charging, and if it gets hotter Windows shows an overheating warning and closes the app.

## How the app detects heat

Windows 10 Mobile gives apps **no temperature reading**, and the frame rate does not show heat either (it stayed at 25
fps while Windows warned of overheating). The app watches the charging state instead: if charging pauses (battery status
"Idle") on a charger Windows reports as adequate, with the battery below 95%, the Temp badge reads **Paused** (amber);
after 20 seconds of that it reads **Hot** (red). A second signal, judged every second from the power reading: when the
phone says "Charging" but the 5-minute average shows the battery draining (a PC USB port with 4K), the battery tile
turns red and an amber **Charger insufficient** notice names the watts, on the phone, the web page and in `/status`.

## Heat protection

When the temperature turns Hot, heat protection switches on (with a chime and a vibration; a short chime when it ends):

- the screensaver goes on, the preview stops (Preview on always included) and stabilization turns off;
- the video drops to **1080p at 6 Mbps** (4K kept the phone hot; 1080p let charging resume within about 30 seconds);
- the flashlight is switched off and locked;
- the status shows **Heat protection** with red warnings on the phone and the web page.

After 30 seconds of charging again, and at least 3 minutes in protection, your own settings come back (the flashlight
stays off but can be used again). If the phone overheats very quickly Windows may still close the app first; it then
restarts into heat protection.

### The Heat protection switch

**Heat protection** under *Power* (on by default, since 1.4) turns the intervention off. Switching it off asks first,
because a hot phone on a weak charger then keeps full video and the screen as set, and drains until it dies. With it
off, a hot phone gets a distinct **HOT, no protection** warning instead: the Temp badge, a red line under the switch,
the web page, the log and a chime; nothing else is changed. `heatprotect=on|off` over `/config` and `/camera/set`
does the same without the question.
Switching it off while protection is running puts your own settings back at once (one stream restart; before 1.4.1
they only came back once charging resumed). Protection also ends when the battery is full and resting on the charger.

## Power figures

| Measured (Lumia 950, 4K, screen black) | Value |
|---|---|
| Net into the battery while charging (4K25, 24 Mbps) | about +2 to +5 W |
| Phone draw on battery (Windows' instant rate) | about 7-10 W |
| Phone / app CPU, preview off | about 21% / 12% |
| Phone / app CPU, preview running behind the black screen | about 37% / 24% (rejected) |

While charging, the app can only see the net power into the battery, not the phone's own use. Unplugged, the Power tile
shows the draw. The reading is a 5-minute average that restarts whenever the charger is plugged in or out.

## What an app cannot do

On Windows 10 Mobile an app cannot stop or limit charging, switch Battery Saver on, read temperatures or change the CPU
speed. It can only use less power itself: lower resolution, frame rate and bitrate, the screensaver, the preview off
and stabilization off. A smart plug that cuts the charger between about 40% and 80% would protect the battery of
a phone that stays plugged in for months; it is an idea, not part of the app.
