# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
npm install          # install dependencies
npm run dev          # start dev server at http://localhost:5173
npm run build        # type-check (tsc --noEmit) then bundle with Vite
npm run preview      # serve the dist/ build locally
```

There is no test suite. Verification is done visually in the browser. The app is deployed under the `/race/` base path (see `vite.config.ts`).

## Architecture

**Entry point:** `src/main.ts` awaits `showMainMenu()` (`src/ui/mainMenu.ts`) to get `GameOptions` (mode, sound, track), then instantiates `Game` and calls `game.start(options)`.

**Game loop (`src/game.ts`):** The `Game` class is the composition root. `start()` constructs all subsystems (renderer → camera rig → input → physics world → track → cars → HUD → lap tracker → audio → ghost car → jump pads), wires them together, then runs a `requestAnimationFrame` loop. Each frame: advance the pre-race countdown → consume input → step car/AI physics → step Rapier world → run jump-pad/landing/impact detection → update lap tracker and HUD → render. Most of `game.ts` is event-driven effects (camera shake, bloom spikes, particle bursts, HUD flashes) layered on top of the simulation step.

**Car physics is Rapier-driven.** `RapierCar` (`src/entities/car.ts`) wraps a Rapier `DynamicRayCastVehicleController` with four raycast wheels on a dynamic rigid body. `update()` sets per-wheel steering, engine force, brake force, and side-friction stiffness from `InputState` each frame, then calls `vehicle.updateVehicle(dt)`. Drifting is implemented by dropping rear wheel side-friction stiffness (`rearSideFriction`) and an angular-damping change, plus a rear-axle lateral impulse on drift entry. The class also owns all car-local visual effects: wheel spin/steer, body roll/pitch from suspension compression, smoke, brake dust, nitro trail particles, skid marks, and point lights (headlight, brake, underglow, nitro).

**Track boundaries are physical, not geometric.** `createTrackBoundaryColliders()` (`src/physics/world.ts`) builds static Rapier wall colliders along both sides of the track from `TrackSegment[]`. `resolveTrackBoundary()` in `src/entities/track.ts` still exists but is effectively dead code from an earlier non-Rapier prototype — `CarEntity.constrainToTrack()` is a no-op now that walls are real colliders.

**Two track representations run in parallel, built from one config:**
- `buildTrackSamples()` — 256-point Catmull-Rom spline used for all visual ribbon geometry (road surface, curbs, barriers, markings, gates) and for the minimap polyline.
- `buildSegments()` — straight-segment polygon from the raw centerline points, used to place wall colliders and (historically) for `resolveTrackBoundary()`.

Both are derived from a `TrackConfig.centerLine: TrackPoint[]` (`src/types.ts`), which supports elevation via `y`. `createTrack()` returns a `TrackEntity` whose `hasElevation` flag (true if any centerline point has `|y| > 0.1`) decides which ground collider `game.ts` builds: a flat cuboid (`createGroundCollider`) for flat tracks, or a trimesh derived from the road ribbon mesh (`createRoadSurfaceCollider`) for tracks with elevation.

**Multiple tracks (`src/entities/tracks/`):** `neonRidge.ts` (flat, always unlocked) and `canyonRun.ts` (elevation changes, always unlocked) each export a `TrackConfig`. `registry.ts` holds `TRACK_CONFIGS`, resolves the active config from `localStorage`, and exposes `isTrackUnlocked()`. Players cycle tracks in-race with `T` (`game.ts`'s `handleTrackCycle`), which reloads the page after writing the new selection.

**AI opponents (`src/ai/aiDriver.ts`):** `AIDriver` wraps a `CarEntity` and drives it via pure-pursuit steering against a 512-point spline of the track centerline, plus a rubber-band engine-force multiplier based on gap-to-player and a stuck/recovery timer (reverses with opposite steer if speed stays near zero). `game.ts` spawns two AI cars (`gold`/`blue` tints) in `ai-battle` mode and skips them entirely in `solo` mode. AI cars are also kept apart with a manual lateral separation impulse to avoid jamming.

**Lap tracking (`src/race/lapTracker.ts`):** Checkpoints are the raw centerline points. Index 0 is start/finish; the rest are gates. `nextCheckpointIndex` advances sequentially; crossing index 0 only counts after all gates are cleared, which finishes a lap and returns lap time / best-lap info.

**Ghost replay (`src/race/ghostRecorder.ts`, `src/race/ghostCar.ts`):** While the player is racing, `GhostRecorder` samples position/heading/time every frame (compressed to every 3rd frame on `finish()`). On a new best lap, the frames are saved via `leaderboard.ts` and a `GhostCar` is rebuilt from them to play back (interpolated, fading in) alongside the player on the next attempt.

**Persistence (`src/race/leaderboard.ts`):** Per-track leaderboard entries (top 10, sorted) and ghost frames are stored in `localStorage` under `neon-ridge.leaderboard.<trackId>` / `neon-ridge.ghost.<trackId>`, with legacy unprefixed keys read as a fallback for the original `neon-ridge` track. `registry.ts` uses `loadLeaderboard(neonRidgeConfig.id).length > 0` to decide whether `unlockCondition: "complete-track-1"` tracks are unlocked (currently unused — both shipped tracks are `"always"`).

**Jump pads (`src/entities/jumpPads.ts`):** `JumpPadSystem` places fixed ramp meshes with proximity-reactive lights, applies a Y-impulse when a car's XZ position enters a trigger radius (scaled by car speed), and reports jump/approach events back to `game.ts` for camera shake, audio, HUD warnings, and landing-impact effects (tracked via peak airborne height in `game.ts`).

**Input (`src/input/`):** `keyboard.ts`'s `KeyboardInput` maps `KeyboardEvent.code` to an `InputState` via a remappable `Keymap` (`keymap.ts`, persisted to `localStorage`, edited live through `KeymapPanel` opened with `K`). `touch.ts`'s `TouchControls` renders on-screen pads (visible only when `pointer: coarse`) that write into the same shared `InputState` object as keyboard input.

**Audio (`src/audio/audioEngine.ts`):** Fully procedural Web Audio engine — no audio assets. Synthesizes engine tone (sub-bass sine + sawtooth fundamental + square harmonic through a distortion shaper), tire screech and wind/road rumble (filtered noise buffers), and a turbo whistle, all driven continuously from speed/drift/throttle state in `update()`. One-shot SFX (impact, jump, landing, checkpoint, lap, nitro, countdown beeps) are separate methods called from `game.ts` at the relevant events.

**Rendering (`src/scene/renderer.ts`):** Three.js `EffectComposer` pipeline: `RenderPass → UnrealBloomPass → OutputPass`, plus a PMREM-generated `RoomEnvironment` for subtle IBL specular on metal/glass. Bloom strength and a CSS `saturate/contrast` filter on the canvas both scale with speed/drift, set every frame from `game.ts`. The render camera is swapped in each frame via `renderPass.camera = camera`.

**Camera (`src/scene/camera.ts`):** Speed-reactive chase cam — follow distance/height, FOV, and look-ahead distance all lerp with speed; adds lateral offset and roll during drifts (driven by angular velocity), extra FOV/height while airborne, and a decaying shake impulse (`addShake()`) used by `game.ts` for impacts, landings, and gear shifts.

**HUD (`src/hud/overlay.ts`):** Pure DOM, appended as children of the root element alongside the canvas (kept out of WebGL so text stays crisp). Owns the speedometer/gear/position/lap readout, flash messages, impact vignette, minimap (drawn on a `<canvas>` from the spline centerline plus car/AI/jump-pad markers), and a `Tab`-toggled leaderboard panel. `keymapPanel.ts` is a separate DOM overlay for rebinding controls.

**Coordinate system:** Y-up. The track lies primarily in the XZ plane, with `y` available for elevation on tracks like Canyon Run. `Vector2` throughout the codebase means `{x, z}` — no Y component; full 3D points use `TrackPoint {x, y, z}`.

## Game flow conventions worth knowing before editing `game.ts`

- **Countdown:** `preRaceTimer` counts down from 3.4s; HUD/audio fire on each integer phase change. At `phase <= 0` the race is marked `raceStarted` and all cars are reset/woken.
- **Player launch gate:** even after `raceStarted`, cars stay pinned at the spawn point (`car.reset()` every frame) until the player presses any control (`playerWantsControl`). Only then does `playerLaunched` flip true, the ghost car starts, and AI cars stop being frozen too. This prevents creeping forward during/just after the countdown.
- **Solo vs. ai-battle:** `options.mode === "solo"` skips creating/updating/rendering the two AI cars and their lap trackers entirely; race position is hardcoded to 1.
- Resetting (`R` / keymap `reset`) re-arms the full countdown sequence, not just car position.
