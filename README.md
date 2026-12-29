# MR ai — Native Android (Kotlin + Jetpack Compose)

A real-time, voice-only AI assistant built with Kotlin, Jetpack Compose, and the Gemini Live API (`models/gemini-4-live`) for natural **Bangla**, **English**, and mixed **Banglish** conversations.

Created by **Masud Rana** (Bangladeshi citizen, born in Noakhali district, computer engineer).

## Build a Real Debug APK for Free (No Android Studio Needed)

This project includes a ready-to-run GitHub Actions workflow (`.github/workflows/build-apk.yml`) that builds `app-debug.apk` in the cloud for free:

1. Create a free repository on [GitHub](https://github.com/new) and upload all files from this ZIP (make sure the `.github` folder is included).
2. In your GitHub repo, open **Settings → Secrets and variables → Actions** and add **one** secret:
   - **Recommended (secure):** `LIVE_PROXY_URL` = `wss://<your-deployed-app-domain>/api/live`
   - **Or for personal testing only:** `GEMINI_API_KEY` = your Gemini API key
3. Open the **Actions** tab → select **Build MR ai APK** → click **Run workflow**.
4. Wait ~2–3 minutes, open the finished run, and download **MR-ai-debug-apk**.
5. Unzip it on your phone and tap `app-debug.apk` to install.

## Build Locally in Android Studio

1. Open this folder in **Android Studio Hedgehog or newer**.
2. Copy `local.properties.example` to `local.properties`.
3. Set `LIVE_PROXY_URL` (recommended) or `GEMINI_API_KEY` inside `local.properties`.
4. Run **Build → Build Bundle(s) / APK(s) → Build APK(s)** (or `./gradlew assembleDebug`).
5. Install `app/build/outputs/apk/debug/app-debug.apk` on your Android phone (Android 8.0 / API 26+).

## Verification Note
This Android project was generated inside a web/Node.js sandbox that does not include the Android SDK/Java/Gradle compiler, so the binary `.apk` must be built via GitHub Actions above or Android Studio.
