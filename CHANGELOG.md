# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added

- `armbat-android17.apk`: Armbat 0.2.2 without the method that stops every game on Android 17. It holds no game.
- `armbat-android17-patch` makes the same change in another Armbat APK, keeps the 16 KB alignment and signs the result with a key that it keeps.
- `juggernaut-install` checks the APK and the OBB of Juggernaut: Revenge of Sovering 2.4.3 by SHA-256 and copies both to the phone.
- POSIX `install` script.
