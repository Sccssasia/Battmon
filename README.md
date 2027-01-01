# OPPO Battmon

A small, offline battery and charging monitor for OPPO (ColorOS / OPLUS) phones, built with Material 3.
It shows live charging power in watts, battery level, temperature, thermal status, current and voltage, and draws a live chart of them.



- Application ID: `com.battmon.sccss`
- Version: 4.4
- Minimum Android: 8.0 (API 26)
- Target Android: 14 (API 34)
- Language: Java, Material Components for Android
- Status: personal project, built as a debug APK

## Features

- **Live tab**: while the charger is connected it shows charger voltage (V), current (A) and power (W) together. At other times it shows battery voltage (V), current (A), temperature and thermal status. It also shows the **charge session** (time, battery % from and to, max / min / average power, current and temperature) and the **discharge session**. Plugging in the charger resets the discharge stats and starts a new charge session. Averages are weighted by time, and for charge sessions the top-off phase (98% and above, or "Full") is left out of power, current and temperature, so the numbers and the charger comparison describe the real charging.
- **Drain tab** (new in 4.0): shows which apps use the battery, for the main user, the **work profile** and cloned apps, and for system apps and Android itself.
  - Header card with the total, a colored share bar and the top apps.
  - **Since charge** shows Android's estimate since the last full charge. **Live** starts a window when you open the tab (or tap Restart live) and shows what the apps use from that moment, updating every few seconds.
  - Filters: All, User, System, Work.
  - Each app has an icon, its share in %, mAh, and whether it is active now (CPU %), running in the background or not running.
  - Tap an app to **Stop now** (force stop), **Keep stopped** (also blocks background activity, can be undone) or open **Info**. **Stop high-drain apps** stops several at once after you confirm the list.
  - Protected apps (Android core, system UI, phone, Settings, your keyboard and launcher, Shizuku and this app) cannot be stopped from here.
  - Reading and updating happen only while the tab is open on screen. Nothing runs in the background for it.
- **Doze tab** (new in 4.4, needs Shizuku): everything about Doze in one place. It runs only while the tab is open.
  - **Right now**: Deep Doze and Light Doze in plain words (Awake, Screen off waiting, Getting ready to doze, Dozing, Maintenance window, Forced by you), battery saver state, and the time spent in Doze since the last charge (read from `dumpsys batterystats`, shown as the phone words it).
  - **Force deep Doze now** and **Leave Doze**.
  - **Why is it not dozing?**: reads `dumpsys deviceidle` and lists what blocks Doze (screen on, charger connected, Doze switched off, movement). Has a Copy raw data button.
  - **Doze speed (experimental)**: Faster, Fastest (for testing) and Default presets that change the Doze timers with `device_config`. Some Android builds ignore this, and messages can arrive later when Doze starts sooner. Default removes the changes.
  - **Battery saver settings**: saver switch, automatic start level (Off, 15, 20, 30, 50%), Adaptive battery and App standby switches.
  - **Doze whitelist**: apps that ignore Doze, with names. Apps added by you can be removed. System entries stay.
  - **Doze killers** (wakelocks and alarms), **Battery stats** and **Saver profile** (one switch that applies a set of battery-saving settings and restores your original values when turned off).
- **Tools tab** (new in 4.2, needs Shizuku): power-user tools that run only while the tab is open. No network tools.
  - **Bloat apps**: lists removable system and vendor apps (Suggested, All safe, Risky too, Disabled). Apps are *disabled* for the main user (`pm disable-user`), not uninstalled, so you can turn them back on at any time. Core Android, Google and ColorOS parts are never listed.
  - **Permissions**: pick an app and switch its runtime permissions and app operations (background run, wake lock, boot start and more) on or off.
  - **App control**: standby bucket, stop now, keep stopped, never-stop list, wakelock block, permissions and app info for one app.
  - **Never-stop list**: apps that the Drain tab stop-many buttons always skip.
  - **Wakelocks and alarms**: which apps keep the phone awake or wake it often, from `dumpsys batterystats` and `dumpsys alarm`. Has a Copy raw data button.
  - **Battery stats**: time on battery, screen-off drain and estimated capacity, with a reset button.
  - **CPU and GPU live**: frequency and load per core and GPU load, updated every 2 seconds while the screen is open.
  - **Display**: refresh rate, animation scale and screen density (with an automatic 10 second revert if you do not confirm).
- **Chart tab**: live line chart with Watts, Current, Temperature and Battery % series.
- **Cool tab**: Cool down closes background apps, turns on battery saver, dims the screen, limits the display to 60 Hz and can turn on airplane mode. It stops by itself at 36 C and restores your settings. Needs Shizuku.
- **History tab**:
  - **Battery health**: shows every health source the phone provides, with its name. See "Battery health" below.
  - **Charger comparison**: compares your chargers and cables by average and peak watts, temperature and charging speed (% per minute).
  - **Session history**: the last sessions with time, battery %, watts and temperature. Tap a charge session to name its charger.
  - **Export CSV** saves all sessions to a file you choose. **Delete history** clears them.
- **Settings tab**: theme (System, Light, Dark, AMOLED black), update interval (1 to 30 seconds), hot alert, background logging, keep the screen on (optional), Drain tab update time (5 to 60 seconds), Shizuku, battery cells (Auto, 1 cell, 2 cells), charger rating and Diagnostics buttons.
- **Hot alert with sound**: a notification with sound and vibration when the battery reaches your chosen temperature (35 to 55 C). The default is a built-in rising two-second sweep (500 to 1500 Hz, pulsed) that follows the timing and frequency guidance of ISO 7731 danger signals but is much softer than a siren. It is generated when the app is built, so it adds no audio file to the repository. In Settings you can tap a sound to hear it before choosing: the built-in sweep, the phone notification sound, silent, or any sound from the phone. There is also a switch to use the alarm volume, and a Test button.
- **This phone card** (Live tab): device, Android version and patch, kernel, RAM used, free storage, uptime and Shizuku state. A banner at the top of the Live tab tells you when Shizuku is not connected.
- **Background logging**: sessions keep being recorded when the app is closed, with no notification (see below).
- **Home screen widget**: percentage, state, power, current, temperature and voltage. Customize it: background (6 colors), opacity, text color, text size and which values to show.
- **Material 3 design**: dynamic colors, light / dark mode, AMOLED black, themed icon.

### Battery drain per app

Android does not measure the power of each app. It measures the total, then estimates each app's share from how long it used the CPU, mobile radio, GPS, Wi-Fi and so on. These are the same numbers as Settings, Battery. The Drain tab reads them through Shizuku (`dumpsys batterystats`) for every user on the phone and turns them into percentages of the total shown. The screen's power is already shared between the apps that were in use, and screen, idle and mobile standby are listed in the header as shared power. The app also shows what the battery gauge measured in the same time, so you can see how close the estimate is. The percentages are the best the phone offers, but they can never be exact.

Stopping an app uses `am force-stop` for the app's own user. Android may start an app again if it has a background service. **Keep stopped** blocks that with the `RUN_IN_BACKGROUND` and `RUN_ANY_IN_BACKGROUND` app operations, the same as the Restricted battery setting. You can allow an app again from the Drain tab (Apps kept stopped).

The Drain tab also shows what each app is doing now (foreground, visible, foreground service, background service, cached) using the process list from Shizuku. The Background filter lists apps running in the background, and Stop all background apps stops the ones you tick (optionally keeping them stopped).

### Cool tab sensors
With Shizuku the Cool tab shows real temperatures from the thermal service and the kernel thermal zones (battery, CPU, GPU, body, modem, power IC, USB port and more), plus the thermal status and headroom.

### Colours
Settings, Colours: System (Material You, follows the wallpaper), App green, or a fixed colour.

### Background logging

Android needs a visible notification for an always-running background service, so the app does not use one. It uses scheduled jobs instead: while charging it samples about every 20 seconds, and on battery about every 15 minutes. Plug and unplug times are caught exactly when possible. ColorOS may stop background apps, so open the app's battery settings (button in Settings) and allow background activity. Turn the switch off in Settings to stop all background work. A background job waits a moment for the Shizuku connection after the app starts. If Shizuku worked before but is not available at that moment, the sample is skipped, so approximate numbers are never mixed into a session.

### Charger and cable detection

Android does not tell apps the brand or model of a charger. The app detects the type (AC, USB or wireless), whether the phone reports fast charge, and the power level reached, for example "AC fast, 20-30 W". A different cable that limits power gives a different type. Tap a charge session to name that charger once (for example "Original 45W"). The same detected type is then named automatically in future sessions.

### Battery health

Only the phone's own fuel gauge knows the exact health, and not every phone shares it, so the app never invents a number. It shows each source separately and uses the most reliable one it has:

1. Battery hardware values read through Shizuku (full charge capacity, health, charge cycles and design capacity from the OPPO battery driver), when the phone lets the shell read them.
2. Android battery health value (Android 14 and newer, if the phone provides it).
3. Capacity learned by Android (through Shizuku).
4. Capacity measured from your own charge sessions (current x time divided by % gained, using sessions of 15% or more with steady logging).
5. A rough estimate from the charge counter.

Health % compares the full capacity with the design capacity. The design capacity comes from the phone, or you can set it from the spec sheet.

## How it gets its data

The app has two data paths and picks the best one automatically.

| Path | What it reads | Accuracy |
| --- | --- | --- |
| **Shizuku (recommended)** | Runs `dumpsys battery` through Shizuku and reads the OPPO / OPLUS values: `Charger voltage`, `Battery current`, `ChargeFastCharger`. | Close to the real value. Watts = battery current x battery pack voltage. The current unit is checked against the exact OPPO value. |
| **Android API** | `BatteryManager` current and voltage. | Approximate. On dual-cell (SuperVOOC) batteries the reading can be about half of the real power. The current is taken as microamps, as Android defines it. |

**Power calculation.** Watts are always the power going into (or out of) the battery: battery pack voltage x battery current. While charging, the Live tab also shows the charger voltage. Charger voltage x battery current is not used, because on phones with a 2:1 charge pump the charger side carries half the current, so that product would show about twice the real power.

**Dual-cell (2S) detection.** Some phones use two battery cells in series. Auto mode also looks for two separate cell voltage fields in `dumpsys battery`. It only reports **Dual-cell: CONFIRMED** on conclusive evidence: (0) the phone reports two separate cell voltages (cell 1 and cell 2) in `dumpsys battery`, (1) Android reports a battery voltage above 5.5 V, (2) battery energy divided by charge is a 2-cell voltage, or (3) with the charger unplugged for over a minute, the OPPO voltage field keeps reading about twice the battery voltage (it has to repeat for at least 30 seconds, so a stale value right after unplugging is ignored). A charger voltage of about twice the battery voltage while charging is NOT evidence, because single-cell phones with a 2:1 charge pump behave the same way. If nothing is conclusive, the app says **Not confirmed** and assumes 1 cell. That is not proof of a single cell. If you know your battery is dual-cell, choose **2 cells** manually. In 4.4 the result needs evidence in 3 samples in a row, and a sample without evidence starts the count again. Tap **Re-test cell detection** to clear everything stored: it runs a test straight away and shows a clear result (evidence found, or no evidence so 1 cell stays). Set the **Charger rating (W)** (for example 45) and the app compares the peak charging power below 60% with it: if the peak is at least 60% of the rating, 1 cell fits (a 2-cell pack would need more than the charger can give). A peak near half suggests 2 cells, but it is only a hint and never confirms anything. It works on any phone.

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
- Permissions: notifications (hot alert), start after reboot (to restart background logging), vibration, and see all installed apps (to show app names and icons in the Drain tab). No storage, location, camera or contacts access.
- Session history is stored only inside the app. CSV export uses the system file picker, so you choose where it goes.
- No Google Play Services, Firebase, ads or analytics.
- The only Shizuku-related permission is the standard one used to talk to the Shizuku app, and it is only used when you grant it.
- The only Google-made library is Material Components (open source UI toolkit, works offline). Build tools are downloaded from Google's Maven repository during the GitHub build only.

## Project layout

Everything is written into the repository by the first step of the workflow:

```
app/src/main/java/com/example/battmon/MainActivity.java   UI, sampling, Shizuku access
app/src/main/java/com/example/battmon/Sessions.java       sessions, history, charger comparison, CSV
app/src/main/java/com/example/battmon/Drain.java          battery statistics parsing, users, stop and keep-stopped actions
app/src/main/java/com/example/battmon/DrainUi.java        the Drain tab screen
app/src/main/java/com/example/battmon/Tools.java          shell commands and parsers for the Tools tab
app/src/main/java/com/example/battmon/ToolsUi.java        the Tools tab screens
app/src/main/java/com/example/battmon/Thermal.java        thermal sensors and thermal level
app/src/main/res/raw/alert_sweep.wav                       generated by the workflow (python3), not stored in the repository
app/src/main/java/com/example/battmon/LogJobService.java  background logging jobs
app/src/main/java/com/example/battmon/Alerts.java         hot alert notifications
app/src/main/java/com/example/battmon/Health.java         battery health report
app/src/main/java/com/example/battmon/BattWidget.java     home screen widget (and WidgetConfigActivity)
app/src/main/java/com/example/battmon/ChartView.java      custom line chart (no chart library)
app/src/main/res/layout/activity_main.xml                  tabs and Material 3 layout
app/src/main/res/mipmap-anydpi-v26/ic_launcher.xml         adaptive and themed icon
app/src/main/AndroidManifest.xml                           Shizuku provider and permission
```

The Java package is `com.example.battmon`, while the installed application ID is `com.battmon.sccss`.

## Troubleshooting

- **"App not supported" / parse error when installing**: you tried to install the downloaded zip. Extract it and install `app-debug.apk`.
- **Watts shows 0.0 W**: the phone is not charging, or the current is reported as 0 by the Android API. Enable Shizuku.
- **Watts looks about half of what you expect on a dual-cell phone**: the battery may be dual-cell while the app assumes a single cell. Open Settings and choose **2 cells (2S)**, or let the app detect it: connect Shizuku, unplug the charger and keep the app open for a few seconds.
- **Cool down says it needs Shizuku**: grant Shizuku access in Settings first. Battery saver is a system setting that only the shell can change.
- **Watts is lower than the charger rating (for example 45 W)**: the app shows power going into the battery, not the power the charger delivers. That is the correct value for the battery. Charging losses, a warm battery, a high charge level and heavy use while charging all reduce it.
- **"Data source" says Android API although Shizuku is installed**: Shizuku is not running or the permission was not granted. Check the status text on the Settings tab.
- **Drain tab says it needs Shizuku**: grant Shizuku access in Settings first.
- **Drain tab says it could not read the statistics**: the phone may print them in another format. In Settings, Diagnostics, tap Copy drain debug data and send the text to the developer.
- **An app comes back after Stop now**: it has a background service or an alarm. Use Keep stopped.
- **Thermal shows n/a**: thermal status needs Android 10 or newer.
- **Build fails on GitHub**: open the failed run, copy the error from the "Build debug APK" step and fix the matching part of `build.yml`.

## Limitations

- Values are read from what Android and the OPPO battery service expose. The reported watts are the power on the battery side, not the power drawn from the wall socket.
- Per-app drain is Android's estimate and cannot be exact. It restarts from zero after a full charge, so right after charging the list is short. Work profile apps show a letter instead of an icon when the same app is not installed in the main profile.
- Shizuku command execution uses a reflection call on the Shizuku API. A future Shizuku API change could break it. In that case the app falls back to the Android API instead of crashing.
- The battery health report and other slow tasks run on a separate thread, so the Live tab keeps updating while they load. Shell commands stop after a time limit.
- Wallpaper-based dynamic colors need Android 12 or newer and depend on the manufacturer's support.
- Background logging is best effort. The system and ColorOS can delay or stop jobs, so a session may miss samples or exact times.
- Battery health is exact only when the phone provides it. Other sources can be a few percent off.
- Dual-cell detection is evidence-based and cannot prove a single cell.
- The widget refreshes while the app or background logging runs, and at least every 30 minutes.
- This is a hobby project and has been tested only lightly.

## Credits

- Developed with GitHub by Danidu.
- [Material Components for Android](https://github.com/material-components/material-components-android) (Apache License 2.0).
- [Shizuku](https://github.com/RikkaApps/Shizuku-API) API by RikkaApps (Apache License 2.0).
