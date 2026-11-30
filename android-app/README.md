# Dar Maram Store — Android

The Android app opens the bundled Arabic RTL storefront from `app/src/main/assets/index.html` directly. The app shell and storefront page do not depend on the WordPress homepage to start.

**Current catalog state:** `catalog/products.csv` contains only its header row. Therefore the Android product grid is intentionally empty. The nine candidate images found in the WordPress media library are not yet mapped to verified MS supplier codes and must not be displayed as sale products. Only verified supplier rows and their original images may be imported. The catalog importer accepts a local image under `app/src/main/assets/products/` or an HTTPS image URL; it does not invent replacement images.

The app and website remain separate products. The app includes a link to the website:
https://darmaramstore.wordpress.com/

WhatsApp order messages open WhatsApp for store review and confirmation; sending a message is not an accepted order. Cart and favorites are stored locally on the device. There is no inventory, pricing, customer-account, or server-side checkout backend. The app has no splash/intro screen.

## Build

Requires JDK 17, Android SDK platform 35, and Gradle 8.9:

    cd android-app
    gradle assembleDebug

APK output: `app/build/outputs/apk/debug/app-debug.apk`.

GitHub Actions builds a debug APK on matching pushes, pull requests, and manual workflow dispatch. Download the APK from the workflow run's Artifacts section.

## Release

The review workflow can build a signed APK and AAB using repository Actions signing secrets. This does not publish a GitHub Release or submit the app to Google Play. A Play Store submission still requires Play Console access, store listing and policy declarations, and Google review. Do not commit signing credentials. A debug APK is not a Play Store release.
