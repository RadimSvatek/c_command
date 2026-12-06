# c_command

![Overlay widget - clock, CPU bar and audio spectrum](img/overlay-widget.png)

<video src="https://github.com/RadimSvatek/c_command/releases/download/v0.1/c_command_demo.mp4" controls muted playsinline width="720"></video>

![Pitwall - race engineer window](img/pitwall.png)

**c_command** is a modular overlay chassis for Windows - a small kernel
plus independent packages (zip modules) that each add their own data
sources, windows and features. Everything user-facing is a package:
install, update or remove them individually from the app, no reinstall
needed.

- **Overlay widgets** rendered via DirectComposition (per-pixel alpha,
  click-through, dirty-region updates, vsync-rate ticks) or WebView2 -
  clocks, gauges, bars, audio spectrum, free-layout canvas with a
  drag-and-drop editor
- **Three z-order modes** - the overlay can sit:
  - **Always on top** - above all windows (classic HUD)
  - **Always on bottom** - under all windows, over the desktop
  - **Under icons** - a true live-wallpaper layer between the wallpaper
    and the desktop icons (works on Windows 11 24H2 "raised desktop")
- **SimHub telemetry** - racing sim data (speed, gear, laps, deltas,
  tyres, fuel) over WebSocket, plus a pitwall race-engineer window
- **Pitwall (`c_pitwall`)** - a race-engineer window built from movable
  cards: position tower and relative standings (multiclass colours),
  live timing with sectors and delta-to-best, lap history, G-G circle,
  track map, radar, tyres and brakes (temps, pressures, wear, compound),
  fuel and strategy (consumption, laps left, fuel to add, pit window,
  pit loss and rejoin prediction), engineer KPIs (pace, consistency,
  warnings), electronics (ABS/TC levels, ERS/boost), session info and
  an event feed. Le Mans Ultimate is supported including Virtual
  Energy tracking (per-lap use, laps estimate, energy to add, stint-end
  margin). Cards can be reordered by drag, hidden, flipped to settings
  or moved between extra pitwall windows.
- **Hardware monitoring** - sensors via LibreHardwareMonitor drivers,
  hardware info panels, OBD-II/KKL vehicle diagnostics
- **Fan control** - motherboard fans via SuperIO/PawnIO with safety
  watchdog restore (guardian recovers fan duty after a crash)
- **Audio** - WASAPI loopback spectrum analyser (12 engines incl.
  Winamp-style, CAVA, RTA 1/3-octave, mel, peak-hold) and media info
- **RGB** - OpenRGB aura channels driven by props

Release artifacts only (installers + packages). No source code here -
sources live in the private c_command-src repository. Updates and packages are served
to the app from this repo's GitHub releases.

- **c_command_setup.exe** - installer (.NET 8 Desktop Runtime required)
- **packages.json** - package index for in-app install/update
- **pkg_*.zip** - individual packages (install/update via the app:
  Module manager > Packages)
