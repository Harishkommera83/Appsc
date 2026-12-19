# APPSC Group 2 Android wrapper

This Android Studio project wraps the existing HTTPS website:
https://harishkommera83.github.io/Group-2/

## Build an APK
1. Install Android Studio (with Android SDK / API 35).
2. Open this project folder in Android Studio.
3. Allow Gradle sync to finish.
4. Select **Build > Build Bundle(s) / APK(s) > Build APK(s)**.
5. Android Studio will show the generated APK location (normally `app/build/outputs/apk/debug/app-debug.apk`).

## Included
- WebView with JavaScript and DOM storage enabled.
- Persistent WebView website storage (subject to Android WebView behavior).
- Audio playback support.
- Back-button navigation.
- Loading progress indicator.
- HTTPS-only website loading.

## Important notes
- This is a WebView wrapper, not a fully offline/native rewrite. Internet is required to load the hosted website.
- The website's own behavior and any third-party APIs remain controlled by the website.
- Test Telugu text, audio playback, quiz scoring, refresh, and Gemini API-key saving on a real device before distribution.
- The project source is provided; an APK has not been compiled in this environment because Android SDK/Gradle build tools are not installed here.
