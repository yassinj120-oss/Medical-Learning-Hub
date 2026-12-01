# Medical Learning Hub — Android APK Build

This project wraps the v5 standalone HTML platform in a Capacitor Android app.

## Build APK through GitHub Actions (recommended)
1. Create a GitHub repository named `medical-learning-hub-apk` (or any name).
2. Upload all contents of this folder to the repository root.
3. Open **Actions** tab.
4. Select **Build Medical Learning Hub APK**.
5. Click **Run workflow** (or wait for a push-triggered build).
6. When the workflow completes, open its run and download the artifact named **Medical-Learning-Hub-APK**.
7. Extract the artifact to obtain `app-debug.apk`, then install it on Android.

The app is a debug APK intended for testing and personal installation. A signed release APK is needed for Play Store publishing.
