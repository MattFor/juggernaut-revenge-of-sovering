# Details

Juggernaut: Revenge of Sovering (`ru.mail.games.juggernaut`, Mail.Ru Games) is a 32-bit `armeabi-v7a` Unity 4.5.5f1 Mono game. Modern 64-bit-only phones cannot run it directly.

## Why Armbat instead of a Unity 6 rebuild

- The OBB contains 735+ Unity 4.5.5f1 `.unity3d` AssetBundles that newer Unity versions cannot load.
- The game relies on `Assembly-UnityScript.dll` (removed in modern Unity) and precompiled 2014 `protobuf-net` serializers.
- [dima-xd/armbat](https://github.com/dima-xd/armbat) runs the unmodified 32-bit APK and OBB with a Dynarmic A32-to-ARM64 JIT, spoofs `getPackageName()` and `versionCode`, maps `/sdcard/armbat/android/obb/<pkg>/`, supplies `org.apache.http.legacy`, and guards legacy `PendingIntent` and implicit `startService` calls in `JuggerActivity.registerForC2DM()`.

## Android 17 `LinkageError` fix

On Android 17 (API 37), `android.content.ContextWrapper.getDisplayNoVerify()` became `final`. Armbat builds that define `GuestLauncher$GuestContext.getDisplayNoVerify()` crash before starting a guest.

`armbat-android17-patch` decodes DEX only (`apktool d -r`), strips that unused method from `GuestLauncher$GuestContext.smali`, swaps only `classes*.dex` back into the original APK so native libraries stay intact, runs `zipalign -P 16 4`, and signs with a persistent key.

Each release has `armbat-android17.apk`, Armbat 0.2.2 with this patch, and `armbat-0.2.2-source.tar.gz`, the source of that Armbat. The source archive does not hold its three libraries: [dynarmic](https://github.com/dima-xd/dynarmic/tree/0957e8b460febe592c9cdc2ed02cc9e93b2658f3), [boost](https://github.com/Vita3K/ext-boost/tree/ff5f55bd97a93b23d6e5cb6d192290fb49b3f002) and [tracy](https://github.com/wolfpld/tracy/tree/f2a4f2529e7e71844c9e434b877770a21ecf7587). Armbat is under the GPL-3.0. The release APK and a self-patched APK have different signatures, so Android does not install one over the other.

## Offline check and expected files

When `/sdcard/armbat/android/obb/ru.mail.games.juggernaut/main.24304.ru.mail.games.juggernaut.obb` exists, `LauncherActivity` skips Google Play Licensing and launches `JuggerActivity` directly. `ServerData.LoadDataLoc` loads local configs first and ignores remote server timeouts.

| File                                      | Size              | SHA-256                                                            |
|-------------------------------------------|-------------------|--------------------------------------------------------------------|
| `ru.mail.games.juggernaut-2.4.3.apk`      | 12,223,128 bytes  | `88ee49ceabc6b160ee37b56b75e2f467ae2e5afb68a7718fae436f28827ff587` |
| `main.24304.ru.mail.games.juggernaut.obb` | 373,812,240 bytes | `447d5f6ca782b91457f5acd5f51f00274a2a60a07de59cf58698df2cd320e44e` |

Variant `24304` uses Adreno ATC textures (`GL_AMD_compressed_ATC_texture`).
