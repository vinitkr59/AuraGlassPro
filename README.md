# AuraGlass Pro — Cloud APK Builder (GitHub Actions)

Build a ready-to-install Android `.apk` for **AuraGlass Pro** in 2 minutes using **GitHub Actions** — no Android Studio required!

## Steps to Get Your `.apk` (Free)

1. **Create a free GitHub account** (or sign in) at https://github.com
2. Click **+** (top right) → **New repository**, name it `AuraGlassPro`, and click **Create repository**.
3. **Unzip** `AuraGlassPro-APK-Builder.zip` and upload all files inside the `AuraGlassPro-APK-Builder` folder to your repository (make sure the hidden `.github/workflows/build-apk.yml` folder is included).
   - *Tip:* On a computer, you can drag-and-drop all files/folders on GitHub's "uploading an existing file" page, or push via Git.
4. Open the **Actions** tab in your GitHub repository:
   - You will see **Build AuraGlassPro APK** running automatically (takes ~2 minutes).
   - Once it shows a green checkmark (✅), click on the workflow run.
   - Scroll down to **Artifacts** and click **AuraGlassPro-APK** to download the zip containing **`app-debug.apk`**.
5. Transfer/download **`app-debug.apk`** to your Android phone (CMF Phone 2 Pro), tap it, allow *"Install unknown apps"* if asked, and install!

## What's Inside the APK
- Full **AuraGlass Pro** Liquid Glass + Dynamic Island + Whole-App Rhythm Ambient Light + Dolby Spatial + Live Synced Lyrics UI (`app/src/main/assets/index.html`).
- Hardware-accelerated Android WebView (`120Hz` smooth).
- Native Android file picker enabled for **Add Local Songs (FLAC/WAV/MP3)** and **Load .LRC**.
- Background `KeepAliveService` foreground service so playback stays alive when you switch apps.
