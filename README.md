# StuManage Android App

Native Android wrapper for the StuManage web application using **Capacitor**.

## Setup

1. Install dependencies:
   ```bash
   npm install
   ```

2. Add Android platform:
   ```bash
   npx cap add android
   npx cap sync
   ```

3. Open in Android Studio:
   ```bash
   npx cap open android
   ```

## Building the .aab Bundle

1. Open the `android/` folder in **Android Studio**
2. Go to **Build** → **Generate Signed Bundle / APK**
3. Select **Android App Bundle**
4. Create or select your signing key
5. Choose **release** build variant
6. Click **Finish** — your `.aab` file will be generated!

## Updating the App URL

When you deploy your Next.js app to Vercel, update the URL in:
- `capacitor.config.json` → change `server.url`
- `www/index.html` → change `APP_URL`

Then run `npx cap sync` to apply changes.

## Tech Stack
- Capacitor 7.x
- Android Studio (for .aab builds)
- Next.js web app (hosted on Vercel)
