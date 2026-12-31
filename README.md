# Juggernaut Revenge of Sovering

[![CI](https://github.com/MattFor/juggernaut-revenge-of-sovering/actions/workflows/ci.yml/badge.svg)](https://github.com/MattFor/juggernaut-revenge-of-sovering/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
![|](https://img.shields.io/badge/-6e7681?style=flat)
[![Discord](https://img.shields.io/badge/Discord-5865F2?logo=discord&logoColor=white)](https://discord.gg/T2yNra8A9x)
[![Ko-fi](https://img.shields.io/badge/Ko--fi-FF5E5B?logo=kofi&logoColor=white)](https://ko-fi.com/mattfor)

Tools to run Juggernaut: Revenge of Sovering on 64-bit-only Android phones through Armbat, including an Android 17 fix.

![The game's own loading picture and a frame of its intro, above the Armbat patch at work: it removes the one method that stops games on Android 17](docs/images/showcase.png)

## Features

- Fix Armbat on Android 17 (API 37). `armbat-android17-patch` removes `GuestContext.getDisplayNoVerify()`, which overrides a newly final method in `ContextWrapper` and triggers `LinkageError` on launch.
- Keep native libraries uncompressed and 16 KB page-aligned when repacking Armbat.
- Verify the player's own developer-signed v2.4.3 APK and Adreno ATC OBB by SHA-256 and push both into `/sdcard/armbat/` with `juggernaut-install`.
- Run offline. When the matching OBB is present, the game skips Play Licensing and loads local configs directly.
- The repository holds no game files.

## Requirements

- Linux with `adb`
- To patch Armbat: Python 3, Java (`keytool`), `apktool`, Android build-tools (`zipalign`, `apksigner`) and an APK of [dima-xd/armbat](https://github.com/dima-xd/armbat) (GPLv3)
- The player's own copy of `ru.mail.games.juggernaut` v2.4.3 (`24304`) and its matching `main.24304.ru.mail.games.juggernaut.obb`

## Install

```sh
git clone https://github.com/MattFor/juggernaut-revenge-of-sovering
cd juggernaut-revenge-of-sovering
./install
```

`./install` links `armbat-android17-patch` and `juggernaut-install` into `~/.local/bin`. Keep the clone: the links point into it.

Then download [armbat-android17.apk](https://github.com/MattFor/juggernaut-revenge-of-sovering/releases/latest/download/armbat-android17.apk), the patched Armbat. Remove the official Armbat first, because the signatures differ. Its removal can delete the saves of the games inside it, so back them up before.

## Usage

```sh
adb install -r --user 0 armbat-android17.apk
juggernaut-install ru.mail.games.juggernaut-2.4.3.apk main.24304.ru.mail.games.juggernaut.obb
```

To patch a newer Armbat, run `armbat-android17-patch armbat-latest.apk armbat-android17.apk` before `adb install`.

Open Armbat on the phone, grant All files access, and tap Juggernaut. [docs/details.md](docs/details.md) explains the engine layout, why Armbat beats a Unity 6 rebuild here, and the Android 17 fix.

## Removal

```sh
./install --remove
```

This removes the links. The signing key stays in `~/.local/share/juggernaut-revenge-of-sovering-tools`.

## License

MIT, see [LICENSE](LICENSE). By [MattFor](https://github.com/MattFor).
