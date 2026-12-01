# MARUF AI (com.maruf.ai)

1. Open in Android Studio (Ladybug+), let it sync (creates the Gradle wrapper).
2. Firebase Console: create project, add Android app `com.maruf.ai`, enable **Firebase AI Logic** (Gemini Developer API), enable **App Check** (Play Integrity). Put `google-services.json` in `app/`.
3. Debug builds: run once, copy the App Check debug token from Logcat, register it in Firebase Console > App Check > Apps > Manage debug tokens.
4. Run: `./gradlew testDebugUnitTest assembleDebug` — APK: `app/build/outputs/apk/debug/`.
