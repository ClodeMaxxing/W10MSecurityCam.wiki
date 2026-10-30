# Soak testing

`tools\Soak-Monitor.ps1` records the camera's status on a PC for as long as it runs, so a long test can be judged on
numbers rather than impressions.

```
powershell -ExecutionPolicy Bypass -File tools\Soak-Monitor.ps1
powershell -ExecutionPolicy Bypass -File tools\Soak-Monitor.ps1 -Phone PHONE-IP -User admin -Password secret -Every 15
```

Leave the window open; stop with Ctrl+C. `-Csv FILE` continues an earlier run, and `-ReportOnly -Csv FILE` redraws a
report.

## What it records

Every sample (default every 30 s) is one line in `tools\soak\soak-DATE.csv`: streaming, fps, Mbps, viewers, format,
bitrate, engine, encoder latency, battery % and status, charging, net and draw watts, temperature state, heat
protection, phone and app CPU, app memory, Wi-Fi bars, app uptime, screen and preview state, and the busiest GPU engine
when Device Portal is paired. A sample the phone does not answer is recorded as unreachable.

## The report

`soak-DATE.html` sits next to the CSV and is rewritten every minute; open it in any browser and it reloads itself.

![Soak report](https://raw.githubusercontent.com/wiki/ClodeMaxxing/W10MSecurityCam/images/soak-report.png)

*A short 2-minute run against the phone at 4K30 with one viewer. Over hours, the time axis and the memory trend fill in.*

- **Summary:** duration, phone reachable %, streaming %, app restarts, stream stops, fps average and minimum, time with a
  heat warning and in heat protection, battery minimum and last, memory last and maximum, and the **memory trend in MB
  per hour** (a slow leak shows here).
- **Graphs over time** (hover for exact values): frame rate, bitrate, battery (charging shaded), power, CPU and GPU, app
  memory, encoder latency, Wi-Fi, viewers, and a timeline of streaming, heat warning, heat protection, preview and
  reachability.

## What to look for

| Check | Healthy |
|---|---|
| Streaming | 99%+ of the time, with stream stops only where you pressed buttons |
| App restarts | 0 |
| Frame rate | Flat at the set rate |
| Memory trend | Flat after the first hour (a steady rise means a leak) |
| Heat | No heat protection time on a good charger at your settings |
| Battery | Steady or rising on the charger |
