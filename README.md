<p align="center">
  <img src="assets/oxidepe-logo.png" alt="OxidePE — Oxide Pocket Edition" width="560">
</p>

# OxidePE Android preview

OxidePE is Karmatical's Android port of Oxide Client for Minecraft Beta 1.7.3.
It runs on Android 4.4 through current phones, with 32-bit and 64-bit ARM
libraries in one APK.

This fork is a temporary staging area for Android preview builds by leozero
while changes are merged into Karmatical's upstream project. Official releases
come from [Karmatical/OxidePE](https://github.com/Karmatical/OxidePE).

## Download

**[Download latest preview — OxidePE 1.3.0 for Android (arm64 + armv7)](https://github.com/xLeozero/OxidePE/releases/download/v1.3.0/OxidePE-v1.3.0-android-arm64-armv7.apk)**  
[Release notes](https://github.com/xLeozero/OxidePE/releases/tag/v1.3.0) · [All releases](https://github.com/xLeozero/OxidePE/releases)

Preview APKs are on the [releases page](https://github.com/xLeozero/OxidePE/releases)
and are marked as pre-releases. The latest preview is **1.3.0** (R14 revision);
older previews remain available for history.

- Package: `com.oxide.client`
- ABIs: `arm64-v8a` and `armeabi-v7a`; Android 4.4 (API 19) minimum
- Preview APKs are signed with a project release key. If you installed an
  earlier debug test build, uninstall it once before installing a preview.

## What the Android work includes

- OpenSL ES audio down to API 19.
- Touch Mode: Tap to Interact by default, Crosshair selectable; layout editor
  with Gameplay/Inventory/Walk Zone/Minimap views; Shift, Drop, draggable
  hotbar, Hotbar Lift/Size and Auto Jump. See `docs/TOUCH_INTERACTIONS.md`.
- Custom texture pack **Import Pack...** and **Manage...** using Android's
  system file picker; no new storage permission. User data lives in the
  accessible app folder `Android/data/com.oxide.client/files/`, with automatic
  migration from R11 storage.
- **Import World...** / **Export World...** ZIP backups via the system file
  picker; works with R12 exports, R11 worlds and zipped Beta 1.7.3 Java worlds.
- Android skins and capes through system HTTPS for singleplayer and
  multiplayer; compass and clock animate correctly.
- Texture-pack UI atlas layers capped at 512 px on Android; inventory drag
  splitting, armor shift-click, a Single touch button, and the activity
  teardown crash fix.
- Optional Bedrock-style touch circle overlay (off by default) with Touch
  Circle settings and live preview; first-run username prompt fixes; improved
  input-queue teardown crash fix for relaunch.
- Movable minimap (default off; Change Layout > Minimap) and F3 overlay modes
  (Off, FPS only, Coordinates only, FPS + Coordinates, Full).
- Server list over Android's system HTTPS; multiplayer uses vanilla Beta
  1.7.3 packets.
- Lifecycle and rendering fixes: renderer rebuild on resume, chunk re-upload,
  15-second background save/exit, shader and lighting fixes.

See [CHANGELOG.md](CHANGELOG.md) and `docs/releases/` for the per-version
changes.

## Credits

OxidePE was created and is maintained by Karmatical, with contributions from
the OxidePE community; in-game credits are under **Options > Oxide Settings >
Credits**. leozero contributes touch controls, audio, layout and Android
platform fixes to OxidePE. Oxide Client is not affiliated with Mojang or
Microsoft.

## License

GNU General Public License v3.0 (`LICENSE`). Source for each preview is
available at its tagged commit and in the GitHub release source archives.

> [!NOTE]
> Development is AI-assisted, but behavior and releases are reviewed and tested
> by the maintainer.

## Building

Requirements:

- Rust with the Android targets (`rustup target add aarch64-linux-android armv7-linux-androideabi`)
- A JDK (`javac`) for the small Storage Access Framework activity
- Android NDK r25c for the API 19 `armeabi-v7a` target, and NDK r28c for arm64
- Android SDK build-tools and a platform, via `ANDROID_HOME` or
  `ANDROID_SDK_ROOT`

```bash
./scripts/build-android.sh
```

This builds and signs `target/android/oxide-client-signed.apk` with a debug
keystore. Release signing uses `apksigner` with the project release key; debug
builds should not be published.

### Testing on a device

1. Install Android Debug Bridge (ADB) and enable USB debugging.
2. Connect the phone and check `adb devices`.
3. Run `./scripts/build-android.sh` and `adb install -r target/android/oxide-client-signed.apk`.
