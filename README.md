# Gym Tracker Android

This is an Android Studio project that wraps the supplied gym_tracker.html in an Android WebView.
JavaScript and DOM storage are enabled so the app's localStorage-based attendance history persists on the device.

## Build an APK
1. Install Android Studio (with Android SDK Platform 35).
2. Open this folder in Android Studio.
3. Let Gradle sync finish.
4. Select Build > Build Bundle(s) / APK(s) > Build APK(s).
5. Android Studio will show the generated APK location (normally app/build/outputs/apk/debug/app-debug.apk).

For a shareable release APK: Build > Generate Signed Bundle / APK > APK, then create/select a signing key.
