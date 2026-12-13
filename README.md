# Background Player (Android)

Free Android app (no subscription) for background playback of **local audio/video** and **direct HTTP(S) media file URLs**, plus a foreground-only official YouTube embed.

It does **not** download YouTube audio, hide ads, or keep YouTube playing after you leave the screen. Background listening of YouTube itself remains a YouTube Premium feature inside YouTube’s own apps.

## What you get
- Media3 ExoPlayer inside a `MediaSessionService` (foreground service, `mediaPlayback` type)
- Lock-screen and notification controls from the media session
- Picture-in-Picture on the in-app player
- Search over your library, favorites, and playlists (DataStore)
- Sleep timer (15 / 30 / 45 / 60 minutes) via a session command that pauses playback
- Dark and light Material 3 themes
- Local file picker (`OpenDocument`, persistable permission)
- YouTube: Custom Tabs to the official site, or an embed `WebView` that is destroyed in `onStop`
- `minSdk` 26, `targetSdk` / `compileSdk` 35 (Android 15), sized for current Samsung phones including Galaxy A36

## Build on your computer
1. Install Android Studio (latest stable) with Android SDK 35 and JDK 17.
2. Open this folder (the one that contains `settings.gradle.kts`).
3. Let Gradle sync. If Android Studio asks to use the Gradle wrapper, accept it, or use the included `gradle/wrapper/gradle-wrapper.properties` (Gradle 8.11.1).
4. Connect a phone or start an emulator (API 26+).
5. Run the `app` configuration, or use **Build > Build Bundle(s) / APK(s) > Build APK(s)**.
6. The debug APK is at `app/build/outputs/apk/debug/app-debug.apk`.

Command line, after the wrapper jar exists (`gradle wrapper` from a local Gradle install if needed):

```
./gradlew assembleDebug
```

## Build the APK with GitHub Actions
1. Create an empty GitHub repository.
2. Upload every file and folder from this project to the repository root, including `.github/workflows/build-apk.yml`.
3. Open **Actions**, choose **Build Android APK**, and run the workflow (it also runs on pushes to `main` or `master`).
4. Download the `BackgroundPlayer-debug-apk` artifact, unzip it, and install `app-debug.apk`.
5. If Android blocks the install, allow installs from that source for this one file.

## Notes
- A YouTube page URL is rejected by the direct-stream field on purpose.
- The embed activity calls `finish()` from `onStop`, so YouTube audio cannot continue behind the lock screen.
- Notification permission is requested on Android 13+ so the media controls can appear.
