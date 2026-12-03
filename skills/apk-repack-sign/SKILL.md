---
name: apk-repack-sign
description: Use when an Android APK needs a translation or a small change - decode, edit, rebuild, sign, install. Includes the hard boundary that this is only ever for offline single-player apps on his own phone.
announce: I'm using the APK repack skill on this.
---

# APK repack and sign

**Announce it:** "I'm using the APK repack skill on this."

## The boundary, before anything else

Repacking is allowed **only** for offline, single-player apps, installed on his own phone.

Never for: online or server-connected apps, multiplayer, paid apps, or licensed content. Modifying those breaks the terms the developer set and can cost him the account or the device. If the app is online or paid, stop and say so. "It's only a translation" is not an exception.

Also: a re-signed APK is a different app to the store. It cannot update the original, and the original must stay untouched on disk.

## Check what you were given

    unzip -l app.apk | head -20

If you see `split_config.*.apk`, it is an **app bundle**: base plus splits, and it cannot be repacked as one APK. Stop and explain.

## The cycle

    apktool d app.apk -o out
    # strings: out/res/values/strings.xml
    # Arabic: copy to out/res/values-ar/strings.xml and replace the values
    apktool b out -o patched-unsigned.apk
    zipalign -f -p 4 patched-unsigned.apk patched-aligned.apk
    apksigner sign --ks my.keystore --out patched.apk patched-aligned.apk
    adb install -r patched.apk

Tools and their licenses (verified from the repos):

- `iBotPeaches/Apktool` (Apache-2.0) - decode and rebuild resources and `resources.arsc`.
- `REAndroid/APKEditor` (Apache-2.0) - merge/split and decompile without aapt.
- `patrickfav/uber-apk-signer` (Apache-2.0) - zipalign plus v1/v2/v3 signing in one jar.
- `ax/apk.sh` (GPL-3) - wraps decode, rebuild, patch and sign.

## Gotchas

- `unzip` and re-zip breaks the signature and usually `resources.arsc`. Use apktool.
- `zipalign` must come **before** `apksigner`, or verification fails on install.
- A debug keystore is fine for a test install; write down which key signed what.
- `adb install -r` fails with `INSTALL_FAILED_UPDATE_INCOMPATIBLE` when the original is signed with another key: uninstall the original first, and tell him that is what you are doing.
- If the app needs Google Play services to open, a repack may still run but sign-in will not.

## Done looks like

`adb install` succeeds, the app opens on the device or emulator, the Arabic shows on a screenshot, and the original APK is still there, unmodified.
