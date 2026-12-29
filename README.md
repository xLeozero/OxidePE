<p align="center">
  <img src="assets/oxide-logo.png" alt="Oxide" width="420">
</p>

# OxidePE Android preview

OxidePE is Karmatical's Android port of Oxide Client for Minecraft Beta 1.7.3.
It runs on Android 4.4 through current phones, with 32-bit and 64-bit ARM
libraries in one APK.

This fork is a temporary staging area for Android preview builds by leozero
while changes are merged into Karmatical's upstream project. Official releases
come from [Karmatical/OxidePE](https://github.com/Karmatical/OxidePE).

## Download

Preview APKs are on the
[releases page](https://github.com/xLeozero/OxidePE/releases) and are marked as
pre-releases. They are rebuilt from the tested source snapshots and may be
superseded when the changes are merged upstream.

- Package: `com.oxide.client`
- ABIs: `arm64-v8a` and `armeabi-v7a`; Android 4.4 (API 19) minimum
- Preview APKs are signed with a project release key. If you installed an
  earlier debug test build, uninstall it once before installing a preview.

## What the Android work includes

- OpenSL ES audio, supported down to API 19.
- Touch controls with a layout editor, Gameplay/Inventory views, Shift, Drop,
  draggable hotbar, Hotbar Lift/Size and Auto Jump.
- Opt-in Tap to Interact: tap to use/place, hold to mine, tap/hold to attack,
  configurable walk zone and vanilla-server-compatible packets. See
  `docs/TOUCH_INTERACTIONS.md`.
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
