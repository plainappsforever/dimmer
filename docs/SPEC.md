# Dimmer v3 — product spec (2026-09-30)

v2 (shipped): a trusted accessibility overlay that dims the whole display including the status bar
and shade, up to fully opaque, with a warm tint, a Quick Settings on/off tile and a notification
with "Turn off". v3 makes Dimmer competitive with Twilight and Night screen (`docs/RESEARCH.md` §1)
without their ads, paywalls or location permission. Every line of the owner's competitor list has
a verdict in `docs/FEATURE_LEDGER.md`; decisions are D-V3-nn in `docs/DECISIONS.md`; the build plan
is `docs/V3_PLAN.md`.

Product principles (unchanged from v1/v2, plus L10):
- Offline, no account, no ads, no analytics, no INTERNET permission.
- The app asks for nothing extra on first launch. Each additional permission is requested only when
  the user turns on the feature that needs it, with one plain sentence why.
- **An exit is always one action away:** tile, notification, widget, shake, app. Nothing may ever
  cover or delay an exit.
- Fail safe: after any process death the overlay is gone and the backlight is back to the user's
  own value. Only a schedule the user opted in to may bring dimming back by itself.

Terms: **darkness** 0–100 (one scale, see §1), **tint** one of Neutral / Amber / Candle / Red,
**tint strength** 0–100 (v2 "warmth"), **preset** = named {darkness, tint, tint strength}.

---

## 1. Hybrid mode — real backlight + overlay (MUST) · P1

Behaviour
- Setting **"Lower the screen backlight too"**, default ON when a backlight method is available.
- One darkness scale (D-V3-02). With hybrid on, darkness 0→20 lowers the backlight from its current
  value to the system minimum (overlay transparent); darkness 20→100 keeps the backlight at minimum
  and raises the overlay from 0 to fully opaque. With hybrid off or unavailable, darkness maps
  straight to overlay opacity (v2 behaviour). Tint math (v2 `DimmerMath`) applies to the overlay part.
- Method (D-V3-01), chosen automatically, visible and overridable under "Advanced":
  1. **Window override** (default if P1's experiment passes): the overlay window's
     `screenBrightness`. No permission. The user's brightness slider and auto-brightness mode are
     never written; the backlight returns to normal the instant the overlay goes away.
  2. **System setting**: writes `Settings.System` brightness after saving brightness + mode to a
     journal; needs "Modify system settings", requested only when the user picks this method (or
     when method 1 is unavailable and the user turns hybrid on).
  3. **Overlay only** if neither is available (v2 behaviour, with an L11 row).
- The backlight floor is the system minimum, never "off".
- If the user moves the system brightness slider while method 2 is active, Dimmer stops controlling
  the backlight until dimming ends and does not overwrite the user's new value on restore.
- **Keep screen awake while dimming** switch (default off): the overlay window carries
  `FLAG_KEEP_SCREEN_ON`; no wake-lock permission.
- The overlay covers the whole display in every rotation and after fold/unfold.

Acceptance
- Unit: `HybridCurve` (0, 10, 20, 21, 60, 100; hybrid on/off; start backlight 0.0/0.5/1.0) and the
  journal round-trip.
- Emulator: with method 1, `dumpsys power`/`dumpsys display` show an override from our window at
  darkness ≥ 20 and none after "off"; with method 2, `settings get system screen_brightness` goes to
  the floor and back, and `screen_brightness_mode` is restored to 1 if it was 1; after
  `am force-stop` with method 2 active, the next app launch restores both values.
- Emulator: landscape (`user_rotation 1`) overlay frame covers the rotated display.
- Emulator: with keep-awake on and `screen_off_timeout` 15 s, the display is still awake after 30 s;
  with it off, it sleeps.
- Real device (morning): the screen at darkness 100 is darker than v2 at 100 and at least as dark as
  Twilight's darkest.
- The engine lives in its own package with `docs/HYBRID_ENGINE.md` explaining how to reuse it in the
  sleep-timer app.

## 2. Presets and tints · P2

- Four tints (D-V3-12): **Neutral** (black), **Amber**, **Candle** (= v2 warm endpoint, so v2
  warmth maps to Candle strength), **Red**. No free colour picker, no Kelvin.
- Default presets (editable): Evening (darkness 35, Amber 40), Reading (45, Candle 30), Candlelight
  (60, Candle 80), Deep red (70, Red 100), Ultra dim (90, Neutral 0). Max 8 presets.
- Home screen: one row of preset chips; tapping applies instantly (turns dimming on if off). Moving
  a slider after that shows "Custom" and a **Save as preset** action (name it). Long-press a chip:
  Rename · Update to current · Include in tile cycle · Add to home screen (P5) · Delete.
- The last active preset (or the custom values) is remembered across launches; "on/off" is not.
- v2 users keep their level/warmth as the initial custom values.
Acceptance: unit tests for tint colours (residual-light bound < 40/255 like v2, per tint), preset
encode/decode, defaults; emulator: apply/save/rename/delete survive an app restart; the preset chip
row stays usable at font scale 1.3.

## 3. Schedule · P3

- One daily schedule (D-V3-15). Start: a clock time **or** sunset (± offset). End: a clock time
  **or** sunrise (± offset). Mixed is allowed (sunset → 07:00). Windows may cross midnight.
- **Fade-in**: 0 / 15 / 30 / 60 / 120 / 180 min (default 30). During the fade, darkness and tint
  strength rise linearly from 0 to the schedule's **target preset** (default Candlelight); with
  hybrid on, this naturally lowers the backlight first, then adds the overlay.
- At the end time dimming turns off, whoever turned it on.
- **Off during scheduled hours** (from any control) means **"off until the next scheduled start"**
  (= "pause until tomorrow"); the UI and notification say "Schedule resumes at 21:30 tomorrow".
  Turning dimming on again clears that.
- **Sunset/sunrise without location** (D-V3-04): computed from the time zone's principal location;
  the settings show today's computed times, the zone used, and an offset (−60…+60 min). Polar
  day/night → falls back to 21:00–07:00 with a visible note.
- **Resume after restart** (opt-in, default OFF, D-V3-09): after a reboot or process restart during
  scheduled hours, dimming comes back (at the current fade point) only if this is on; otherwise the
  current window counts as "off until the next start". A manual "on" is never restored.
- No alarms, no exact-alarm permission (D-V3-03): the service evaluates the clock on screen-on,
  unlock, every minute, time/zone changes, and every few seconds during a fade.
Acceptance: unit tests for window math (crossing midnight, DST change days in Europe/Berlin and
America/New_York, end before start, fade fractions), sun times within 5 min of NOAA reference values
for five cities at their exact coordinates, and the time-zone estimate for Europe/Berlin within
20 min of Berlin's reference; emulator: set the clock inside a window → dimming turns on within
one minute of screen-on with the right fade fraction; "off" during window stays off after a
minute tick; after `adb reboot` with resume ON → on, with resume OFF → off.

## 4. Pause and safety exits · P4

- **Pause** (overlay gone, backlight restored, dimming state kept): 15 / 30 / 60 min from the app
  and notification; automatic resume at the end. Pause is distinct from Off everywhere (tile
  subtitle, notification text, widget).
- **Shake to turn off** (default ON while dimming and the screen is on, D-V3-08): two strong shakes
  within 1 s turn dimming off (not pause) and restore the backlight. Sensitivity Low/Medium/High.
  The accelerometer is registered only while dimming is visible (battery).
- Secure screens: verified behaviour on the permission dialog, Settings and the lock screen. If a
  test shows blocked taps, auto-pause while a system installer/permission screen is in front and
  resume when it closes (fallback, RESEARCH §2.8).
Acceptance: emulator shake via console sensor commands turns dimming off within 1 s; a single mild
movement does not; timed pause resumes within one minute of the deadline (clock moved); permission
"Allow" tap works at darkness 80 (or the fallback is built and verified).

## 5. Richer notification · P4

- While on: title "Dimmer · Candlelight · 60 %" (or "Custom · 60 %"), text shows the fade/schedule
  state ("Fading in until 22:30", "Until 07:00"). Actions: **Lighter** (−10) · **Darker** (+10) ·
  **Pause 15 min**. While paused: "Paused · resumes 23:15", actions **Resume** · **Off**.
- Tap opens the app. Low importance, silent, no badge. Dismissing it (Android 14+ allows it) does
  not change dimming; it reappears on the next state change.
Acceptance: emulator `dumpsys notification --noredact` shows the right actions per state; each
action changes state (verified with `dumpsys window` / repository log).

## 6. Widget, tiles, shortcuts · P5

- **Widget** (RemoteViews, D-V3-05): small (2×1): power button + current preset name (tap cycles
  presets). Wide (4×1): power + up to four cycle presets as buttons. Shows On/Paused/Off. Material
  You colours on Android 12+. Updates within 1 s of any state change.
- **Tiles** (D-V3-06): existing **Dimmer** tile = on/off (unchanged behaviour, subtitle now shows
  preset). New **Dimmer presets** tile: Off → first cycle preset → … → last → Off; subtitle =
  preset name + darkness. Long-press opens the app. Both open the app if accessibility is missing.
- **App shortcuts**: static "Turn off", "Candlelight", "Deep red"; pinned per-preset shortcuts from
  the preset menu. A shortcut applies without showing the app UI.
Acceptance: emulator `cmd statusbar click-tile` walks the full cycle; `dumpsys appwidget` shows
the provider; widget/shortcut intents change state (broadcast/launch via adb); UI visible on a
screenshot.

## 7. Setup, disclosure, diagnostics · P6

- **Prominent disclosure** before sending the user to Accessibility settings (Play requirement,
  RESEARCH §2.9): what the service does (draws the dimming layer and, if enabled, reads the
  accelerometer/light sensor inside the app), what it does not (never reads screen content, never
  collects or shares data), buttons **"Agree and open settings"** / **"Not now"**. Shown every time
  until access is granted; refusal leaves the app usable with an explanation card.
- **Diagnostics** card (Settings → "Status"): accessibility bound yes/no; backlight method in use;
  "Modify system settings" granted; notifications allowed; next schedule event; recovery
  instructions (shake, tile, notification, reboot to safe mode). Each problem has one button to the
  exact settings screen.
- **"Dimmer stopped" notification** when the service unbinds while dimming was on (not when the user
  turned it off), tap → the app's fix screen.
Acceptance: emulator: disclosure appears before settings, "Not now" never opens settings;
disabling the service in Settings while on posts the notice; diagnostics show correct states.

## 8. Ambient light (if cheap) · P6

- "Adjust to room light" (default off): very dark (< 3 lux for 10 s) → switch to the **dark-room
  preset** (default Deep red); bright (> 150 lux for 10 s) → suspend the overlay (backlight
  restored) until < 80 lux; between → the chosen preset. Only while dimming is on.
Acceptance: unit tests for the hysteresis state machine; emulator `sensor set light` drives all
three states.

## 9. Automation (Tasker / intents, if cheap) · P4

- Off by default: "Allow other apps to control Dimmer" enables an exported receiver (disabled
  component when off).
- Actions `com.plainapps.dimmer.action.ON | OFF | TOGGLE | PAUSE (extra minutes) | RESUME | DARKER |
  LIGHTER (extra step 1–50, default 10) | SET (extras darkness, tint, strength) | PRESET (extra
  name) | NEXT_PRESET`.
Acceptance: emulator `am broadcast` for each action changes state; with the switch off, the same
broadcast does nothing.

---

## Not in v3
Per-app anything; weekday or multi-stage schedules; location-based sun times; RGB/Kelvin/green/blue
filters; grayscale/invert/colour-blindness; vignette/texture/animated filters; floating controls;
volume-button control; safety floors/timeouts; notification preset buttons; OEM-specific setup
guides; import/export; any monetisation; root; Android TV; sounds, focus, eye breaks, wallpapers;
a mode without the accessibility service (LATER, see RESEARCH §2.9 Android 17 risk); Android
"Extra dim"/Night Light control via `WRITE_SECURE_SETTINGS`; Play Console declaration and video
(owner task at release).
