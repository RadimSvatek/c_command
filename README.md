# c_command

![Overlay widget - clock, CPU bar and audio spectrum](img/overlay-widget.png)

<video src="https://github.com/RadimSvatek/c_command/releases/download/v0.1/c_command_demo.mp4" controls muted playsinline width="720"></video>

![Pitwall - race engineer window](img/pitwall.png)

![Telemetry HUD in Assetto Corsa - position, lap, tyres, fuel, pedals](img/overlay-ac-ingame.jpg)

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
  cards. Cards can be reordered by drag, hidden, flipped to settings
  or moved between extra pitwall windows.
- **Positions and timing** - position tower and relative standings with
  multiclass colours and lapped-car badges, live timing with sectors
  and delta-to-best, lap history, projected finish position, places
  gained/lost since the start and PIT markers including predicted
  pit-due for opponents (per-opponent stint tracking)
- **Reference-lap corner card** - the app records your best lap's
  speed/brake/gear profile along the lap, detects apexes and shows the
  next corner (number, distance, reference speed and gear, distance to
  the reference brake point) plus a positional delta measured against
  your best at the same point on track - more precise than a sector
  delta. The reference is stored per car and track
- **Fuel, energy and strategy** - consumption per lap, laps left, fuel
  to add, pit window, pit loss and rejoin gap prediction, laps to go in
  timed races, remaining pit stops and fuel/energy ratio. Le Mans
  Ultimate Virtual Energy is fully tracked (per-lap use, laps estimate,
  energy to add, stint-end margin, lift-and-coast save percentage)
- **LMU deep support** - via the bundled SimHub plugin plus the game's
  own REST feed: electronics from native telemetry (motor map, regen,
  TC slip, anti-roll bars, brake migration, lift-and-coast), pit menu
  settings (fuel, tyres, repair, brakes), official pit-stop estimate
  with service breakdown and recommendations, weather forecast nodes
  (rain chance, sky, temperature, wind), per-part damage (aero, brakes,
  suspension, tyres), flag state (green/yellow/local/blue/FCY/red/
  checkered), penalties, pit state, start lights, track wetness and
  cloud cover
- **More pitwall cards** - G-G circle, track map with learned GPS
  outlines, radar, tyres and brakes (temps, pressures, wear, compound),
  engineer KPIs (pace, consistency, warnings), driver inputs (steering
  integral, WOT share), session info and an event feed
- **SimHub bridge (`c_command_bridge`)** - the SimHub plugin that feeds
  the sim data channel: demand-driven (only requested props are
  resolved), canonical prop names with per-game raw fallbacks, a
  computed layer for derived flags/pit/DRS state and an LMU REST
  poller. Ships as a versioned package - installed and updated from
  the app's module manager like any other package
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
