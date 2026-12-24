# Native APK with working Contacts (Capacitor)

Free APK converters cannot access phone contacts. For a **real APK with Contacts**, use Capacitor on your computer.

## Requirements on your PC

- Node.js 18+ (https://nodejs.org)
- Android Studio (https://developer.android.com/studio)

## Steps

```bash
# 1. Create project folder and copy TripTab web files into "www"
npm create @capacitor/app@latest
# or manually:
mkdir triptab-native && cd triptab-native
npm init -y
npm install @capacitor/core @capacitor/cli @capacitor/android
npx cap init TripTab com.triptab.app --web-dir www

# 2. Copy index.html, manifest.json, sw.js, icons into the www/ folder

# 3. Add Android platform
npx cap add android
npx cap sync

# 4. For contacts plugin:
npm install @capacitor-community/contacts
npx cap sync

# 5. Open in Android Studio and build APK
npx cap open android
# Build → Build Bundle(s) / APK(s) → Build APK(s)
```

You must also update the app's pickContact() function to call the Capacitor Contacts plugin instead of navigator.contacts when running inside Capacitor.

Without that native plugin step, use the **GitHub Pages site in Chrome** for contact picking, and a PWABuilder APK for offline use of everything else.
