# JARVIS Android

Android source project for the JARVIS assistant.

## Build

The included GitHub Actions workflow builds a debug APK when code is pushed to `main`/`master`, or when manually started from the Actions tab.

After a successful run, open the run in GitHub Actions and download the `JARVIS-APK` artifact. Extract the downloaded artifact ZIP to get `app-debug.apk`.

Requirements: JDK 17 and Gradle 8.9. The Android Gradle Plugin downloads the Android build tools during the build.
