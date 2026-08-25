# iOS-only fork

This branch keeps the upstream `google_mobile_ads` Dart API and iOS plugin,
but intentionally does not register an Android Flutter plugin.

Consequences for applications that use this branch:

- iOS continues to build and register `FLTGoogleMobileAdsPlugin`.
- Android does not compile or package this repository's Android plugin or the
  Google Mobile Ads Android SDK declared by it.
- Applications must never call the `google_mobile_ads` API on Android.

## Updating from upstream

For each upstream release:

1. Create a branch from the upstream release tag.
2. Remove the `android` entry under `flutter.plugin.platforms` in
   `packages/google_mobile_ads/pubspec.yaml`.
3. Verify an Android dependency report and APK/AAB do not contain Google Mobile
   Ads artifacts or classes.
4. Verify ads on iOS.
5. Tag the resulting commit as `ios-only-v<upstream version>`.
