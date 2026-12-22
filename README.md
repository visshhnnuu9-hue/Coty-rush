# City Rush — Android project (starter release)

## Included
- Original portrait arcade traffic-dodging game.
- Coin collection and persistent best score / coin wallet.
- Vehicle garage with unlockable rides.
- Upgrade shop: Engine (score growth), Handling (forgiving collision radius), Coin Magnet (extra coins).
- Local browser storage for progress.
- Offline PWA manifest and service worker.
- Android Studio WebView wrapper project.

## Build an Android APK / AAB
1. Install Android Studio (free) and its Android SDK.
2. Open this `city_rush_android` folder in Android Studio.
3. Let Gradle sync. If Android Studio requests a compatible JDK, use its bundled JDK 17.
4. Choose Build > Build Bundle(s) / APK(s) > Build APK(s) for a test APK.
5. For Play Store, use Build > Generate Signed Bundle / APK and create your own upload key. Keep that key safe.
6. Complete Play Console account registration, testing requirements, store listing, content rating, Data safety and app access declarations before submission.

This source package is not itself a signed APK or Play Store approval.

## Ads
Ads are intentionally not active. The game has a labeled reserved ad-space placeholder only. To add real ads later, create an AdMob account and app/ad units, then integrate the official Google Mobile Ads SDK into the Android project. Use test ad IDs while developing, disclose ad/data practices accurately, and avoid disruptive placements. Do not paste production IDs into a public source repository.

## Notes
- No paid assets, SDKs, accounts, or external services are required to run the game locally.
- This starter uses Android's built-in WebView. A production release should be tested on multiple Android devices and reviewed for performance, privacy, accessibility, and Play policy compliance.
- Game progress is stored locally on the device; uninstalling the app or clearing app data may erase it.
- No guarantee of Play Store approval, downloads, or ad revenue.
