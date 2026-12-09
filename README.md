# Better A2 — ESP, Automation & Combat Analytics

**An integrated Windows application for AION 2 Global Steam: ESP, automatic gathering, MOBFARM, route playback, character tracking and combat analysis.**

Better A2 brings game information and automation into one desktop workspace. It combines an external ESP overlay, interactive maps, resource gathering and monster farming with character data, live damage/healing analysis, loot tracking and saved encounter history.

[Downloads](https://github.com/no-square/bettera2/releases) · [Roadmap](https://github.com/no-square/bettera2/blob/main/ROADMAP.md)

## ESP and in-game overlay

Configure supported object categories, labels, distances, colours and target information through the desktop interface.

The in-game overlay includes a compact main bar, a movable combat panel and a separate pet tracker. Panels can be positioned, sized and configured independently. Gathering, MOBFARM and route controls show their active state.

ESP settings, map layers and automation filters serve different purposes and can be adjusted separately.

## Automatic resource gathering

**F9 AutoGathering** selects eligible live resources, approaches them and sends collection input. A configurable gathering circle and optional map-selected locations control where it operates.

Supported flight handling includes Odyle approach, low-FP landing and recovery. Resource visibility, live presence, collection filters and temporary deferral determine which nodes can be selected; a static map marker does not establish that a resource is currently available.

Optional counterattack during gathering depends on confirmed live threat data.

## MOBFARM and hybrid FP recovery

**MOBFARM** automatically selects and attacks eligible live monsters inside a configured farming area. It includes target confirmation, approach control and material-based selection where supported by the catalog.

The optional **zonal F9/MOBFARM hybrid** switches from gathering to monster farming during FP recovery:

1. Finish the gathering attempt and land at low FP.
2. Start MOBFARM inside the shared farming circle.
3. Wait for the configured **Resume FP** threshold.
4. Finish the current fight, release combat input and return to gathering.

Minimum takeoff FP does not end the recovery-farming phase early. Skill use can interrupt FP regeneration, so recovery time is based on observed FP rather than an assumed rate.

The hybrid coordinates input ownership; gathering and MOBFARM do not send competing controls simultaneously.

## Route recording, playback and gathering

Create routes on the map or record movement through the world. Review points and supported travel events, organize routes in a library, and import/export paths for reuse.

**Gather Along Route** supports selected ground resources and Odyle within a forward route corridor. The controller preserves recorded order and action boundaries when returning from a gathering detour.

Route gathering has its own low-FP landing and recovery handling. It waits for recovery without switching route playback into MOBFARM.

Recorded paths retain measured coordinates. Unknown map-waypoint height is not replaced with invented terrain information. Bounded obstacle recovery can try local detours, but it is not a complete terrain pathfinder or a guarantee of safe passage.

## Character information and pet tracking

Review available character identity, equipment, attributes, skills, titles, wings and progression readings.

Pet views combine collection progress with known spawn locations. Activity views bring available entry counts, limits, energy and progress into one place.

BA2 distinguishes current readings from saved information. Unknown or unavailable data is not silently presented as a verified zero.

## Live DPS, damage and healing

Follow solo or party damage, DPS and healing during supported encounters.

Saved combat history provides additional detail where the required data was observed:

- Boss encounter segments.
- Death markers and performance graphs.
- Player and skill breakdowns.
- Saved training-dummy sessions.

These views help explain how an encounter unfolded rather than reducing it to one final damage total.

## Interactive world maps

Supported maps include:

- Verteron.
- Altgard.
- Chaotic Lower Reshanta.
- Chaotic Upper / Outer Reshanta.

Maps combine known resource and monster locations, pet layers, material filters, player position and route/farming-area controls.

Static catalogs are planning data. Live entities are read separately, and automation still requires an eligible current target. Known locations do not guarantee current presence or successful collection.

## Loot and session records

Track observed item gains by source and session, with counts and rates. Review available activity counters and saved combat encounters after the session ends.

Records reflect what BA2 actually captured. Transfers, events outside capture and unavailable packet data are not treated as a complete inventory or account audit.

## Built-in offset maintenance

Client updates can invalidate memory addresses. BA2 provides:

- Checking the five current core globals.
- Searching for updated candidates.
- Importing complete compatible BA2 parameter profiles.
- Explicit application with a `.bak` backup and atomic replacement.
- A separate warning and fresh recheck for candidates found during incomplete discovery.
- Diagnostic report export.

Native/input and telemetry readers are stopped before maintenance. After a successful update, readers reconnect without automatically resuming automation.

Checks retain process identity, executable fingerprint, supported-layout, World continuity and active-profile consistency requirements. Incomplete discovery remains labeled incomplete; undiscovered alternatives cannot be excluded.

Five valid core globals do not establish compatibility of every internal field. Some client patches require a new executable. Standalone BE parameter profiles are not interchangeable with BA2 profiles.

## Desktop settings and diagnostics

The System and Diagnostics views expose connection state, component health, capture status, reader diagnostics and input-backend information.

Settings, histories and route collections are stored locally. The portable distribution keeps the main launcher and separate updater in the root folder, with supporting files organized beneath them.

Software and parameter updates are checked separately. Stable and Beta release channels are available.

## Installation and requirements

- **Windows x64.**
- **AION 2 Global Steam.**
- **Npcap** for packet-derived information.
- A compatible client parameter profile.
- A working input backend for automation.
- Game focus while input automation is active.

Extract the complete release archive into a writable folder and retain its directory structure. Install the required capture/input components, launch the game and start BA2 with the necessary privileges.

Some packet-derived character information may require entering the world while capture is already active. Availability depends on the client version, current readings and packets observed during the session.

Back up settings, histories, routes and offsets before updating. Begin automation with a short supervised test.

## Limits and reporting

- Local obstacle recovery is bounded; no universal terrain pathfinding is promised.
- Underwater gathering is not implemented.
- Route-local FP recovery and the zonal F9/MOBFARM hybrid are different operating modes.
- Build Advisor has been removed; ordinary character equipment and progression readings remain.
- Offline checks and package verification do not certify every live gameplay scenario.

When reporting a problem, include the exact version, world, operating mode, status/error and relevant settings. Attach the appropriate diagnostic report, log or route, removing private information before posting publicly.

BA2 uses external game-data readers and packet capture, with input automation handled separately. There is no guarantee of being undetected or account-safe.
