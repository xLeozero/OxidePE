# Changelog

Temporary Android preview builds for OxidePE. Versions continue from the
upstream `v1.1.1_PE0.2.0` base; previews start at `0.2.1`, followed by the
final R11 revision as `1.0.0`, R12 as `1.1.0`, R13 as `1.2.0` and R14 as
`1.3.0`. Detailed notes are in `docs/releases/`.

## 1.3.0

R14 revision:

- Optional Bedrock-style touch circle overlay (off by default): ring at the
  world-touch finger, fades 180 ms after release, fills with block-breaking
  progress, and scales with GUI size.
- Touch Circle settings row in the Touch tab with a checkbox toggle and wrench
  for a live preview; Circle Size (50-200%), Circle Opacity (25-100%) and
  Default button, persisted and clamped on load.
- First-run multiplayer username prompt fixes: dismissal marker stored in
  app-private Android storage; username editor opens empty and rejects the
  default `Player` name.
- Improved input-queue teardown crash fix for relaunch (`android-activity`).
- Host tests: 752 passed, 0 failed, 109 ignored.

## 1.2.0

R13 revision:

- Texture-pack UI atlas layers capped at 512 px on Android (1024 desktop)
  while loading and normalizing; large packs no longer exhaust memory.
- Inventory drag splitting, armor shift-click equip/unequip, and a Single
  touch button (movable; acts as right-click while held).
- Title screen: Singleplayer label and Revision 13 indicator.
- Activity teardown crash fix: stale InputQueue cleared when the native thread
  is not running.
- Host tests: 743 passed, 0 failed, 109 ignored.

## 1.1.0

R12 revision:

- User data now lives under `Android/data/com.oxide.client/files/` (no storage
  permission); missing R11 data is migrated automatically on first start.
- Single-player **Import World...** and **Export World...** ZIP backups using
  the system file picker; accepts R12 exports, R11 layouts and Beta 1.7.3 Java
  world ZIPs.
- Android skins and capes load over system HTTPS for singleplayer and
  multiplayer; compass and clock animate in inventory and held views.
- Texture pack import fixed: all `OxideActivity` inner classes are included in
  `classes.dex`; packs live under the accessible app folder.
- First-run multiplayer username welcome for the default `Player` name.
- Host tests: 738 passed, 0 failed, 109 ignored.

## 1.0.0

Final R11 revision:

- Custom texture pack **Import Pack...** via Android's system picker and
  **Manage...** with Delete; no new storage permission.
- Minimap renders independently of F3, samples the full texture correctly,
  defaults off, and can be dragged from Change Layout > Minimap.
- F3 modes: Off, FPS only, Coordinates only, FPS + Coordinates, Full; FPS and
  coordinates share one line with a fixed coordinate column.
- Tap to Interact is the default Touch Mode; held mining/attacks follow the
  finger; panning during a hold has no dead zone.
- Camera Drag Sensitivity 0.00–2.00 (default 1.00); options reorganized;
  Auto Jump diagonal wall-angle fix.
- Android server list uses system HTTPS; no bundled TLS.
- Credits: OxidePE Android Port by Karmatical & Leozero (approved by
  Karmatical).
- Title screen buttons renamed to Multiplayer, Single-player and Options.
- Background exit now finishes and removes the task after the 15-second
  grace period, so reopening from the launcher cold-starts cleanly.
- `classes.dex` includes all `OxideActivity` inner classes (picker, copy and
  quit runnables).

## 0.2.10

- Fixed Tap to Interact mob attacks (target set before the attack press).
- Fixed mining stopping when the finger moved; hold-drag pans while mining
  stays active; sticky target changes after a break.
- Added configurable bottom-left Walk Zone (default 40% x 50%) with Touch
  sliders and a Change Layout > Walk Zone editor.
- Completed right-click entity/air interactions and documented the full
  interaction manifest in `docs/TOUCH_INTERACTIONS.md`.
- Host tests: 733 passed, 0 failed, 109 ignored.

## 0.2.9

- Added opt-in Touch Mode: Tap to Interact (crosshair remains default).
- Camera ray through the finger; tap uses/places, hold mines/attacks; Mine/Use
  buttons hidden in Tap mode.
- Vanilla Beta 1.7.3 Use/Dig/UseEntity packets; multiplayer compatible.

## 0.2.8

- Fixed spider-eye glow rendering at night (shared shader mode 48).
- Added Hotbar Lift (Off/24/48/72) and Hotbar Touch Size (75-150%) settings.

## 0.2.7

- Wider draggable hotbar touch strip for switching slots while moving.
- Added Auto Jump (touch only, default on).

## 0.2.6

- Split Close into its own editable control; added Gameplay/Inventory layout
  editor views.
- Inventory player model faces the camera on touch when idle.
- Added compact Username button to the Multiplayer menu.

## 0.2.5

- Fixed the dark seam in wide Options buttons and sliders.

## 0.2.4

- Fixed missing chunks after resume, night mob lighting and background
  save/exit.
- Layout editor: Drop/Shift editable, Chat crash fixed, multi-select, snap grid.

## 0.2.3

- Save Password works on Android (app-private file storage).
- Fixed background-to-foreground black screen and screenshot pause.
- Added Touch Shift, diamond layout, default username `Player` and FPS audit.

## 0.2.2

- Added Android audio (OpenSL ES + HTTP sound resource downloader).
- Fixed Options ANR; added Username editor, F3 overlay setting, touch
  inventory fixes.
- Restored shader modes for signs, paintings, particles, cactus, items and
  portals; added Drop button; stripped release libraries and dropped TLS from
  the Android downloader.

## 0.2.1

- First Android preview build: arm64-v8a + armeabi-v7a, INTERNET permission,
  GLES 3.0 manifest entry, 16 KiB arm64 alignment and API 19 build fixes.
