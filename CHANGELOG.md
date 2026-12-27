# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.0.0] - 04:28 CET 27-12-2026

### Added

- `armbat-android17.apk`: Armbat 0.2.2 without the method that stops every game on Android 17. It holds no game.
- `armbat-0.2.2-source.tar.gz`: the source of that Armbat, which is under the GPL-3.0. Its libraries are at
  [dynarmic](https://github.com/dima-xd/dynarmic/tree/0957e8b460febe592c9cdc2ed02cc9e93b2658f3),
  [boost](https://github.com/Vita3K/ext-boost/tree/ff5f55bd97a93b23d6e5cb6d192290fb49b3f002) and
  [tracy](https://github.com/wolfpld/tracy/tree/f2a4f2529e7e71844c9e434b877770a21ecf7587).
- `armbat-android17-patch` makes the same change in another Armbat APK, keeps the 16 KB alignment and signs the result with a key that it keeps.
- `juggernaut-install` checks the APK and the OBB of Juggernaut: Revenge of Sovering 2.4.3 by SHA-256 and copies both to the phone.
- POSIX `install` script.

[1.0.0]: https://github.com/MattFor/juggernaut-revenge-of-sovering/releases/tag/v1.0.0
