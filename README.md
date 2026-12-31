# Type-C Ustası

Minimalist, native 2D Android repair and soldering game built in Kotlin (`com.dayidevs.type_c_ustasi`). Drag the right power/socket module into the slot, solder inside the heat window, apply silicone, and run **TEST** to see whether the repair actually holds.

## Gameplay Loop

1. **Place Module:** Drag a module from the bottom tray into the empty slot (no spoiler hints before placement).
2. **Solder:** Hold the central circular station within the green temperature window while avoiding overheating.
3. **Silicone:** Tap the station after soldering to seal the connection.
4. **TEST:** Tap the station to validate the repair. Wrong module choices are not rejected on drop—they fail on **TEST** with screen shake, particles, and vibration.

## Core Features

- **50-Device Catalog:** Covers sockets, power banks, routers, thermal printers, PC/embedded boards, and high-draw gear mapped across `SOCKET_TYPE_C`, `TP4056_5V`, and `PD_65W`.
- **Shuffled Queue:** Randomized device order with repeat avoidance on reshuffles.
- **Level & Iron Scaling:** Persistent `SharedPreferences` progress (`best`, `counter`, `total_repaired`, `level`, `score`), iron wattage scaling from `45W` to `120W`, wider soldering windows, and reduced thermal jitter as levels climb.
- **Lean UI & Haptics:** Top HUD bar, custom `res/drawable` bitmap support with programmatic fallbacks, `VibrationEffect` haptics, no ads, and no audio tracks.

## Project Layout

- `app/src/main/java/com/dayidevs/type_c_ustasi/MainActivity.kt` — Single-file game loop, catalog, canvas renderer, and touch input.
- `app/src/main/res/drawable/` — Optional `mod_tp4056_5v`, `mod_pd_65w`, and `mod_socket_typec` assets.
- `app/src/main/res/mipmap-anydpi-v26/` — Adaptive launcher icon configuration (`ic_launcher`, `ic_launcher_round`).
- `docs/` — Optional GitHub Pages landing files (`index.html`, screenshots).

## Build & Install

1. Open the project in Android Studio and confirm `applicationId` / package is `com.dayidevs.type_c_ustasi`.
2. Build an APK via **Build > Build Bundle(s) / APK(s) > Build APK(s)** (debug) or **Build > Generate Signed Bundle / APK** (release).
3. Install on a device:

```bash
adb install app/build/outputs/apk/debug/app-debug.apk
