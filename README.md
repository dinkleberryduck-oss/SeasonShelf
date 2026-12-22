# SeasonShelf (Android)

An Android app for organizing local MP4 video files into shows, seasons, and episodes—complete with auto-parsing (`S01E02`, `1x02`), watched tracking, cover art, built-in playback, and external player launch.

## How to Build the Installable APK

### Option 1: GitHub Actions (No Android Studio needed)
1. Create a new GitHub repository and upload/push all files in this folder.
2. Open the **Actions** tab, select **Build Android APK**, and run it (it also runs automatically on push to `main`).
3. Download the **SeasonShelf-debug-apk** artifact and install `app-debug.apk` on your Android phone.

### Option 2: Android Studio
1. Open this folder in **Android Studio** (Koala / Ladybug or newer).
2. Wait for Gradle Sync to finish (it uses JDK 17 and Android SDK 34).
3. Click **Build > Build Bundle(s) / APK(s) > Build APK(s)**.
4. Install `app/build/outputs/apk/debug/app-debug.apk` on your device.

## Key Features
- **Shows & Seasons:** Group MP4 files into custom shows with descriptions and poster/cover images.
- **Season Tabs & Progress:** Switch between seasons with a watched progress bar per season.
- **Multi-MP4 Import:** Pick multiple `.mp4` files at once via Android's Storage Access Framework (`takePersistableUriPermission`), no broad storage permission required.
- **Smart Filename Parsing:** Automatically detects `S01E02`, `1x02`, `Season 1 Episode 2`, and `E03` patterns and cleans episode titles.
- **Built-in & External Playback:** Play inline with `VideoView` + `MediaController` or launch VLC / MX Player / default player.
- **Local Persistence:** Stores library metadata as JSON in internal app storage (`library.json`).
