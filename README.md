# Dimmer

A small Android app that makes your phone dimmer than its own brightness slider allows, for use in
bed at night. It draws a dark, optionally warm-tinted layer over your whole screen (status bar,
notification shade and lock screen included) and, if you leave the default on, lowers the real
screen backlight first. It is a native Kotlin/Compose app.

**Version 3** (this version) adds: hybrid backlight dimming, presets and four tints (Neutral, Amber,
Candle, Red), a sunset/clock schedule with fade-in, timed pause, shake to turn off, a richer
notification, a home-screen widget, two Quick Settings tiles, app shortcuts, optional room-light
adjustment, opt-in Tasker intents, a plain-language disclosure screen and a diagnostics card.
No account, no ads, no analytics, no internet permission.

`docs/SPEC.md` holds the requirements.

## Features

- **Hybrid dimming.** One darkness slider, 0-100. The first 20 % lowers the real backlight to its
  minimum (through Dimmer's own overlay window: no extra permission, and it reverts by itself when the
  overlay goes away); the rest adds the dark overlay up to fully black. Optional "System brightness"
  method (needs "Modify system settings") with a crash journal that restores your brightness.
- **Presets and tints.** Evening, Reading, Candlelight, Deep red, Ultra dim (editable, up to 8),
  four tints with a strength slider, "Save as preset", rename, delete, "Include in tile cycle".
- **Schedule.** One daily schedule: clock time or sunset to clock time or sunrise, fade-in (0-180 min),
  target preset. Sunset/sunrise come from your time zone (no location permission) with an offset.
  "Off" during the schedule means off until the next start. Optional resume after restart.
- **Pause and safety exits.** Pause 15/30/60 min. Shake twice to turn off. Dimming is always off after
  a reboot or force-stop (unless the opt-in schedule resume is on).
- **Notification.** Silent, one line: "Dimmer - Candlelight - 60 %" with Lighter / Darker / Pause 15 min,
  or Resume / Off while paused.
- **Widget, tiles, shortcuts.** 2x1 / 4x1 widget; "Dimmer" on/off tile and "Dim presets" tile;
  long-press shortcuts (Turn off, Candlelight, Deep red) and pinned preset shortcuts.
- **Extras, all off by default.** Keep screen awake while dimming, adjust to room light (dark-room
  preset, suspend in a bright room), "Allow other apps to control Dimmer" (Tasker broadcasts).
- **Setup and diagnostics.** A full-screen disclosure before the Accessibility settings, a "Dimmer
  stopped" notice if Android switches the service off, and a Status card in Settings.

## How to build and install

```bash
export ANDROID_HOME=$HOME/Library/Android/sdk
export JAVA_HOME=/opt/homebrew/opt/openjdk@17/libexec/openjdk.jdk/Contents/Home
export PATH="$JAVA_HOME/bin:$ANDROID_HOME/platform-tools:$ANDROID_HOME/emulator:$PATH"

cd ~/Developer/dimmer
./gradlew assembleDebug
adb install -r app/build/outputs/apk/debug/app-debug.apk
```

The debug APK is `app/build/outputs/apk/debug/app-debug.apk`. 

After installing, the app shows a card with a "Set up access" button. It shows the disclosure and then
opens Android's Accessibility list, where you tap Dimmer and turn on "Use Dimmer". Android shows its
generic "full control of your device" warning for every accessibility service; Dimmer only uses the
access to draw its overlay and never reads screen content (`canRetrieveWindowContent="false"`).
**On sideloaded builds (Android 13+)** the toggle may be greyed out with "Restricted setting": open
Settings > Apps > Dimmer > three dots > "Allow restricted settings", then try again.

On Android 13+ Dimmer asks for notification permission the first time you turn it on, so the
notification buttons can work. If you refuse, dimming still works; use the tile, widget or app.

## Architecture (short)

- `DimmerRepository` (one per process) is the single source of truth: settings persist in DataStore,
  runtime state (`enabled`, pause, schedule source) is memory-only on purpose.
- `DimmerCommands` is the only way state changes (app, tiles, widget, notification, shortcuts, shake,
  automation all call it).
- `OverlayController` + `DimmerAccessibilityService` draw a `TYPE_ACCESSIBILITY_OVERLAY` window (a
  trusted overlay: no touch-blocking ceiling, above the status bar and shade) and render the state.
  The service also runs the schedule clock, the shake and light sensors, and the notification.
- `backlight/` is a self-contained hybrid engine, `engine/` is pure
  Kotlin logic (tints, presets, sun times, schedule state machine, shake detector, notification and
  widget plans, ambient hysteresis) covered by JVM tests.

## Tested on

- **Emulator:** Pixel 9 profile, API 36 (Android 16), arm64, AVD `Dimmer_API_36`. The final regression
  ran on a fresh install: the real Settings > Accessibility grant flow, the overlay above the status
  bar and shade, taps passing through at 100 %, a real reboot, force-stop recovery, the schedule with
  a moved clock, shake and light sensor via console values, widget, tiles and shortcuts. 231 JVM unit
  tests, 0 lint errors.
- **Not tested on a real phone.** An emulator cannot prove that the real backlight visibly drops,
  how the tints look on a real panel, shake strength, light-sensor behaviour, battery use, OEM
  battery managers or a PIN lock screen. See "Known limitations".

## Known limitations

- **Force-stopping the app also switches Accessibility access off** (Android behaviour). Re-enable it in
  Settings > Accessibility > Dimmer. If the System-brightness method was active, your brightness and
  auto-brightness are restored at the next launch.
- **No direct link to Dimmer's own Accessibility page** (Android only allows it for system apps). The
  app opens the general list and the disclosure says to tap "Dimmer".
- **Lock screen.** The overlay dims the lock screen (verified on the API 36 emulator with a swipe
  lock). Not checked with a PIN on a real phone.
- **Dimming is off after a reboot or force-stop** on purpose. Only an opted-in schedule ("Resume after
  restart") brings it back during scheduled hours.
- **Sunset/sunrise are estimates** for your time zone's main city (about +/- 30 min elsewhere in the
  zone); use the offset setting.
- **Sideloaded builds on Android 13+** may need "Allow restricted settings" before Accessibility can be
  switched on (see above).
- **Android 17 Advanced Protection** (opt-in) blocks accessibility access for apps that are not
  accessibility tools; Dimmer cannot draw its overlay then.
- Cosmetic: on the Settings screen the list scrolls under the status bar, so the clock can overlap a
  line of text while scrolled.

## Development

```bash
./gradlew testDebugUnitTest   # 231 pure-JVM tests
./gradlew lint                # 0 errors; 9 known toolchain warnings
./gradlew assembleDebug
```

## Licence

Dimmer is free software under the GNU General Public License v3.0 only (GPL-3.0-only). See `LICENSE`.
