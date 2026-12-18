# Android app

The Observatory Android app is a small native wrapper around the live Observatory website. It uses Android WebView; it does not bundle or reimplement the website.

**Live website:** https://thesalexxx.github.io/Observatory/  
**Application ID:** `com.salex.observatory`  
**Minimum Android version:** Android 6.0 (API 23)

## Behaviour

- Installs as **The Observatory** in the Android app drawer.
- Opens the live GitHub Pages site in a standalone app window.
- Keeps JavaScript and DOM storage enabled for the website's existing interactions and local storage.
- Keeps Observatory navigation inside the app.
- Opens external websites, email links, and telephone links in an appropriate Android app.
- Routes user-initiated `target="_blank"` links through the same URL policy.
- Shows a small retry screen if the main page cannot be reached.
- Uses no app-side analytics, account system, or native JavaScript bridge.

An internet connection is required to load the website. The WebView's local storage belongs to this app installation; it is separate from Chrome/Firefox and from other devices.

## Important website / APK relationship

The APK loads this URL from `MainActivity.java`:

```java
private static final String HOME_URL = "https://thesalexxx.github.io/Observatory/";
```

The APK does **not** contain a copy of `index.html`. Website changes appear in the app after the Pages deployment and the next page load/refresh. A website-only change does not require rebuilding or reinstalling the APK.

If the website host or project path changes, update `HOME_URL`, `SITE_HOST`, and `SITE_PATH` in `MainActivity.java` together, then build and test a new APK.

## Build using GitHub Actions

1. Open the repository's **Actions** tab.
2. Select **Build Observatory Android App**.
3. Run it manually, or push a change under `android/` or to `.github/workflows/build-android.yml`.
4. When the run succeeds, download the `observatory-android-debug-apk` artifact.
5. Extract `app-debug.apk`, transfer it to the phone, and install it. Android may ask permission to install apps from the chosen file manager/browser.

The debug APK is intended for personal sideloading. The workflow does not publish to Google Play. Artifacts are retained for 14 days.

## Build locally

Requirements used by the CI workflow:

- JDK 17
- Android SDK Platform 36
- Android Build Tools 36.0.0
- Gradle 9.9.4

Open the `android/` directory in Android Studio, or from a terminal with the compatible Gradle version installed:

```bash
cd android
gradle :app:assembleDebug
```

The APK is written to:

```text
android/app/build/outputs/apk/debug/app-debug.apk
```

## Native project map

- `app/src/main/java/com/salex/observatory/MainActivity.java` — WebView setup, URL routing, system bars, error and lifecycle handling.
- `app/src/main/AndroidManifest.xml` — app identity, internet permission, and launcher activity.
- `app/src/main/res/` — app icon and theme resources.
- `app/build.gradle.kts` — Android application configuration.
- `build.gradle.kts`, `settings.gradle.kts`, `gradle.properties` — native build configuration.

Keep the wrapper small. The website owns the user experience; native code should exist only to make that website feel like a proper app window and handle Android-specific behaviour.
