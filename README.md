# OPPO Battmon

A small, offline battery and charging monitor for OPPO (ColorOS / OPLUS) phones, built with Material 3.
It shows live charging power in watts, battery level, temperature, thermal status, current and voltage, and draws a live chart of them.

Developed with GitHub by Danidu.

- Application ID: `com.battmon.sccss`
- Minimum Android: 8.0 (API 26)
- Target Android: 14 (API 34)
- Language: Java, Material Components for Android
- Status: personal project, built as a debug APK

## Features

- **Live tab**: charging power (W), battery percentage with progress bar, charging state, temperature, thermal status, current (mA), voltage (mV), power source (AC / USB / wireless, with a fast-charge flag when available) and the data source in use.
- **Chart tab**: live line chart with Watts, Current, Temperature and Battery % series, plus min / average / max and the time span shown.
- **Settings tab**: update interval slider (1 to 30 seconds, remembered between launches), Shizuku status and buttons, and the detected battery cell configuration.
- **Material 3 design**: dynamic colors that follow the system wallpaper (Android 12+), automatic light / dark mode, themed adaptive launcher icon.
- **Screen stays on** while the app is open, so the live values keep updating.

## How it gets its data

The app has two data paths and picks the best one automatically.

| Path | What it reads | Accuracy |
| --- | --- | --- |
| **Shizuku (recommended)** | Runs `dumpsys battery` through Shizuku and reads the OPPO / OPLUS values: `Charger voltage`, `Battery current`, `ChargeFastCharger`. | Close to the real value. Watts = current x charger voltage. |
| **Android API** | `BatteryManager` current and voltage. | Approximate. On dual-cell (SuperVOOC) batteries the reading can be about half of the real power. |

**Dual-cell auto detection.** When Shizuku is available, the app compares the OPPO charger voltage with the normal battery voltage. A ratio above 1.6 means a dual-cell (2S) battery. The result is saved, and used to correct the watts when Shizuku is not running later. Until it has been detected once, the Settings tab shows "Unknown".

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
- **Watts looks about half of the charger rating**: the Android API is being used on a dual-cell battery. Grant Shizuku access once so the app can detect the cell configuration.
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
