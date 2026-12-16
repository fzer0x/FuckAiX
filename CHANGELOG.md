# Changelog

All notable changes to **FuckAiX** are documented in this file.

## [1.0.1] - 2026-12-16

### Added
- Startup conflict detection for standalone `io.github.fzer0x.fuckmetax` with a one-tap uninstall dialog noting that FuckAiX already includes the complete FuckMetaX module.
- Additional individually toggleable system targets: **Google App (`googlequicksearchbox`)**, **Google Gemini (`bard`)**, **Google Speech Services (`tts`)**, **Google Feedback / Partner Setup / Wellbeing**, and **AOSPA FaceUnlock (`co.aospa.sense`)**.
- Custom adaptive **Cyber-Shield** launcher icon (including monochrome themed icon support).
- RSA-4096 release signing config (`keystore.properties` / env vars), `README.md`, and `CHANGELOG.md`.

### Fixed
- Changed immutable ML directory locks from `chmod 000` to `chmod 555 + chattr +i` to prevent `boost::filesystem::status: Permission denied` crashes in Instagram's native `INIT_RP_ML_MODEL_DOWNLOAD` coroutine while keeping writes 100% blocked.
- Switched native library blocking in `InstagramAiBlocker` and `TikTokPitayaBlocker` from `System.loadLibrary` to ART-safe `Runtime.loadLibrary0` to preserve `VMStack.getCallingClassLoader()`.