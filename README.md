# My Garage

A local-first vehicle maintenance and service log with a shared web interface and Android WebView shell.

## Features
- Multiple vehicles with editable vehicle details and manual VIN/plate fields.
- Preloaded per-vehicle maintenance checklist with editable intervals, last service data, calculated next mileage/date, and status.
- Service history CRUD. Editing updates the original record ID and retains parts, brands, part numbers, fluid specifications, costs, shop, dates, mileage, detailed specs, and notes.
- Recording a service can update the matching maintenance item immediately. Next mileage is recalculated from last mileage plus interval.
- Tire setup, individual recommended PSI fields, staggered front/rear tire sizes, rotation and alignment logs.
- Saved value estimates and vehicle options/upgrades. No fake live lookup or valuation data.
- Dark/light theme, mileage units setting, JSON export/import.

## Test in Chrome
Open `app/src/main/assets/index.html` in Chrome, or serve the project directory with any static file server and open the page. Browser storage is local to that browser profile.

## Build Android APK
Requires JDK 17, Android SDK Platform 35, and Gradle 8.9 or compatible. From the project root:

```bash
gradle assembleDebug
```

APK output: `app/build/outputs/apk/debug/app-debug.apk`.

## GitHub Actions
Push the project to a GitHub repository's `main` or `master` branch, or run the workflow manually from Actions. The workflow is named **Build My Garage APK** and uploads the artifact **My-Garage-debug-APK**.

## Data and limitations
Data is stored locally with browser localStorage/WebView DOM storage. Chrome and Android keep separate local databases; use Settings → Export JSON backup and Import JSON backup to transfer data. Back up before clearing browser/app data or uninstalling. Vehicle VIN/plate lookup and live KBB/Edmunds valuations are intentionally not represented as working because no licensed/real provider integration is configured. Factory-specific maintenance intervals are not prefilled because no verified manufacturer schedule source is connected; editable custom intervals are supported.

## Project layout
- `app/src/main/assets/index.html` — shared web application
- `app/src/main/java/com/example/mygarage/MainActivity.java` — Android WebView host
- `app/src/main/AndroidManifest.xml` — app manifest
- `app/build.gradle`, `build.gradle`, `settings.gradle` — Gradle configuration
- `.github/workflows/build.yml` — GitHub Actions APK build

## GitHub Actions folder placement

The workflow searches the checked-out repository for `settings.gradle`, so the Android project may be at the repository root or inside an additional folder. Keep `.github/workflows/build.yml` at the repository root so GitHub Actions can discover it. After uploading, open **Actions** and run **Build My Garage APK**. The APK is uploaded as `My-Garage-debug-APK` only if the Gradle build succeeds.
