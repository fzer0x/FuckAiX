# Changelog

All notable changes to **FuckAiX** are documented in this file.

## [103-1.0.3] - 2026-12-17

### Fixed
- **WhatsApp Forward & Voice Call Crash (`ClassCastException` / `SIGABRT`, #1):** Made the shared 8-arg `ABProps` getter hook type-safe by letting WhatsApp resolve the original value first and only overriding when the runtime type matches (`Boolean` / `Number` / `String`), preventing `java.lang.Boolean cannot be cast to java.lang.Number` crashes in both Java (`ContactPickerFragmentKt`) and JNI (`VoiceServiceHandler`).
- **Misclassified `ABProps` IDs (#1):** Removed 5 `int` props (`38901`, `38902`, `6598`, `36124`, `6696`) from `DISABLED_BOOLEAN_PROPS`.
- **SharedPreferences AI Key Inversion (#1):** Stopped forcing `*_dismissed` and `*_seen` keys to `false` (now forced `true` so upsells remain dismissed) and preserved `*_rendered`, `*_accepted`, and `*_ftux_state` keys untouched.
- **Waffle / Accounts Center Activity Separation (#1):** Moved `waffle`, `foabridges`, `crossposting`, `oauthaccountlinking`, and `wearableupsell` activity/view guards under the `Accounts Center, Waffle & FoA Bridges` (`wa_block_waffle`) toggle, and explicitly exempted `WfacBanActivity` so account-restriction screens are never blocked.

### Changed
- Updated WhatsApp Xposed toggle descriptions in `MainActivity` to clearly document `@bot` chat blocking, Waffle/Accounts Center separation, and SharedPreferences dismissal/ToS handling.

## [1.0.2] - 2026-12-17

### Fixed
- **Android 14–16+ Bootloop Prevention (`SdkSandbox`):** Replaced `pm disable-user` on `com.android.sdksandbox` and `com.android.adservices.api` (which caused `PackageManagerService.getRequiredSdkSandboxPackageName()` to crash on reboot with `found 0: matches=[]`) with boot-safe AOSP `device_config` kill-switches (`adservices` & `sdk_sandbox`), `adservices_enabled=0`, `appops` background denial, and `am force-stop`.

### Added
- `BOOT_CRITICAL_PACKAGES` hard guard in `SystemAiController` preventing `pm disable-user` and `pm uninstall` on boot-required APEX packages (`com.android.sdksandbox`, `com.google.android.sdksandbox`, `com.android.adservices.api`, `com.google.android.adservices.api`).
- Automatic self-healing in `SystemAiController.inspectAll()` that re-enables any previously disabled boot-critical package before the next reboot.
- Additional `device_config put on_device_personalization global_kill_switch` hardening for On-Device Personalization.

## [1.0.1] - 2026-12-16

### Added
- Startup conflict detection for standalone `io.github.fzer0x.fuckmetax` with a one-tap uninstall dialog noting that FuckAiX already includes the complete FuckMetaX module.
- Additional individually toggleable system targets: **Google App (`googlequicksearchbox`)**, **Google Gemini (`bard`)**, **Google Speech Services (`tts`)**, **Google Feedback / Partner Setup / Wellbeing**, and **AOSPA FaceUnlock (`co.aospa.sense`)**.
- Custom adaptive **Cyber-Shield** launcher icon (including monochrome themed icon support).
- RSA-4096 release signing config (`keystore.properties` / env vars), `README.md`, and `CHANGELOG.md`.

### Fixed
- Changed immutable ML directory locks from `chmod 000` to `chmod 555 + chattr +i` to prevent `boost::filesystem::status: Permission denied` crashes in Instagram's native `INIT_RP_ML_MODEL_DOWNLOAD` coroutine while keeping writes 100% blocked.
- Switched native library blocking in `InstagramAiBlocker` and `TikTokPitayaBlocker` from `System.loadLibrary` to ART-safe `Runtime.loadLibrary0` to preserve `VMStack.getCallingClassLoader()`.
