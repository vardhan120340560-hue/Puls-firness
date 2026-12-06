# Pulse: build the Android APK

## Easiest: build in the cloud (no Android Studio needed)
1. Create a free account at github.com and make a new repository.
2. Upload every file from this folder, including the hidden .github folder.
3. Open the repository's Actions tab. The "Build APK" job runs by itself (about 5 minutes).
4. Open the finished run and download the "pulse-apk" file. Unzip it to get app-debug.apk.
5. Send the APK to your phone, tap it, and allow "Install unknown apps" when asked.

## Or build on your computer
Needs Node 20, JDK 17 and Android Studio (for the SDK).
    npm install
    npx cap add android
    npx capacitor-assets generate --android
    npx cap sync android
    cd android && ./gradlew assembleDebug
APK: android/app/build/outputs/apk/debug/app-debug.apk

This is a debug APK, fine for personal use. A Play Store release needs a signed release build.
