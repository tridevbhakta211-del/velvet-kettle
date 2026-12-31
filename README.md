# Velvet Kettle

Velvet Kettle is an Android cafe simulator game built with Flutter and Flame, rebranded from an MIT-licensed base project for offline-first gameplay and future Google Play Store release.

## Project Structure
- `flutter_client/` — Flutter + Flame client, Android config (`com.tridevbhakta.velvetkettle`), animations, audio, and tests.
- `.github/workflows/build-apk.yml` — GitHub Actions workflow to build the release Android APK in offline mode.
- `.github/workflows/ci.yml` — Repository CI checks.
- `LICENSE` — Original MIT license retained for attribution and commercial compliance.

## Building Offline APK (GitHub Actions)
1. Push changes to `main` (or trigger **Build Velvet Kettle APK** manually under **Actions**).
2. Wait for the workflow to complete.
3. Download the `velvet-kettle-apk` artifact and extract `app-release.apk`.

## Roadmap
- Expand levels, recipes, and upgrade/grinding loops.
- Add custom app icon, store screenshots, and release signing keys via GitHub Secrets (never commit `.jks` keystores).
- Integrate AdMob and in-app license attribution (`showLicensePage`).
