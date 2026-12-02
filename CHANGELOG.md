# Changelog

Every public release of AlphaNav, newest first. Each version's installers are on the
[Releases](https://github.com/giomengu/alphanav-releases/releases) page.

<!-- releases: the publishing workflow adds each new version below this line -->

## 1.4.0

AlphaNav now starts and runs without a licence: AlphaNav Free. A licence adds the Core tier and the modules you choose.

- AlphaNav Free: instruments at 5 Hz with the built-in calculations, the open maps, marks, routes and zones, AIS with collision alarms, instrument alarms, the open GRIB providers (one file on the map at a time), one active polar, simple routing (one run, time steps of an hour or more, up to three move rules), layouts and themes. Phones and tablets can always open the boat computer's AlphaNav.
- Core tiers: Advanced (10 Hz, your own formulas, NMEA 0183 output, other devices' apps on the processor) and Pro (25 Hz, motion sensor compensation, NMEA 2000 output).
- Modules: Navigation+ (CM93 and your own charts and map sources, Adrena and KML zones), Weather+ (the weather hub, Squid, several GRIB files at once), Routing+ (everything past simple routing), Performance+ (polar editing, sail charts, tables), Racing+ (race tracking), Data+ (logs and recordings), Integration+ (driving the boat's autopilot from AlphaNav, add-ons, automations). AlphaLink Hybrid Host adds synchronised data with the boat computer.
- Safety is never locked: AIS collision alarms, instrument alarms, and autopilot standby always work.
- Settings ▸ Licence shows what your licence unlocks, the machine ID, where to enter a key, a 7-day trial of everything (once per machine, only when you start it), and giving a licence back to move it to another computer.
- A licence has two activations for a year, one per computer; giving one back frees it for another.
- Keys from earlier versions are replaced: send us your machine ID (Settings ▸ Licence) and you receive your new key at no cost. Until then AlphaNav runs Free.
- What a locked feature needs is shown next to it, with a link to the licence.
- To buy, fill in the request form in Settings ▸ Licence (the Core tier, Hybrid and the modules you want): Send request opens your email with it written in, this machine's ID included, and your key comes back by email.

Boats and environments: where your data lives

- Your settings are now kept per machine, per boat and per environment (a race, a cruise, a delivery). An existing install moves its files into these folders once, on first start, after making a backup.
- The start screen, under the safety notice, shows which boat and environment AlphaNav runs. You can choose another, or make a new one; AlphaNav restarts on it by itself.
- Common holds the marks, routes and zones you want in every environment. Layouts are shared by every environment.
- Settings ▸ Boat brings it together in cards: the boat and environment, the boat file, the display, and the boat's properties.
- A boat travels as one file, an AlphaPerf document (.alphaperf): export it from Settings ▸ Boat and import it on another computer, with its connections, calculations, polars, sails and pilot setup (never the recordings). AlphaPerf opens the same file with the boat's polars, and AlphaNav imports AlphaPerf's own documents as a new boat.
- The boat's display: colours, layouts, map presets and weather presets can be this device's own or the boat's, part by part. Give yours to the boat, or take the boat's. A device meeting a boat with its own display asks once which to use.
- iPhone and iPad: swipe a recent boat computer to the right on the Connect screen to take its boat (polars, calculations, sails) for this device's own instruments; your Wi-Fi gateways stay as they are.

## 1.3.10

- The navigation database (marks, routes, zones, boats, tracks) is upgraded safely, even from very old installs: it is checked first, copied aside, and upgraded all at once or not at all. A database that still cannot be used is left untouched and AlphaNav asks whether to start an empty one; the old file is always kept.
- The 1.3.8 error "no such column: className", which stopped waypoints, routes and boats from loading, cannot come back: every index is rebuilt once.
- Environments: the navigation database now belongs to an environment. Existing data becomes the environment "Cruising"; the previous database file is kept where it was as a backup.
- Positions of passing AIS boats (not our own, not in a fleet, not followed) are kept for 48 hours, so the database no longer grows forever.
- The desktop app's own window is always admin of the backend it runs, even if it was once registered as a guest.
- The first device to register becomes the admin automatically. With no admin, AlphaNav opens the admin setup again (boat, colours, appearance).
- A device that was registered but never made admin, on an install with no admin, is made admin at the next start.
- The iPhone and iPad app keeps its pairing when the boat computer is reached at another address (a new IP, a VPN).

## 1.3.9

- Fixed upgrades of legacy navigation databases so existing waypoints are preserved and new waypoints can be saved.
- Fixed Calculations on the main app and processor admin when a polar is loaded. Imported polars now open automatically in the Polar widget.
- Added text fields, sail-chart formulas, and route waypoint functions. New default fields show the recommended sail setup for the current wind and both upcoming legs, plus the distance from the active waypoint to the next stop.
- Refined the phone map and bottom sheet, weather and routing popups, and the timeline. Route gates use their midpoint, and the weather and routing views include meteograms.
- Added NKE Topline device and settings events to CTZ log inspection and improved NKE pilot state tracking.

## 1.3.8

- Route editing: a dragged point, its legs and their distance labels follow the pointer exactly, the points being edited sit above every other map layer, and a point can be picked up as soon as the editor opens, even while the map is still loading.
- Saving the route you are following updates the navigation at once: the map shows the saved route and the boat keeps heading for the same point.
- The ruler and zone drawing follow the pointer the same way.
- With weather layers shown, the map tools' cursors (grab, crosshair, pointer) are no longer overridden.
- Editing no longer keeps the map busy: routes, zones and the goto line are not redrawn on every style change.
- NKE WiFi Box (USB) as a connection, with exports and opt-in pilot commands.
- Cursor Info: units, field order and the active polar; routing line width per map and per run.
- The navigation database (marks, routes, zones, boats) and the GRIB folder run in Swift, as do routing request preparation and its live progress.

## 1.3.7

- Add an owner's .mbtiles chart from Settings ▸ Map sources ▸ Chart files. Chart files are read without changing them.
- Custom vector styles stay selected, including styles hosted on a retired built-in map's domain.
- Windows serial ports such as COM9 open correctly; Windows absolute paths are preserved for recordings and replay.
- New CM93 maps start with less land detail and chart-production clutter. The optional sub-layers can be turned on in the map settings.

## 1.3.6

- Map overlays are edited zone by zone: the map's zones as a grid of cards, each saying what is in it; open one to see its toolbars, data cards and controls, tap one to change it (order, zone, shown, direction, settings, remove), and + opens a searchable list of everything that can be added. It works the same on a phone.
- Submenus: a button in a toolbar that opens more controls, with a tab beside it as the weather toolbar's. Its button shows the control last used in it, letters, or one of the app's icons.
- Collapsible toolbars, the same everywhere: collapsed at first, open while the pointer is over them, and a click on their icon keeps them open or closed. The weather toolbar is one; the navigation toolbar and your own can be made so.
- The weather toolbar is a standard toolbar: every weather field (wind, gust, pressure, temperature, rain, cloud, waves, swell and their periods, current, sea temperature…) is a control you can move, copy, reorder or put in a submenu, each with its files and settings tab. Their order is the one you set. Gust and pressure are drawn over the wind.
- Power: Settings ▸ Power and the layout menu offer High, Medium (the low-power graphics card and fewer redraws, the wind still flowing), Low (also a lower resolution and the wind still) and Automatic (Medium on battery). A change applies to the maps on screen at once.
- A map whose graphics the system refuses (a graphics driver reset) shows a message and Try again in its own panel instead of stopping the app; the desktop app gets the graphics back after a driver reset without a restart.
- Layouts: switching between layouts, duplicating and pushing to or reloading from the shared copy keep each layout's own content (a layout could show, and save, the one opened before it).
- On a phone: the top bar takes two rows, Split is the default arrangement, a + menu adds and removes widgets in every arrangement, the map in Map + sheet ends above the sheet (its controls stay in sight), and the licence is in Settings ▸ Diagnostics instead of a banner.
- The map's settings button lines up with the toolbars over the map.

## 1.3.5

- AlphaNav now ships open maps only: OpenWaters Seamap, OpenFreeMap, OpenSeaMap seamarks, and CM93 charts you supply. Add any other map you have the right to use in Settings ▸ Map sources: a tile or style address, the key or account it needs (kept on the server, never shown to other devices), its credit, and whether tiles are kept for offline use. Maps saved with a source AlphaNav no longer ships open on the open vector map.
- CM93 charts draw their buoys, beacons, topmarks, lights, rocks, wrecks, landmarks and harbour facilities with OpenWaters' chart symbols, in the right shapes and colours (IALA A and B). Chart symbols: OpenWaters or INT-1, in the CM93 map settings.
- Every map label is in one open font, Fira Mono, served by AlphaNav itself.
- Each map keeps its own settings with its window: base maps, layers, tools and style come back after a refresh exactly as you left them, whatever another map does. Presets are a library: choosing one applies it to that map, Save adds the map to it. The shipped preset is a single Default (OpenWaters, dark).
- Dark mode: water stays blue, with shallows lighter than deep water; labels a chart gives no colour, and coloured ones, turn light with their halo, so no text is lost black on black.
- The coast's shadow under the weather is a smooth drop shadow now (or a glow, or none: Settings of each map, and the weather hub's Coast card).
- A safety notice when AlphaNav opens, and in the server's log at start: AlphaNav is an aid to navigation, not the only means of it.
- Settings ▸ Diagnostics ▸ Legal: AlphaNav's licence and the notices of the open-source software, data and fonts it includes. Fonts are part of the app: nothing is loaded from a font service.
- The default boat polar is a Classe 950.

## 1.3.3

- The processor runs on a core rate (25 Hz by default). Calculations have a default rate and their own, and the screens and every output send on a whole fraction of it: each output picks its rate from those (Processor ▸ Outputs). The screens' rate carries over from the old "publish" setting. Processor ▸ Core sets the core rate and the decoders.
- IMU mounting: say where the sensor's axes point in the boat, or level it with one tap (Processor ▸ IMU). The IMU gives the boat's heel, trim, heading and roll, pitch and yaw rates with the usual signs (heel to starboard positive, bow up positive).
- Motion-corrected apparent wind: a calculation can correct the masthead's wind for the mast's motion and become the boat's apparent wind, which the NMEA 0183 and NMEA 2000 outputs send, with true wind from it. New helpers for heel-levelled apparent wind. Mast-motion helpers now take the IMU's boat rates (formulas that used the raw gyroscope need updating).
- Raspberry Pi server: the processor builds as a fully static Linux program; the IMU's 3 Mbaud serial link and SocketCAN work in it.
- Devices and roles, the processor's own API, the storage core and many fixes from the last weeks.

## 1.3.2

Security update: install it in place of 1.2.9 or 1.3.0.

Before updating from 1.2.9: polars you uploaded were stored inside the app and the update replaces them. Export them from the polar editor first, then upload them again.

- Wi-Fi: earlier versions shipped a set of Wi-Fi networks with their passwords in the app's network settings. This version removes them from your settings and from your saved settings backups the first time it starts. Networks you added yourself are kept.
- Web pages from the internet can no longer change AlphaNav's settings or files, or open its live data, through a browser on the boat's network.
- Polar and other file requests accept plain file names only; an uploaded file can no longer be run as code.
- Your polars and sail charts are now kept in your settings folder, so updates no longer replace them. The app ships one default polar and the default sail chart.
- AIS collision and distress alarms are computed by the instrument core, for VHF and web AIS targets alike.
- Polars, sail chart tables and routing checks now run in AlphaNav's Swift core. GRIB files no longer need Java.
- Routing with a currents GRIB works again.
- Server components updated with security fixes.

## 1.3.0

Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>

## 1.2.9

- Weather routing: a single routing engine, the newer frontier, for every run. It keeps a well-spread frontier at each step, finds routes around land and marks more reliably, and needs no engine or frontier choice any more.
- Weather routing: reverse isochrones, arrive-by, currents, wind and polar percentages and variation sweeps are always available, with no "needs another engine" warnings.
- Weather routing: "Best of N" is a plain option in the Solver section, for ensemble runs with their own beam, temperature and jitter.
- Weather routing: forecasts are read by their time and area index only, so routing starts sooner and uses less memory on large GRIB files.
- Weather routing: earlier saved runs, forms, pivots and automator flows open and recompute on the new engine as they are.
- Web Page widget: a site that refuses to be shown inside another page no longer leaves a blank white box. The widget says why, and offers "Open in its own window" or "Try here anyway".
- Widgets: retired legacy widgets are gone from the widget list. A saved layout that still holds one shows a small placeholder you can remove.
- Updates: the app tidies away downloaded installers and the previous version's files after updating.
- Installers: macOS (arm64), Windows (x64), Debian/Ubuntu (amd64), Fedora/RHEL (x86_64).

## 1.2.8

- Routing: every routing on the map carries its boat at the map's time, between its points and turning with the leg; a settings tab; run names from a template; reverse isochrones and arrive-by fixed; the frontier filters in place instead of copying ~20k nodes a step.
- Licence: the Swift processors (instrument, routing, charts, grib, zones, weather) check the licence themselves, so run on their own they do no work for an unlicensed install. Installs from the repository (development, the Pi) are unaffected.
- A boat's position at a time, for the tracks and the map.
- Installers: macOS (arm64), Windows (x64), Debian/Ubuntu (amd64), Fedora/RHEL (x86_64).

## 1.2.7

AlphaNav 1.2.7

## 1.2.5

Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>

## 1.2.4

AlphaNav 1.2.4

## 1.2.2

AlphaNav 1.2.2

## 1.1.1

Race tracking
- Adrena / FTP position reports: import a .dcc competitor file, passwords included; boats get their class, hulls, foiler flag and colours.
- Race list actions: show track, boat settings, and Route competitor.

Routing
- Competitor routing: route any competitor from its last report, with its own polar and polar % (automatic, or fixed and saved to the boat).
- Live isochrones now show the whole search while the routing runs.

Weather
- Every weather layer in a list with its own settings, and a colour palette per quantity.
- Map popup: all quantities at the point, and a meteogram over time; both configurable and saved with the map.

Map
- Light and dark colours for every map in one table; dark is automatic until you set it. Depth shading keeps its gradient.
- Readable hover labels on routes, waypoints, zones, boats and weather routings; easier to point at routes.
- GRIB downloads show the model's area and only move in the sides of the box that are out of bounds.

App
- Updates: AlphaNav checks for new versions and installs them in place (checksum verified).
- Settings: network access for phones and tablets with its live status; alarm sounds, volume, tone and halo with tests; a clearer Layout tab.
- Collision (CPA) alarms ring and show the halo.
- Tables: drag columns to reorder them, saved per widget.
- Phones: new Map + sheet and Split layouts, a touch-sized workbench, and an instrument strip.
- Instruments: capture and replay recording, logging improvements, NMEA 2000 output over CAN.

## 1.0.7

- macOS: signed with Developer ID and notarised by Apple — it opens with no security warning.

## 1.0.5

- ECMWF 9 km (and 0.25°) downloads are saved as GRIB2 in the GRIB download folder, ready for Adrena and other software.
- GRIB downloads keep going, with their progress, when you switch tabs; an optional notification tells you when one finishes or fails.
- Settings ▸ Map Files is shorter and shows your GRIB download folder.
- macOS: no more Keychain prompt ('Safe Storage') at every launch.

## 1.0.4

- Installs that already had AlphaNav update their database on start (a copy is kept): routes, map
  zones and route marks save again after an update.
- Routing avoids land everywhere with Natural Earth's world coastline built in; CM93 charts,
  OpenFreeMap or OpenWaters can be chosen instead, with Natural Earth wherever they have no data.
- Polar export, rename and duplicate, and every "save as", work in the desktop app.
- Desktop: an AlphaNav menu (About, Licence, Settings, network access), the window opens where it was,
  links open in the browser, a crashed window reloads itself.

## 1.0.3

- Weather routing: variation sweeps — the same routing for a few polar %, wind % or departure times,
  with the band between the routes on the map.
- Licence keys (1, 3, 6, 12 months or no end date) and a 30-day free trial.
- New installs start with the default layout, theme, map and weather settings.
