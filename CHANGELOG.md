# Changelog

Every public release of AlphaNav, newest first. Each version's installers are on the
[Releases](https://github.com/giomengu/alphanav-releases/releases) page.

<!-- releases: the publishing workflow adds each new version below this line -->

## 1.5.1

**Smart route and Smart goto**
- Smart route finds the way round the land. Draw a start and a finish on the chart and press Smart route: it uses few legs, puts a gate in the straits and tells you which side to leave each mark.
- Other ways round are drawn as whole routes, each with its name and length. Press a name to take that one; the shortest is always there.
- Smart goto, under Goto, takes you to a point round the land instead of straight at it.
- How far off the land and how many legs is up to you, in Settings ▸ Smart route. Both come with the routing licence. They know land and your blocking zones, not depths, traffic schemes or bridges: always check the route on the chart.

**Routing**
- Long passages use much less memory and finish faster, and no part of the passage is without land.
- Straits and narrow passages are found before the routing starts and sailed in shorter steps. You can change this in Advanced ▸ Land and straits.
- A routing can be stopped while it runs.

**Courses and routes**
- Lay a race course (windward–leeward, triangle, or the marks of your route) for as many laps as you need.
- Hide a route from its popup on the chart.
- Clearer icons for routes.

**Boats and lists**
- Settings ▸ Boat is simpler: add, copy, switch and edit boats in one place, and send or receive them under Sharing.
- Lists update at once when something is added, renamed or deleted, on your other screens too.
- Select several weather files and delete them together.

**Connections and maps**
- Connect to another AlphaNav on the boat to read its live data and AIS. It only reads. New: please tell us how it works on your boat.
- Add an online map by its TileJSON address, and choose how its layers are drawn.

**Also**
- Export a meteogram as PDF.
- A motion sensor that does not start now says why.
- New guides: moving a boat to another computer, and reading and saving logs.
- Fixed: asking again for a Squid forecast could fail.

## 1.5.0

**Your account**
- AlphaNav now asks you to log in, once on each device. Create a free account with your email in the app. Until then it shows the map only. After that it works without internet.
- Your licence comes with your account: it is in Settings ▸ Account with its end date, and AlphaNav reminds you before it ends. A key you already entered is added to your account.
- Updates now download with your account.

**NMEA 2000 and B&G**
- Send B&G's own values (target wind angle, target speed and more), which B&G displays use for laylines. New, and not yet tried on every display: please tell us how yours behaves.
- Outputs can be written to a file, so you can check them without a network connected.
- The sentence editor is simpler: a list of what is sent, the details beside it, and a + button to search everything available. File and rate settings have their own Export settings tab, and new outputs name themselves.

**Your boat**
- Every boat setting is in one place, Settings ▸ Boat: size, polar, sail chart, sails, engine, sensors and start. Fields can be switched off or left empty, and they all move with the boat file.
- The sail chart belongs to the boat, like the polar, and is no longer chosen in Calculations.

**Race start**
- Expedition's acceleration, rate of turn, brake and polar tables can be read into the start model.
- The start settings look and work like the other settings.

**Files**
- Import a file right beside the list you choose it from.
- Polar lists show polars, not the files behind them.

**Raspberry Pi**
- The app opens at the Pi's address with no port number; the admin page stays on 3003. Both can be changed.
- When the Pi has no network, a window on both pages lets you choose a Wi-Fi network.
- The admin page on 3003 asks for the login too.

**Fixes**
- Expedition polars could not be used as the start polar on Linux and the Raspberry Pi.
- Recordings of our own NMEA 2000 output play back at the right times.
- Security fixes.

## 1.4.9

**Race start**
- The timer widget has a second view, **Line**: the start line with no map, wind up, the pin on the left and the start boat on the right, drawn like the map (the start gate, the route's marks, the laylines, your own boat). Beside it: time to burn, time to the line and how to get there, distance below the line, bias, time to each end, and the four turns.
- A start engine on the processor works these out from your boat's turning (rate of turn, smallest radius, speed lost in a turn), acceleration and a start polar (white sails, chosen in the timer's settings ▸ Start model). The main numbers are also fields (`start.timeToBurn` …) for any widget, alarm or log.
- The start ping buttons are in order pin, start boat, first mark; the start boat is always the starboard end.

**Timer sound**
- The timer's settings have a Sound section: the chime, its own volume, a test button, and whether this device sounds the signals at all.
- A new signal option beeps every second over the last 10 seconds.
- Every alarm type has its own volume (Settings ▸ Alarms).

**Settings**
- On a wide screen a section's cards are a list on the side with the open card beside it, like the settings on a Mac; on a narrow one the list opens each card. Every card has an icon in the section's colour.
- Settings ▸ Boat is grouped (This boat, Boats and environments, Sharing, Data); exporting and importing an environment are one card.
- Card descriptions in the settings list are at most two lines.

**Logs and replay**
- Connection recordings (`.jsonl`, `.jsonl.gz`) can be picked for upload and replay.
- A replayed NMEA 2000 recording from another computer shows its values again (they were taken as days old).
- The Log Viewer draws the log on the map as soon as one is picked, so the boat and the instruments move while it replays.

## 1.4.8

**Routing**
- The isochrones are drawn again while a routing computes, on every installed app: they had stopped after the first step.

**Map**
- On a phone or tablet, the popup from a long press on the map shows the forecast at that point again, instead of "No weather loaded at this point".
- An AIS boat that sends a heading far from its course (more than 45° while it moves faster than 2 kn) is drawn along its course, so a transponder with a wrong compass no longer shows a boat sailing sideways.

**Instruments**
- When several devices on the NMEA 2000 bus send the same value, each value comes from one device, the fastest, instead of whichever sent last. A slow, wrong heading from an AIS transponder no longer flickers into the boat's heading while the course computer sends it ten times a second.
- Settings ▸ Fields shows which bus device each value comes from, by address and name.
- AlphaNav no longer reads its own NMEA 2000 output back as input, and does not send a value onto the bus it read it from.
- AlphaNav asks each device on the bus for its product information, so devices are listed by name.

**Boat log**
- The boat log can record 20 and 25 times a second.
- A recording cut short by a power loss is recovered with its real start, end and number of records.

**Raspberry Pi**
- The Pi sets its clock from the GPS after a power cut when it has no internet time (a Pi has no clock battery).
- The system log is kept across restarts (at most 200 MB), so a problem can be looked into after a reboot.
- The wired network is only brought up when a cable is plugged in.
- The processor runs at a higher priority, and reports the installed version.
- Fixed an error when a plugin's web connection closed.

## 1.4.7

**Racing**
- The race timer is redrawn: the time takes the whole widget, with Start / Sync always in sight in a bar at the top and the other keys folding into menus when the widget is small.
- Start signals: a countdown chimes at 5, 4 and 1 minutes, 30 s, 10 s and the start, chosen in the timer's settings. They ring on the boat computer, so every screen and the phone hear them even with the timer closed, and the boat's sound outputs can play them (the Timer signal alarm type in Settings ▸ Alarms).
- Ping the start line from the timer: the start boat, the pin and the first mark, from our bow, by a distance and bearing from us or from another boat, or by latitude and longitude. The pings move the followed route's start gate; with no route followed, a Race start route is made once all three are set.
- Boat settings have GPS to bow, so a ping from the bow is where the bow is.
- The start gate waits for the gun: crossing the line in the prestart never moves the route on, and a boat over early has to go back and cross again.
- The gate card shows a red P or a green S, the bias and the time to the line over a bar that turns greener the longer starboard is favoured. A new Next waypoint map card shows the bearing, distance and time to it.

**Route following**
- A mark counts as passed when the boat came close and is clearly sailing away again, so an imprecise GPS, a mark charted a little off or bearing away early no longer leaves the route stuck on a mark already rounded.
- A line (start, gate, finish) only counts once the boat was clearly behind it, so GPS jitter at the line is never a crossing.
- Laylines stay on when going from a followed route to a goto.
- Moving or renaming a mark moves the routes through it too.
- A routing from a route that begins with a start gate starts just behind the middle of the line.

**Instruments**
- Fields show their standard short name (DTW, BTW, TTG…) and the unit's symbol (nm), everywhere.
- The built-in calculations take the standard names on every install; ones you changed stay yours.
- The Instrument grid has pages, as tabs, each with its own instruments and grid size; edit them from the widget's header. Instruments now fill their cells exactly.

**Boat log**
- The processor's history is now the built-in boat log, free on every install and on the phone: set its rate, its fields, AIS and events in Settings ▸ Boat log; a new file each day or hour; kept so many days and at most so many MB. A day or a session saves as an AlphaPerf document.

**Phone and tablet**
- The sheet floats above the bottom of the screen, is easier to drag, and shows the open widget small when collapsed, or its widgets as labelled buttons.
- The way back from a widget sits in the widget's own header.
- A map that is not live has a Live button beside its settings, and its outline turns purple.
- The local and UTC clocks are off the top bar on phones by default.
- Connections start with the AlphaNav boat computer and show each connection's address.
- Settings opens each section as its own page.
- Route and waypoint exports open the share sheet; waypoints export to GPX.

**Maps**
- The map's attribution starts folded.
- The own boat's past position (the ghost) is drawn at the boat's own size.
- The map layer list moves layers with arrows.

**Lists**
- Route rows fold their actions on a narrow list like the waypoint rows.

## 1.4.6

This release replaces 1.4.5, which had several Windows problems: please update every Windows machine. It also brings a new polar view.

**Windows**
- Downloading ECMWF weather no longer fails when another program has a cached field open.
- A GRIB folder such as C:\Charts is accepted as a full path, in the setting and its folder picker.
- Requests carrying the numbers 0 and 1 read them as numbers again (they were taken as true and false), which broke several settings and tools. This affected Linux too.
- Plugins are found as installed, so Radar can be rolled back.

**Instruments**
- The IMU heading reads 0° at north instead of 360°.

**Desktop**
- The first time the window is closed, AlphaNav asks what closing should do: quit (the default) or keep running in the system tray / menu bar. Change it later in Settings.

**Polars**
- The polar diagram is redrawn: a half circle with 0° up, the curves coloured by wind speed, the chosen wind speed in bold, best VMG up and down marked and in cards under the diagram, a tap or the mouse reads angle and speed, zoom and pan.
- A General tab holds the polar shown and its settings: a Polar % to draw the polar at a share of itself (blank: the boat's own), curve colours, which wind speeds show, and what is drawn over the curves. The list of polars is under them.
- The XY view is drawn the same way and can be edited like the polar.
- Scatter: a polar can keep each wind speed's curve as a few points you drag anywhere, add (double-tap) and remove, the curve smooth through them. Its table follows the points and is saved with them, so routing and the instruments sail the curves you see. Expedition and FARO files keep their own points when imported and exported.
- Saving writes the whole polar at once.

**Maps and weather**
- A deleted GRIB file leaves the map.
- Zoom, centre on boat, fit and follow are in a second toolbar at the middle right of the map.
- While a routing computes, its isochrones show as they grow, also for a routing made of several runs.

**Phone and tablet**
- The setup wizard shows on the first start, and the device's own location is a connection from the start.
- Under the sheet's widgets, All widgets lists every widget the device can run, and Edit arranges them.
- A new install's map is OpenWaters Seamap.

**Help**
- Settings ▸ Help has setup guides, workflows and a tutorial for each widget, with pictures of the real screens and buttons that open what they describe.

**Widgets**
- A widget header's buttons fold into menus when the widget is narrow, instead of wrapping onto a second line.

## 1.4.5

This release brings everything from the 1.4.4 beta to every machine, with the changes below. Much of what runs behind the screens moved to AlphaNav's own Swift core in 1.4.4, so please report anything that behaves differently from 1.4.3.

**App modes on the computer**
- The desktop app has the phone's modes (Settings ▸ App mode, or the app menu ▸ App Mode): This computer, Boat + this computer (the boat computer's live instruments with charts, weather, routing and marks here) and Boat screen (the boat computer's own screens). Pair with a code made on the boat in Settings ▸ Devices and roles. Hybrid is shown as coming.

**Instrument outputs**
- A new NMEA 0183 export over UDP broadcasts to the network by default (port 10110), so phones and tablets on board receive it; its address and port can be changed later, and creating one no longer hangs on "loading…".
- The UDP export carries AIS too.

**Phone and tablet**
- The Android app draws edge to edge, and in Boat screen its App mode settings work from the boat's own page.

**Marks, boats and environments**
- Import a GPX file from the Waypoints panel (the Waypoints widget and Map items ▸ Waypoints): its waypoints and routes are added; importing the same file again adds nothing twice.
- Waypoints made on the phone go to the boat it is connected to, with no second pairing.
- Share boats and environments as .alphanav packages: import as a new environment or merge into one.
- The boat's sensor offsets now correct what comes in: GPS antenna position, compass, depth, speed and wind angle.
- A boat's .ctz logs are listed under its profile.
- Settings ▸ Boat ▸ Performance keeps the share of its polar the boat sails at; a routing with Polar % blank uses it.

**Routing**
- The isochrones open to the whole span asked for, and go round land instead of stalling against it.
- Routings can be renamed, exported as one .anrouting file and imported.
- Pivot is the analysis tool: every point of every isochrone, its way back and its children; it stays on after a reload.
- Routing debug and routing tests are back in developer mode; test results survive a reload and open for analysis.
- Routes, GRIB files and weather sets are offered in the routing form as soon as they are saved.

**Maps**
- A zone reshaped from the map's toolbar ends the edit with its changes saved.
- Map overlays scroll without a wide scrollbar on Windows and Linux.

## 1.4.4

This is a beta: it is offered only to machines on the beta channel. Much of what runs behind the screens moved to new code, so please report anything that behaves differently from 1.4.3.

**Logs**
- The Log Viewer replays a log as its own boat: the whole track is drawn grey, and the part sailed up to the replay time takes your colour and thickness.
- Track options are the map's own: a fixed colour, or coloured by any field of the log.
- While a log replays, the whole app shows that moment: a REPLAY pill in the top bar (with Live to come back), a frame around every widget showing the past, and instruments showing the log's values. The autopilot always stays on the live boat.
- A map can go back in time on its own: the other boats stay live, with faded "ghosts" where they were.
- Remove from map takes a log off the map; a log's track breaks where the logger was off instead of drawing straight lines between outings.

**Maps and screens**
- Drop-down lists no longer widen the panels around them.
- Long, dense tracks stay visible when zoomed out.

**Navigation**
- Inshore routes are rounded and geodesic by default, and gates are crossed at their shortest point.
- Track sessions, timers and variables.

**Under the hood**
- Sign-in and pairing, licences, AIS and its alarms, web AIS, instrument settings and outputs, autopilot settings, the NKE remote keypad, instrument discovery, the hardware monitor, logs, boat models, race tracking (YB, Adrena) and plugins (radar) now run in AlphaNav's own Swift core, the same on the desktop, the Raspberry Pi server and, later, the phone.

**Beta versions**
- Settings ▸ Updates ▸ Beta versions (in developer mode) keeps a machine on the beta channel. On a Raspberry Pi server: `sudo alphanav-server update --beta`.

## 1.4.3

- Fixed: 1.4.2 saved the map presets over and over (about 80 times a second) as soon as a map was open, keeping the processor and the fan busy and writing to disk constantly. Presets are now saved only when they change, and an unchanged settings file is never rewritten.
- Raspberry Pi server package: its build no longer fails after the package is made.
- Faster installer builds: the shipped programs share one build.

## 1.4.2

- Weather sets: a set is the weather you sail and show, field by field (wind, gust, waves, current, pressure…), each field from one or more forecasts with fallback, rollover or blend, and adjustments (percent, time shift, turn, limits). A set keeps its downloads and how often to refresh them, shows each field's freshness, and exports as its structure or as a full package (.anweather). The GRIB widget has a Weather sets tab: the chosen set as a dashboard of field cards, and all sets in a list.
- Maps: each map shows a weather set, or files chosen field by field.
- Routing: choose a weather set, or GRIB files in a table (wind, current, and files for the move rules). Move rules can use the weather's other fields (gust, wave height and period, pressure, air temperature) at each step.
- Routing runs in the Swift services on the desktop and the Pi for every kind (single, arrive-by, reverse, variation, ensemble, competitor, pivot, sail charts), with the same results as before. Older runs open as they were.
- Routing: sail and motor propulsion, adaptive time steps, apparent wind on every point and in the rules, a tack hold in minutes, live boat and map time following the leading isochrone, an ETA corridor, reverse isochrones in the task queue with progress. Start from the boat: its last position is read again on every rerun.
- The routing form: route and weather in their own sections; start from Pick, Boat or Route start, go to Pick or Route finish, with waypoints and marks in the lists; refresh the routes beside the route.
- Isochrones are stored about 15 times smaller and draw faster.
- Maps and charts are served by the Swift tile service on the desktop and the Pi (providers, cache, your own map sources and chart files). CM93: clearing a map's cache shows charts added since at once.
- Alarm rules and alarm outputs (NMEA 0183 ALR, serial, GPIO, scripts, sound) run in the instrument core. The desktop app follows alarms itself for its badge and notifications, AIS collision and distress included.
- Boats and environments: each environment has its own marks, routes and zones; Common shares them between environments; boat profiles with dimensions and sensor positions; 24 h history kept by the core.
- Desktop: the window opens first with a status page; servers restart on their own if they stop; quit waits for them; keep running in the tray, start at login, keep awake, mute alarms; updates keep the previous version.
- Polars: .pol tables written with decimal commas (1,31), as European spreadsheets do, now import correctly.
- The bottom bar is either on (always shown) or off; on by default.
- New installs: orange accent, wind shown on a new map, refreshed weather looks.
- Phones: top bar zones and controls fit narrow screens; map files from chosen folders; Dynamic Island values chosen apart from the Live Activity.

## 1.4.1

- One progress bar for all long work: GRIB downloads and conversions, routing runs and other jobs show in the app's progress bar, including work started on another screen. GRIB conversion now reports its percentage as it goes.
- The top bar has a bottom-bar companion: the same items in three bottom zones, taking no room while nothing shows.
- iPhone and iPad: downloads and routing runs keep going in the background for as long as the system allows (iOS 26 shows them in the system's progress); when that time ends they pause, never cancel. Polars and sail charts work on the device with no Core (Polar, Polar Lab and Sail Chart widgets), with the server's shipped polars copied in once. A routing's live steps no longer pile up behind a busy page: the newest step always shows.
- Settings: the boat, pilot and maintenance sections are their own pages; Diagnostics opens by default and shows which app you run. Developer mode counts the remaining taps on the version line.
- Developer mode: record a performance log and send it from the device, and turn blur effects off to compare frame rates.
- Maps open north up with rotation locked (the North up button frees it), and the 3D button has three states: off (flat, tilt locked; how a map opens), free (tilt by gesture) and on (tilted).
- The routing popup and hover labels open next to the point you click: a tall toolbar in a top corner no longer pushes them down the map or shortens them.
- A widget opened as a full page (mostly on phones) shows the progress bar too, and the app stays responsive while a GRIB downloads: progress reaches the screens a few times a second instead of on every step, and a full page no longer blurs the live map behind it.
- The background tasks pill stays small: a ring with how far the work has got and how many things are going on (the details on hover and in its panel).
- The weather toolbar uses the whole line when it fits beside the other top overlays; when it does not, it wraps into the fewest rows with the same number of buttons on each.
- Map fixes: boat vectors, rings, tracks and routing layers follow the map style and visibility more reliably.
- Phones: better default workbench layouts.
- Weather between forecast steps: the map can blend the two steps around the time instead of holding one until the next, on the GPU, for every weather layer (colours, contours, barbs, arrows, flow). Settings ▸ Power, per device: off, or updated every hour, 15, 5 or 1 minutes of forecast time; automatic follows graphics power (5 minutes on high, 15 on medium, off on low).
- The point popup (long press or right click) leaves the map free: it pans and zooms under the card, which follows its point; a tap on the map closes it.
- The timeline no longer shakes back and forth while you scrub it on a busy page: each move goes on from the time it last sent.
- The routing popup: as wide as the other popups, opens at the tap, with a wind dial (heading, wind, the angle to port or starboard) beside the numbers; each routing card keeps its own log; the run menu is drawn above the page.
- iPhone and iPad: keeps running in the background like a navigation app (Settings ▸ App mode, on by default); the Live Activity ends when the app closes.
- iPhone and iPad: the start screen has the AlphaNav logo and a Widgets & Live Activity page: the Live Activity's values and style (numbers, or a wind dial beside them), logo and last-updated time, how to add widgets, alarm notifications and running in the background. The app keeps these settings for every mode; Settings ▸ App mode shows the same ones.
- Widgets: each shows the AlphaNav logo and when its values were last updated (orange when old), both optional. Instruments can be gauges and dials as well as numbers and graphs; a new Wind widget draws the boat's heading, the wind and its angle; Route target points an arrow to the next point (off the bow when the heading is known) and shows how far off the track the boat is.
- iPhone and iPad: going to the background no longer locks the app on its return (the boat's data waited for the paused page and ran all at once); the page's connections pause and reopen fresh.
- The Live Activity is edited on a preview of the Lock Screen and the Dynamic Island, in the app's start screen and in Settings ▸ App mode: tap a value to change it. Units sit under the numbers so long values keep one line, and the widget gallery shows sample values. Settings ▸ App mode follows the standard settings cards, with the modes as cards to choose from.
- iPhone: the widgets and the Live Activity keep their values in the background (This device, Boat + this device), an alarm still ringing when the app leaves is notified, the "updated" time no longer moves on without new values, the Live Activity no longer turns stale while values hold steady, the page loads again if iOS ends its process, and a token the boat no longer accepts shows the pairing notice.
- Server: the JavaScript alarm checker is gone (the instrument core checks alarm rules); the Node field list reader is gone (the processor keeps the fields).
- iPhone (This device): alarm rules are kept and checked on the phone itself (depth, wind, anchor watch, calculations), and ring as notifications with the screen off; the Alert Manager widget works with no boat computer.
- iPhone: a routing run cut off by the app closing shows as interrupted instead of disappearing.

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
