# Andro health (Android, Kotlin, Jetpack Compose)

Device health and performance analyzer. Three tabs: **Dashboard**, **Live Monitor**, **Deep Diagnosis**.
Dark mode by default, Material 3, MVVM, Coroutines/Flow, Room. Phones and tablets (bottom bar on phones, navigation rail and multi-column grids on wide screens).

> **Build status:** the code was written without access to an Android SDK, so it has **not been compiled or run on a device yet**. Expect to fix a few small compile errors on first build. Everything below describes what the code is designed to do.

## Requirements
- Android Studio Koala (2024.1) or newer, JDK 17 (bundled with Android Studio)
- Android SDK 34 installed (Studio offers to install it)
- Device or emulator with Android 8.0+ (API 26+)

## Open and run
1. Android Studio → **Open** → select the `DeviceHealth` folder.
2. Let Gradle sync (it downloads Gradle 8.9 per `gradle/wrapper/gradle-wrapper.properties` and all dependencies).
3. Pick a device and press **Run**.

## Build an APK
- Debug APK (installable immediately): **Build → Build Bundle(s) / APK(s) → Build APK(s)**, or
  `./gradlew assembleDebug` → `app/build/outputs/apk/debug/app-debug.apk`
  (if there is no `gradlew` yet, run `gradle wrapper` once, or use the Studio menu).
- Release APK: **Build → Generate Signed Bundle / APK…**, create a keystore, choose APK + release.
- Install on a phone: `adb install app-debug.apk`, or copy the file to the phone and open it (allow "install unknown apps").

## What is real, what is not
Every number comes from a public Android API. Where Android does not expose something to ordinary apps, the UI says **"Not available"** with the reason. Nothing is simulated.

| Area | Real data | Not available to normal apps (shown as such) |
|---|---|---|
| RAM | Total/available/threshold/low flag (`ActivityManager`) | Other apps' memory |
| Storage | Total/free (`StatFs`); largest media files (MediaStore, needs permission); app sizes (needs Usage access) | Largest non-media files/folders (Android 11+) |
| CPU | Cores, ABI, hardware, per-core frequency *if the device allows reading sysfs*, this app's own CPU use | System-wide CPU % (blocked since Android 8), CPU temperature |
| Battery | Level, status, source, temperature, voltage, health flag; current/charge counter/cycle count when the device reports them | Capacity/design capacity, per-app battery use |
| Thermal | `PowerManager` thermal status (API 29+), headroom (API 30+), battery temperature | CPU/GPU temperature |
| Network | Type, validated state, metered, OS link-speed estimate, device-wide bytes/s via `TrafficStats` | Per-app data, true speed test (no outside servers are contacted) |
| Apps | Name, icon, package, permissions; size, last used, 30-day screen time **with Usage access** | Running processes, per-app RAM/CPU/battery, wake-ups |
| Benchmark | Measured CPU, memory-copy, storage write/read timings | – |

Labels you will see: **MEASURED** (a real timing), **ESTIMATE** (a computed value). The health score and the benchmark "performance index" are heuristics derived from measured values; the Dashboard shows the exact penalty breakdown and the index is explained on screen.

## Permissions
- `PACKAGE_USAGE_STATS` – special access, the user grants it in Settings (button provided).
- `READ_MEDIA_*` / `READ_EXTERNAL_STORAGE` (≤ API 32) – runtime request, only to list largest media files.
- `QUERY_ALL_PACKAGES` – list installed apps. **Note:** Google Play restricts this permission; fine for sideloading, but a Play release needs a policy declaration.
- `ACCESS_NETWORK_STATE` – connection type/state.
No root, no hidden APIs, no internet permission.

## Safety
The app never deletes files, disables apps or kills processes. Fix buttons show a confirmation dialog and then only open the relevant Android Settings screen.

## Architecture
```
data/   SystemSampler (readers) · Analyzer (score + issues) · Benchmarks · AppScanner · Perms · Room (Db.kt) · Models
MainViewModel   StateFlows: snapshot, live (in-memory), history (Room, 24 h), apps, perms, report, benchmark state
ui/     Theme · Components (gauge, interactive chart, cards) · Dashboard · Live · Diagnosis (8 sub-tabs)
```

## Known limitations
- Monitoring runs only while the app is on screen (no background service, so no battery drain or notification). History therefore has gaps when the app is closed.
- Storage read benchmark may be inflated by the OS page cache; it is labelled.
- Battery current units differ between manufacturers; shown "as reported".
- Not tested on real hardware yet (see build status above).
