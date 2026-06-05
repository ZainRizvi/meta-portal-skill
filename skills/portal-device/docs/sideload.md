# Sideloading APKs to a Portal

## Device-side prep (one time)

1. **Enable Developer options**: Settings → About → tap the build number ~7 times until "You're now a developer" appears.
2. **Enable USB debugging**: Settings → Developer options → USB debugging.
3. Connect via USB-C.
4. On the device, accept the **"Allow USB debugging?"** prompt.

## Host-side prep (one time)

Make sure `adb` is on PATH. Homebrew installs it at `/opt/homebrew/bin/adb`.

```bash
brew install --cask android-platform-tools  # or get adb via android-commandlinetools
```

## The loop

```bash
# 1. Verify the device is visible. Expect a single line with model "Portal_" or similar.
adb devices -l

# 2. Build
./gradlew assembleDebug

# 3. Install (or reinstall if already present)
adb install -r app/build/outputs/apk/debug/app-debug.apk

# 4. Launch (replace with your package name)
adb shell monkey -p com.example.app -c android.intent.category.LAUNCHER 1
```

## Common failures

### `INSTALL_FAILED_UPDATE_INCOMPATIBLE`

The app is already installed and signed with a different key. Uninstall first:

```bash
adb uninstall com.example.app
```

### Device shows up as `unauthorized`

You haven't accepted the USB debugging prompt on the device, or the host's RSA key changed. Revoke USB debugging authorizations on the device (Developer options → "Revoke USB debugging authorizations") and re-plug.

### Device shows up as `offline`

Try `adb kill-server && adb start-server`. If still offline, replug the USB-C cable — Portal is picky about cables; not every charge-only cable carries data.

### `adb devices` shows nothing at all

Check the cable (data-capable, not charge-only). Some Portal models are slow to enumerate after first plug — wait 30s, then re-run.

## Launching without monkey

`monkey` works but it's a blunt instrument. For activity-specific launches:

```bash
adb shell am start -n com.example.app/.MainActivity
```

## Waking a sleeping Portal from CLI

```bash
adb shell input keyevent KEYCODE_WAKEUP
adb shell input keyevent KEYCODE_MENU   # dismisses any system overlay
```
