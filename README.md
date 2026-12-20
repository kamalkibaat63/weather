# SkyCast Weather — Android App (Google Play Ready)

A modern Android weather & air quality application built with **Kotlin**, **Jetpack Compose**, **Material 3**, **Retrofit**, an Android **Home-Screen Widget**, and the free **Open-Meteo Weather & Air Quality APIs** (no API key required).

## Features
- Current weather hero card (temperature, feels-like, daily high/low, WMO condition & icon)
- **Live Air Quality (AQI) card** with US AQI, PM2.5, PM10, and color-coded health guidance
- **Home-Screen Widget (`SkyCast Weather & AQI`)** showing live temperature, high/low, condition, AQI pill, and one-tap refresh
- 24-hour scrollable hourly forecast with rain probability
- 7-day forecast with min/max temperatures
- Weather metrics grid (humidity, wind speed, UV index, rain chance, surface pressure)
- Global city search with autocomplete + one-tap GPS location + persistent last-selected city
- °C / °F toggle and automatic light/dark Material 3 theme
- Configured for **Android 15 (`targetSdk = 35`, `minSdk = 26`)** with R8 minification & resource shrinking
- Ready-to-upload **Play Store assets** in `play-store/assets/` (`app_icon_512x512.png` and `feature_graphic_1024x500.png`)

## How to Open & Run
1. Install **Android Studio Ladybug (2024.2+)** or newer.
2. Unzip `SkyCast_Android_Weather_App.zip` and open the `SkyCastWeather` folder in Android Studio.
3. Let Gradle sync (Android Studio will download dependencies automatically).
4. Click **Run** on an Android emulator or physical device, then long-press the home screen → **Widgets** → **SkyCast Weather & AQI** to add the widget.

## How to Publish to Google Play Store
1. **Set a unique Application ID:** Change `applicationId` and `namespace` in `app/build.gradle.kts` from `com.example.skycast` to your own reverse-domain ID (e.g., `com.yourname.skycast`).
2. **Generate an upload keystore:** In Android Studio, go to **Build → Generate Signed App Bundle / APK → Android App Bundle**, create a `.jks` keystore, and store it safely. (Or copy `keystore.properties.example` to `keystore.properties` and run `./gradlew bundleRelease`.)
3. **Locate the release bundle:** `app/build/outputs/bundle/release/app-release.aab`.
4. **Upload in Google Play Console:**
   - Create a new app in [Google Play Console](https://play.google.com/console).
   - Upload `play-store/assets/app_icon_512x512.png` and `play-store/assets/feature_graphic_1024x500.png`, plus at least 2 phone screenshots.
   - Fill out Store Listing, Privacy Policy URL, and Data Safety using `play-store/PLAY_STORE_LISTING.md`.
   - Upload `app-release.aab` to a **Closed Testing** track first (required for new personal developer accounts), then promote to **Production**.

## Cloud APK Build via GitHub Actions (No Android Studio Needed)
1. Unzip `SkyCast_Android_Weather_App.zip` and upload the contents of the `SkyCastWeather` folder to a new GitHub repository (make sure the `.github/workflows/build-apk.yml` file is included).
2. Open the **Actions** tab in your GitHub repository — the **Build SkyCast Android APK** workflow runs automatically on push (or click **Run workflow** manually).
3. Once the job finishes, scroll down to **Artifacts** and download **SkyCast-Debug-APK** to get `app-debug.apk` for your Android phone.
