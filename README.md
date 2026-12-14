# OPPO Battmon

A small, offline battery and charging monitor for OPPO (ColorOS / OPLUS) phones, built with Material 3.
It shows live charging power in watts, battery level, temperature, thermal status, current and voltage, and draws a live chart of them.



- Application ID: `com.battmon.sccss`
- Version: 3.4
- Minimum Android: 8.0 (API 26)
- Target Android: 14 (API 34)
- Language: Java, Material Components for Android
- Status: personal project, built as a debug APK

## Features

- **Live tab**: while the charger is connected it shows the charger voltage (V), current (A) and power (W) together. At all other times it shows battery voltage (V), current (A), temperature and thermal status. Also battery percentage, charging state, power source and the data source in use.
- **Cool tab**: a Cool down button that stops background apps, turns on battery saver, dims the screen, limits the display to 60 Hz and optionally turns on airplane mode. It stops by itself when the phone reaches 36 C, and restores your previous settings. Needs Shizuku. Software can only stop heat sources; unplugging the charger and ending heavy apps cools fastest.
- **Session stats (Live tab)**: charge time, battery % start to end, and max, min and average of power (W), current (A) and temperature while charging. The same is shown for discharging. Plugging in the charger resets the discharge stats. Stats are kept in memory while the app process runs.
- **Charge and discharge sessions** (Live tab): time, battery % from/to, and max / min / average power (W), current (A) and temperature. A new charge session starts when you plug in, and plugging in resets the discharge stats. Stats are collected while the app is open.
- **Chart tab**: live line chart with Watts, Current, Temperature and Battery % series, plus min / average / max and the time span shown.
- **Settings tab**: theme (System, Light, Dark, AMOLED black), update interval slider (1 to 30 seconds), Shizuku status and buttons, battery cell configuration (Auto, 1 cell, 2 cells), and a Diagnostics button that copies raw data.
- **Material 3 design**: dynamic colors that follow the system wallpaper (Android 12+), automatic light / dark mode, themed adaptive launcher icon.
- **Screen stays on** while the app is open, so the live values keep updating.

## How it gets its data

The app has two data paths and picks the best one automatically.

| Path | What it reads | Accuracy |
| --- | --- | --- |
| **Shizuku (recommended)** | Runs `dumpsys battery` through Shizuku and reads the OPPO / OPLUS values: `Charger voltage`, `Battery current`, `ChargeFastCharger`. | Close to the real value. Watts = battery current x battery pack voltage. |
| **Android API** | `BatteryManager` current and voltage. | Approximate. On dual-cell (SuperVOOC) batteries the reading can be about half of the real power. |

**Power calculation.** While charging, watts = charger voltage x current (the power drawn through the charge path). When not charging, watts = battery voltage x current. Values come from `dumpsys battery` through Shizuku when available.


**Dual-cell (2S) detection.** Some phones use two battery cells in series. Auto mode also looks for two separate cell voltage fields in `dumpsys battery`. It only reports **Dual-cell: CONFIRMED** on conclusive evidence: (0) the phone reports two separate cell voltages (cell 1 and cell 2) in `dumpsys battery`, (1) Android reports a battery voltage above 5.5 V, (2) battery energy divided by charge is a 2-cell voltage, or (3) with the charger unplugged, the OPPO voltage field is about twice the battery voltage. A charger voltage of about twice the battery voltage while charging is NOT evidence, because single-cell phones with a 2:1 charge pump behave the same way. If nothing is conclusive, the app says **Not confirmed** and assumes 1 cell. That is not proof of a single cell. If you know your battery is dual-cell, choose **2 cells** manually. Tap **Re-test** to clear a stored result.

The **Cool** tab runs Shizuku shell commands (`cmd activity kill-all`, `settings put global low_power 1`, screen brightness and refresh-rate settings, optionally airplane mode). Your previous values are saved and restored when cool-down stops.

This reduces how much heat the phone produces, it does not cool the hardware actively. Most of the heat while charging comes from the charger and the charging circuit, so unplugging, using a slower charger, taking off the case and avoiding heavy use while charging helps more. Cool down needs Shizuku because the app has no permission to change these settings on its own.

## Temperature and thermal status explained

The Live tab shows two different heat-related values.

**Temperature** is the battery temperature in degrees Celsius, reported by Android. As a rough guide while charging:

| Battery temperature | Meaning |
| --- | --- |
| Below about 38 C | Normal |
| About 38 to 42 C | Warm. Charging may start to slow down |
| Above about 42 C | Hot. Let the phone cool down, take off the case, avoid gaming while charging |

These ranges are only a rule of thumb. The exact limits depend on the phone.

**Thermal** is the thermal status level of the whole device, read from Android's `PowerManager.getCurrentThermalStatus()`. The system decides it from several heat sensors (battery, chip, skin) and uses it to throttle performance and charging on purpose, so the phone does not overheat. It needs Android 10 or newer; on older versions the app shows "n/a".

| Level | Name | What it means |
| --- | --- | --- |
| 0 | None | Normal. No throttling |
| 1 | Light | A little warm. Light throttling that you normally will not notice |
| 2 | Moderate | Throttling is active. The phone can feel slower and charging may slow down |
| 3 | Severe | Heavy throttling. Performance is clearly reduced, charging is usually slowed, and some features can be limited |
| 4 | Critical | The system has done everything it can to reduce heat and power use |
| 5 | Emergency | Important components are being shut down to protect the device |
| 6 | Shutdown | The phone is about to power off |

**How they relate:** a high battery temperature often goes together with a higher thermal level, but they are not the same number. The thermal level can rise because the processor is hot even when the battery is not. If Thermal shows 2 or higher while charging, the phone is deliberately limiting speed. Stop heavy use, remove the case, and let it cool.

## Setup

### 1. Get the APK (GitHub Actions)

The whole project is generated and built by one workflow file, `.github/workflows/build.yml`. There is no other source file in the repository.

1. Create a private repository on GitHub.
2. Add the file `.github/workflows/build.yml` (Add file, Create new file, type the full path).
3. Commit. The workflow runs automatically (about 3 to 6 minutes).
4. Open the run under the **Actions** tab and download the `oppo-battmon-apk` artifact.
5. The download is a **zip**. Extract it, then install `app-debug.apk`.

The workflow installs JDK 17, Gradle 8.7 and builds with Android Gradle Plugin 8.5.2, compile SDK 34.

### 2. Install

Allow installing from unknown sources for your file manager or browser, then open `app-debug.apk`. The app is a debug build signed with a debug key, which is fine for personal use.

### 3. Optional: enable Shizuku for accurate values

1. Install the Shizuku app and start it (for example with Wireless debugging). After a reboot it has to be started again.
2. Open OPPO Battmon, go to **Settings**, tap **Grant Shizuku access** and allow it.
3. On the **Live** tab, "Data source" should now read "Shizuku (OPPO values)".

## Privacy and security

- No internet permission. The app cannot send any data anywhere.
- No storage, location, camera, contacts or any other runtime permission.
- No Google Play Services, Firebase, ads or analytics.
- The only Shizuku-related permission is the standard one used to talk to the Shizuku app, and it is only used when you grant it.
- The only Google-made library is Material Components (open source UI toolkit, works offline). Build tools are downloaded from Google's Maven repository during the GitHub build only.

## Project layout

Everything is written into the repository by the first step of the workflow:

```
app/src/main/java/com/example/battmon/MainActivity.java   UI, sampling, Shizuku access
app/src/main/java/com/example/battmon/ChartView.java      custom line chart (no chart library)
app/src/main/res/layout/activity_main.xml                  tabs and Material 3 layout
app/src/main/res/mipmap-anydpi-v26/ic_launcher.xml         adaptive and themed icon
app/src/main/AndroidManifest.xml                           Shizuku provider and permission
```

The Java package is `com.example.battmon`, while the installed application ID is `com.battmon.sccss`.

## Troubleshooting

- **"App not supported" / parse error when installing**: you tried to install the downloaded zip. Extract it and install `app-debug.apk`.
- **Watts shows 0.0 W**: the phone is not charging, or the current is reported as 0 by the Android API. Enable Shizuku.
- **Watts looks about half of what you expect**: the battery may be dual-cell while the app assumes a single cell. Open Settings and choose **2 cells (2S)**, or let the app detect it: connect Shizuku, unplug the charger and keep the app open for a few seconds.
- **Cool down says it needs Shizuku**: grant Shizuku access in Settings first. Battery saver is a system setting that only the shell can change.
- **Watts is lower than the charger rating (for example 45 W)**: the app shows power going into the battery, not the power the charger delivers. Charging losses, a warm battery, a high charge level and heavy use while charging all reduce it.
- **"Data source" says Android API although Shizuku is installed**: Shizuku is not running or the permission was not granted. Check the status text on the Settings tab.
- **Thermal shows n/a**: thermal status needs Android 10 or newer.
- **Build fails on GitHub**: open the failed run, copy the error from the "Build debug APK" step and fix the matching part of `build.yml`.

## Limitations

- Values are read from what Android and the OPPO battery service expose. The reported watts are the power on the battery side, not the power drawn from the wall socket.
- Shizuku command execution uses a reflection call on the Shizuku API. A future Shizuku API change could break it. In that case the app falls back to the Android API instead of crashing.
- Wallpaper-based dynamic colors need Android 12 or newer and depend on the manufacturer's support.
- This is a hobby project and has been tested only lightly.

## Credits

- Developed with GitHub by Danidu.
- [Material Components for Android](https://github.com/material-components/material-components-android) (Apache License 2.0).
- [Shizuku](https://github.com/RikkaApps/Shizuku-API) API by RikkaApps (Apache License 2.0).
