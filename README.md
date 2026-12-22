# Cykleng

## You need
- Node.js 24 or newer
- Android: Android Studio 2026.1.4 or newer (Windows, Mac or Linux)
- iPhone: a Mac with Xcode 27 or newer

## First time
    npm install
    npx cap sync

## Ride place names and share images
- Install the Capacitor Filesystem and Share plugins (already listed in `package.json`), then run `npm install` and `npx cap sync`.
- Create a Geoapify project and enable Reverse Geocoding. Paste its API key into `GEOCODER_API_KEY` near the top of the script in `www/index.html`. A key shipped in a mobile app is visible to users; restrict it where possible, monitor its quota, and use a proxy for a public production app.
- Place names are cached on-device. Geocoding is attempted at ride start, at most once per minute while riding, and at ride finish. Without a configured key or network, the app shows coordinates instead.
- Geoapify's terms require OpenStreetMap and Geoapify attribution on the free plan. The share image uses a plain background, not map tiles. Review the [Geoapify terms](https://www.geoapify.com/terms-and-conditions/) and [reverse geocoding documentation](https://apidocs.geoapify.com/docs/geocoding/reverse-geocoding/) before release.
- The Activities privacy checkbox hides the first and last 200 m in exported images and displays city names only. It does not alter the saved ride or its in-app route.
- No extra Android or iOS runtime permission is needed for sharing a PNG from the app cache. The existing Android FileProvider and Internet permission are used. iOS uses the system share sheet; the user can choose Photos or another destination.
- The Filesystem plugin requires `ios/App/App/PrivacyInfo.xcprivacy`; this project includes the required file timestamp API declaration.

## Android
    npx cap open android
1. Wait for Gradle sync to finish.
2. On the phone, turn on Developer options and USB debugging, then plug it in.
3. Press Run.
APK to share: Build > Build App Bundle(s) / APK(s) > Build APK(s).

## iPhone
    npx cap open ios
1. Select the App target > Signing & Capabilities > choose your Team (your Apple ID).
2. If com.cykleng.app is taken, change the bundle identifier.
3. Plug in the iPhone, enable Developer Mode on it, press Run.

## After editing www/index.html
    npx cap sync

## Test
Start a ride, lock the phone, ride a few minutes, unlock and check the route has no gaps.

## Before publishing to a store
- Replace the OpenStreetMap tile URL in www/index.html with a map provider that allows app use (usually needs an API key).
- Write a privacy policy that explains location use.
- Bluetooth heart sensors are not supported in the native app yet; type bpm instead.
- Google Play needs a developer account (one-time fee); Apple App Store needs the Apple Developer Program (yearly fee).
