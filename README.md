# Kavora Android

Android app wrapper for [Kavora](https://kavora.ai.studio/) using the native Android WebView.

## Features
- Opens Kavora directly inside the app.
- JavaScript, DOM storage, and cookies enabled for website sign-in and app features.
- Supports website file-upload controls through Android's file picker.
- Back button navigates through website history.
- Pull down to refresh.
- Kavora pages stay in the app; links to other domains open outside the app.
- HTTPS-only WebView settings; mixed content and local file access are disabled.

## Build
Open this repository in Android Studio (JDK 17, Android SDK 35), sync Gradle, then build:
**Build > Build Bundle(s) / APK(s) > Build APK(s)**.

The GitHub Actions workflow also builds a debug APK on every push to `main` and on manual runs. Download it from the workflow run's Artifacts section.

Package: `com.kavora.app`
