# Building and Releases

## Build from source (Windows)

```bat
cd Campus-Connect
flutter pub get
flutter run            :: on a physical phone (BLE needs real hardware)
```

Notes:

- `android/gradlew` is self-bootstrapping (downloads Gradle 8.14 once); the binary wrapper jar is intentionally not committed.
- `minSdk` is 24 (required by the BLE plugin).
- Emulators can't do BLE — use physical devices.
- Run `flutter analyze` locally before pushing.

## CI

Every push to `main` runs the **Build APK** workflow (`.github/workflows/build-apk.yml`): `flutter build apk --release`, then publishes the APK to the rolling `latest` release. Check the [Actions tab](https://github.com/SUJITHCHALLA12/Campus-Connect/actions) for build status.

## Release signing

CI signs every build with the **same release keystore**, restored from the GitHub Actions secrets `KEYSTORE_BASE64` / `KEYSTORE_PASSWORD` / `KEY_ALIAS` / `KEY_PASSWORD`. Local builds fall back to the debug key.

**Never commit the keystore or `key.properties`.** The workflow writes `key.properties` to `android/key.properties` at build time because `android/app/build.gradle.kts` reads `rootProject.file("key.properties")` and its Gradle root is `android/` — writing it to the repo root silently falls back to debug signing.

Because all releases share one signature, updates install over the old app and keep chats. The one exception: the first stably-signed build had a different signature from the old debug-signed ones, so it needed one uninstall + reinstall (which wipes chats once). Every build after that updates in place.

## Releasing a new version

1. Bump `version` in `pubspec.yaml` and `version.json` (the in-app update check reads `version.json`).
2. Push to `main` — CI builds and publishes the APK to the `latest` release automatically.
3. Verify the release carries the fresh APK (check upload time / SHA-256 on the Releases page).