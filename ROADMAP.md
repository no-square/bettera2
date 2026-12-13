# Better A2 Roadmap

Updated: 2026-12-14

Current beta: **Better A2 0.1-beta.1**, published under the technical tag [v0.1.0-beta.1](https://github.com/no-square/bettera2/releases/tag/v0.1.0-beta.1). The three-component tag keeps older updater clients compatible; the displayed version remains 0.1-beta.1.

## Status guide

- **Implemented / packaged:** present in the current beta, not a guarantee of every gameplay scenario.
- **Published:** the release is present on GitHub.
- **Pending live acceptance:** requires controlled in-game verification or tuning.
- **Later evaluation:** not a committed feature or delivery date.
- **Removed / out of scope:** not included in the current plan.

## Implemented and packaged — 0.1-beta.1 offset maintenance

- [x] Check the five current core globals, discover updates and import compatible full BA2 profiles without silently replacing the active file.
- [x] Offer explicit Apply & reconnect for verified changed values; executable-size metadata alone is not an update.
- [x] Retain validated core candidates after an incomplete instruction-reference scan and report discovery completeness separately.
- [x] Use a distinct incomplete-candidate state and warning/consent dialog. Normal Apply cannot bypass that review.
- [x] Revalidate the candidate against the stored-profile path before application; reject failed or incomplete confirmation.
- [x] Check PID creation identity, executable fingerprint, supported layouts, World continuity and unchanged active profile.
- [x] Preserve cancellation, exclusive update locking, .bak backup and atomic replacement.
- [x] Stop native/input and telemetry readers before maintenance; reconnect without automatically resuming F9, routes or MOBFARM.
- [x] Preserve same-session packet-decoder information during reader reconnection.
- [x] Prefer the unique readable game-window owner among multiple readable processes; retain explicit PID preference and ambiguity refusal.
- [x] Provide responsive controls, expandable evidence and report export.
- [x] Include the complete 204-entry BA2 profile; do not substitute the incompatible standalone BE profile.
- [x] Support version comparison for both the display alias and canonical three-component tags.

**Scope:** five core globals and supported layouts are checked, not every client field. Incomplete discovery cannot exclude undiscovered alternatives. No target function calls or game-memory writes are added by offset maintenance.

### Pending offset acceptance

- [ ] Complete live check/find/import/application and reader reconnection tests.
- [ ] Exercise incomplete-scan consent, cancellation, failed confirmation and stale process/world/profile refusal.
- [ ] Confirm preservation of decoded character data and inactive automation after reconnect.
- [ ] Check the confirmation dialog at narrow widths and during background refresh.

## Implemented and inherited — route gathering

- [x] Gather selected ground resources and Odyle along map-created or recorded ground/air corridors.
- [x] Preserve unknown map-waypoint height on forward rejoin; retain recorded altitude/XYZ checks and action boundaries.
- [x] Use minimum takeoff FP, low-FP landing and Resume FP with route-local recovery; do not hand route playback to MOBFARM.
- [x] Preserve route progress and exclude recovery time from gathering deadlines.
- [x] Use close Odyle approach and confirmed ground-node landing within 4 m total XYZ distance.
- [x] Restore settled optional remount after vanished/partial Odyle or FP recovery, with recorded-C suppression and flight-continuation exclusions.
- [x] Keep dedicated airborne Gem handling and zonal F9/MOBFARM hybrid ownership separate.
- [ ] Complete live mixed-route, low/unknown FP, repeated recovery, disappearance, partial gathering, mounting and stop acceptance.

The FP-percentage lap-restart option in standalone BE 3.3 has not been ported to BA2 by this offset-maintenance release.

## Implemented and inherited — ground obstacle recovery

- [x] Track progress toward the commanded waypoint; wall jitter does not reset the stall timer.
- [x] Remember failed local directions for a bounded interval and try successive detour legs.
- [x] Preserve selected targets during bounded recovery, then use the existing defer/pause behavior.
- [x] Rotate collision surveys across actor pages/streaming levels and retain recent observations.
- [x] Use supported transformed box footprints with capsule clearance and height filtering.
- [x] Retain approximate fallback for unsupported geometry and shallow-water handling.

This is bounded local recovery, not a complete navigation mesh or a guarantee that every obstacle is passable.

### Pending navigation acceptance

- [ ] Reproduce walls, corners, narrow passages, steps and height changes with F9/MOBFARM.
- [ ] Verify forward progress, target retention, bounded detours and eventual deferral/pause.
- [ ] Check shallow water, doorways, overhead objects and unsupported meshes.
- [ ] Measure survey latency/rebuild cost in populated and streaming areas; tune from recorded failures.

## Implemented and inherited — zonal F9 / MOBFARM hybrid

- [x] Keep one logical F9 session through gathering and FP-recovery farming.
- [x] At low FP, finish the attempt, land and confirm Ground before starting MOBFARM in the shared circle.
- [x] Farm until observed Resume FP, not minimum takeoff FP; preserve the recovery latch across repeated cycles.
- [x] Finish current combat at the handoff threshold; avoid starting new ordinary targets while handing back to gathering.
- [x] Continue farming if FP drops below Resume while combat completes.
- [x] Release combat input before gathering resumes; preserve exclusive input ownership.
- [x] Retain shared-circle/material filters, explicit stop and unsafe-context cancellation.
- [x] Preserve the farming owner during a bounded, input-released Unknown ground gap after automatic vaults/short falls; prolonged gaps or confirmed flight still stop.

**Observed constraint:** skill use pauses FP regeneration. Recovery may be slow/uneven; the controller waits for observed FP rather than assuming the idle recovery rate.

### Pending hybrid acceptance

- [ ] Repeat F9 -> landing -> MOBFARM -> Resume FP -> finish combat -> F9 over several live cycles.
- [ ] Verify skill-interrupted recovery, no-mob recovery, new attackers and FP drops during handoff.
- [ ] Check batch pauses, material filters and shared-circle boundaries.
- [ ] Exercise manual stop/input, focus/menu loss, death, unknown data and world/character changes.
- [ ] Confirm exclusive input ownership and automatic-vault/short-fall recovery in game.

## Build Advisor — removed

- [x] Remove its workspace, recommendations/comparisons, dedicated reference catalogs/importers and optional Dwell lookup.
- [x] Preserve ordinary Character equipment, skills and progression readings.

Available references did not establish sufficiently reliable Global-specific recommendations; Korean item/card/Arcana differences and conflicting databases remain a data-quality problem. No automatic return is planned. A future proposal needs verified references, suitable tools and a separate scope review.

## Distribution and validation

- [x] Build and publish 0.1-beta.1 under v0.1.0-beta.1.
- [x] Keep only the launcher and separate updater as files in the portable root; supporting files remain in subfolders.
- [x] Verify the frozen application version, candidate workflow, all 581 runtime component hashes, ZIP CRC and manifest SHA256.
- [x] Pass 71 focused Python tests, 11 JavaScript tests and the native read-gap fixture.
- [x] Exclude local captures, logs, personal settings and saved runtime records from release assets.
- [ ] Validate real update installation, rollback/preservation behavior and controlled gameplay acceptance.
- [ ] Refresh illustrated guidance after the current interface has been tested.

These focused checks are not a claim that the entire historical test suite or every live scenario passes.

## Planned functional additions - approved 2026-12-14

These items are approved roadmap work, not implemented features or a release-date commitment.

### Route queue

- [ ] Create and edit an ordered queue of saved routes, with per-entry repetition and an explicit end-of-queue action.
- [ ] Finish the current entry before starting the next; preserve each route's gathering mode, FP rules and required recorded actions.
- [ ] Validate world, route availability and a usable connection between entries. Do not invent a safe passage or silently change worlds.
- [ ] Provide queue start/pause/resume/stop controls and stop or hold on an invalid entry instead of skipping required actions blindly.

### Automatic recovery after a manual pause

- [ ] Add a configurable inactivity timeout after manual interruption; resume automatically when it expires, without asking the user to confirm each continuation.
- [ ] Restart the timeout when further manual input occurs. Resume only with game focus, released controls, valid input and the same confirmed character/world context.
- [ ] Continue the previously paused activity only when its ownership and prerequisites are still valid. For routes, rejoin the nearest admissible segment without skipping required gathering/travel events.
- [ ] An explicit Stop cancels pending automatic recovery. Death, changed context, failed input, another active controller or bag protection must not be bypassed by the timer.

### Inventory-full protection

- [ ] Read trustworthy current bag capacity/free slots and expose an enable switch with a configurable minimum-free-slot threshold.
- [ ] When the threshold is reached, finish or safely interrupt the current action, release owned input and pause gathering/farming/route work before further collection requests.
- [ ] Show the inventory-related pause reason; unknown or stale capacity must not be treated as available space.
- [ ] Keep inventory protection latched until capacity and the selected recovery policy allow continuation; a manual-pause timeout must not override it.
- [ ] Do not add automatic sale, discard or decomposition as part of this protection.

## Later evaluation — no committed delivery

- Verified passage networks combined with local final-approach recovery.
- Additional collision primitive/component coverage and measured terrain/step constraints.
- Usable navigation-mesh data, if availability and correctness can be established.

## Outside the current plan

- Route-to-MOBFARM handoff: route-local FP recovery remains separate from the zonal hybrid.
- A complete new terrain pathfinder or guaranteed safe terrain clearance.
- Underwater gathering.
- Automatic resumption after unresolved context changes.

BE has its own roadmap. A feature, fix or acceptance result in one product is not automatically present in the other.
