<div align="center">

# DK-ZaloXposed
### DUY KHÁNH MOD

</div>

A community customization based on [ZaloXposed](https://github.com/ElectroHeavenVN/ZaloXposed) by ElectroHeavenVN. This Xposed module provides functionality and enhancements for [Zalo](https://play.google.com/store/apps/details?id=com.zing.zalo).

> [!NOTE]
> This fork changes the app label, splash branding and documentation. The original in-Zalo settings entry and upstream functionality retain their original names.

> [!WARNING]
> Using this module may **violate [Zalo's Terms of Service](https://zalo.vn/dieukhoan/).** Use at your own risk. The authors are not responsible for account restrictions or other consequences.

## Download
Only install an APK from the [DK-ZaloXposed Releases](../../releases) after a successful build. Do not substitute an upstream release APK.

## Features
Most upstream features can be toggled from the **ZaloXposed** entry in the **Me** tab. Some features require an app restart to take effect.

Upstream features include:
- **Anti-Recall and Anti-Delete:** Prevents messages from being recalled or deleted.
- **Disable tracking, logging and analytics:** Blocks Zalo's tracking, logging, and analytics attempts.
- **Hide ads:** Removes various advertisements and promotional content from the app.
- **Hide typing indicators and "Seen" status:** Blocks sending typing and read receipts.
- **Restore hidden features:** Brings back removed features like profile music and Google Drive backup.
- **UI/UX enhancements:** Custom backgrounds, extended menus, Mini Chat, and more.
- **Unlock premium features:** Unlocks certain premium features without payment.

## How to use
1. Make sure your Android device is rooted (permanent or temporary root).
2. Install an Xposed framework, preferably [Vector](https://github.com/JingMatrix/Vector).
3. Install the module APK and enable it with the scope set to **Zalo** (`com.zing.zalo`).
4. Force-stop and reopen Zalo.
5. Find the **ZaloXposed** entry in the **Me** tab.
6. Configure settings as desired. Some changes require selecting **Restart app** at the bottom of the settings page.

## License and credits
This project is distributed under the **AGPL-3.0** license. Preserve upstream notices and attribution. Original source: [ElectroHeavenVN/ZaloXposed](https://github.com/ElectroHeavenVN/ZaloXposed).

- [libxposed API](https://github.com/libxposed/api) — modern Xposed API.
- [DexKit](https://github.com/luckypray/DexKit) — runtime dex querying.
- [smali/dexlib2](https://github.com/google/smali) — dex disassembly.
- [NPatch](https://github.com/7723mod/NPatch) — Rootless Xposed framework powered by Vector core.

## Build note
The upstream workflows download native libraries from the private `ElectroHeavenVN/ZaloXposedNative` repository and require access and signing secrets. Availability of those secrets in this fork has not been verified, so a successful APK build cannot yet be guaranteed.
