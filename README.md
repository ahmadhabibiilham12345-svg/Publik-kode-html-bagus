# Wilverse

Wilverse is a browser-based application. The source HTML is `Wilverse_Ultimate_V3_AI.html`.

## Android APK

The Android wrapper packages that HTML inside a WebView. Internet access is still needed for
features that use online services; local app features and saved browser data remain on the device.

To build a debug APK locally, install JDK 17, Android SDK Platform 35, and Gradle 8.9, then run:

```sh
gradle --no-daemon -p android assembleDebug
```

The APK is created at `android/app/build/outputs/apk/debug/app-debug.apk`. The
**Build Wilverse Android APK** GitHub Actions workflow also builds this APK on pushes that change
the app HTML or Android project, and uploads it as the `wilverse-debug-apk` workflow artifact.
Download it from the workflow run's **Artifacts** section. This is a debug APK, not a signed
Google Play release.
