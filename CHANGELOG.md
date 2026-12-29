# Changelog

Temporary Android preview builds for OxidePE. Versions continue from the
upstream `v1.1.1_PE0.2.0` base; previews start at `0.2.1`. Detailed notes are
in `docs/releases/`.

## 0.2.10

- Fixed Tap to Interact mob attacks (target set before the attack press).
- Fixed mining stopping when the finger moved: hold-drag pans the camera while
  mining stays active; sticky target then centre-aim retarget after a break.
- Added configurable bottom-left Walk Zone (default 40% x 50%) with Touch
  sliders and a Change Layout -> Walk Zone editor.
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
