# The Observatory — Android wrapper

A small native Android app that opens the live Observatory website in an Android WebView.
It does not rewrite the website, convert it to a PWA, or add a JavaScript bridge.

**Website:** https://thesalexxx.github.io/Observatory/

## What the app does

- Installs as **The Observatory** in the Android app drawer.
- Opens the live GitHub Pages site in a standalone app window.
- Keeps JavaScript and DOM storage enabled so the website's existing interface and `localStorage` features work.
- Keeps Observatory navigation inside the app.
- Opens other websites, email links, and telephone links in an appropriate external app.
- Handles links opened in a new tab by routing them through the same external-link policy.
- Shows a small retry screen when the main page cannot be reached.
- Uses no app-side analytics, account system, or native JavaScript bridge.

The app needs internet access to load the website. `localStorage` is stored in this app's WebView and is separate from Chrome/Firefox and from other devices.

## Build an APK through GitHub Actions (easiest)

1. Extract this archive.
2. Copy the `android/` folder into the root of your existing `Thesalexxx/Observatory` repository.
3. Copy `.github/workflows/build-android.yml` into the repository's `.github/workflows/` directory.
4. Commit both additions to `main`.
5. Open the repository's **Actions** tab and select **Build Observatory Android App**.
6. When the run succeeds, download the `observatory-android-debug-apk` artifact. It contains `app-debug.apk`.
7. Transfer the APK to your Android phone and install it. Android may ask you to allow installation from the app you're using to open the APK.

The workflow builds a debug APK for personal sideloading. It does not publish to Google Play.

## Build locally

Requirements:
- Android Studio compatible with Android Gradle Plugin 9.5.0 (the current stable Android Studio release as of December 2026).
- JDK 17.
- Android SDK Platform 36 and Build Tools 36.0.0.
- Gradle 9.9.4 or newer compatible Gradle 9.x.

Open the `android/` directory as a project in Android Studio, or from a terminal with Gradle installed run:

```bash
cd android
gradle :app:assembleDebug
```

The debug APK is written to:

```text
android/app/build/outputs/apk/debug/app-debug.apk
```

## App identity

- Application label: `The Observatory`
- Application ID: `com.salex.observatory`
- Minimum Android version: Android 6.0 (API 23)
- Compile / target SDK: 36
