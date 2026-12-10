# LastExtraction — Android updates

Public download-only repository for official signed Android APK updates of **LastExtraction**.

The game source code stays private in [LastExtraction](https://github.com/2013imamo5-ai/LastExtraction). This repository contains only release APK files and public update metadata.

## Updates

- Latest signed APK: [Releases / android-test](https://github.com/2013imamo5-ai/LastExtraction-Updates/releases/tag/android-test)
- Automatic version metadata: [latest-apk.json](latest-apk.json) (created by the release pipeline after its first successful publication).

The Android app checks the metadata, downloads the versioned APK via HTTPS and verifies both its SHA-256 digest and Android signing certificate before requesting Android to install it. Do not uninstall the existing app; updating over the top preserves the game data.

**Setup:** The private repository's GitHub Actions workflow publishes only the signed APK and the update manifest here using a narrowly-scoped GitHub Actions secret called `PUBLIC_UPDATES_TOKEN`. Never commit personal access tokens, private keys, game sources, or other secrets in this public repository.
