# Changelog

All notable changes to **FuckAiX** are documented in this file.

## [111-1.1.1] - 2027-01-02

### Fixed
- **TikTok Pitaya & ALog Disk Cleanup (`SystemAiController`):** Updated `tiktok_pitaya_cache` blocking to use recursive removal (`rm -rf`) and also purge `*.alog*` log files alongside `*pitaya*` logs/subdirectories in `files/logs/` for both **TikTok Global (`com.zhiliaoapp.musically`)** and **TikTok Asia (`com.ss.android.ugc.trill`)** across all Android user profiles.

## [110-1.1.0] - 2026-12-26

### Added
- **DexKit 2.0 for Instagram & TikTok:** Added cached DexKit target resolvers (`InstagramTargetResolver` & `TikTokTargetResolver`) to dynamically resolve obfuscated Instagram MobileConfig/ODIN/Meta AI gating classes and TikTok Pitaya/Client-AI classes, plus a dedicated **Instagram MobileConfig & Gating (DexKit)** toggle.
- **Live Hook Telemetry in UI:** Added lock-free, throttled hit counters across all Xposed blockers and a **Live Hook Telemetry** card in the Xposed tab displaying per-app blocked event counts and category breakdowns (`abprops`, `falco`, `tigon_net`, `pitaya_engine`, `myai_net`, etc.).
- **Anonymized Audit Export:** Added one-tap **Export Markdown** and **Export JSON** actions in the Audit tab (via Android share sheet) with automatic redaction of Android user IDs (`/data/user/<uid>/`) and JIDs.
- **Protection Presets & Restore All Safety:** Added **Balanced**, **Max Privacy**, and **Meta-Only** presets in the System tab, along with a confirmed **Restore All & Unlock Locks** safety action and an **Unlock All Model Locks (`chattr -i`)** button in the Audit tab.
- **New Xposed Targets (Facebook, Messenger & Snapchat):** Added `MetaAppAiBlocker` for **Facebook (`com.facebook.katana`)** and **Messenger (`com.facebook.orca`)** (Meta AI UI, ODIN ML, Falco & Tigon) and `SnapchatMyAiBlocker` for **Snapchat (`com.snapchat.android`)** (My AI / Merlin UI, activities & endpoints).
- **New System & Disk ML Targets:** Added **Samsung Galaxy AI & Smart Suggestions**, **Xiaomi HyperAI & Content Extension**, **Facebook & Messenger ODIN Models (Disk)**, **Gboard On-Device ML Models (Disk)**, and **Chrome Optimization Guide ML (Disk)**.
- **Security & Privacy Audits:** Added **GMS Phenotype / DeviceConfig Drift** detection and **Immutable Lock Integrity (`chattr +i`)** orphan detection to the Live Device Audit.
- **Multi-User & App Variant Coverage:** Expanded disk locks, package controls, and live audits across all active Android user/work profiles (`pm list users`) as well as **WhatsApp Business (`com.whatsapp.w4b`)** and **TikTok Asia (`com.ss.android.ugc.trill`)**.

### Security & Hardening
- **Network & Disk Shield Hardening:** Extended Instagram and TikTok network blocking to **Meta Tigon/Proxygen** (`TigonRequestBuilder`), **ByteDance TTNet / Retrofit2 / Cronet** (`Request`, `RequestBuilder`, `SsCronetHttpClient`), and all `okhttp3.Request.Builder.url(...)` overloads (`String`, `URL`, `HttpUrl`), plus `RandomAccessFile` and `FileChannel.open` disk write hooks.
- **Immutable File Locks for `.tflite` / `.json.de` Models:** Blocking GMS `.tflite` and WhatsApp `.json.de` model files now replaces them with 0-byte immutable files (`chmod 444` + `chattr +i`) instead of only deleting them, preventing immediate re-downloads by Play Services (with clean restore support).
- **ART-Safe Native Library Blocking:** Unified `Runtime.loadLibrary0` hooks across Instagram, Facebook/Messenger, and TikTok to throw `UnsatisfiedLinkError` rather than returning `null`, preventing undefined JNI state.
- **TikTok `PitayaExperiment` Gating:** Added boolean experiment-flag hooks for DexKit-resolved `PitayaExperiment` classes so client-AI experiments stay disabled.
- **Shell & Backup Hardening:** Added `ShellSanitizer` for strict package-name validation, path traversal checks, and POSIX shell quoting across root commands; disabled cloud backups and device transfers (`allowBackup="false"`, `fullBackupContent="false"`, and deny-all `data_extraction_rules.xml`).
- **Stealth & Anti-Detection Hardening:** Replaced module-identifying exception messages and loopback URLs across all Xposed blockers with neutral POSIX/ART error messages and `https://127.0.0.1/`; switched on-device telemetry and DexKit cache files to neutral filenames (`.sys_metrics*.dat`, `.dex_idx_*.dat`) without identifying headers.
- **Telemetry Spoofing & Audit Export Hardening:** Hardened `HookTelemetryReader` with per-invocation random UUID delimiters and root-verified package attribution (preventing cross-package telemetry spoofing); extended `AuditReportExporter` redaction to emails, international phone numbers, and UUIDs with RFC 8259 control-character JSON escaping.
- **Hot-Path Caching, Common Shields & Split-APK DexKit:** Added lock-free `RemotePreferences` caching (`OnSharedPreferenceChangeListener` with hot-reload listener cleanup and preserved hit counters), consolidated disk/native/network hooks into `CommonShields` with main-process UI hook guards, and unified DexKit resolvers under `DexKitCacheStore` with split-APK fingerprinting, cross-process `FileLock`, and atomic cache writes.

### Fixed
- **Android 11+ App Mount Namespace Isolation (`RootShell`):** Switched `RootShell` to probe and use `su --mount-master -c` (Magisk, KernelSU, APatch) with automatic fallback to `su -c`, fixing `0 blocked event(s) across 0 hooked app(s)` in Live Hook Telemetry and ensuring cross-app `/data/user/<uid>/<pkg>` model locks and audits always see the global mount namespace.
- **Live Hook Telemetry Auto-Refresh & Legacy Cleanup:** Added automatic silent refresh when switching to the **Xposed 102** tab or resuming the app, switched telemetry readers to `printf '%s\n'` without double-counting legacy `fuckaix_telemetry*.properties`, and auto-cleaned legacy cache files on flush.
- **Instagram DexKit MobileConfig & Gating Resolution:** Fixed `InstagramTargetResolver` (cache schema v2) so it resolves concrete implementations of `MobileConfigUnsafeContext` instead of falling back to the abstract interface and filters out enums (such as `quickpromotion.intf.Trigger`) when resolving Meta AI gating classes.
- **Multi-Process Telemetry Isolation:** Isolated hook telemetry snapshots per process (`fuckaix_telemetry_<suffix>.properties`) and merged them in `HookTelemetryReader` so secondary processes (e.g., `com.instagram.android:fbns`) no longer overwrite main-process hit counters; added missing `recordHit` calls across WhatsApp, Instagram, and TikTok blockers.
- **Immutable Lock Integrity Audit (`DeviceAiScanner`):** Replaced slow full-directory `find -maxdepth 4` scanning with direct checks against all configured model paths, fixing false `0 lock markers` results and properly detecting depth-5 locks (`keva/repo/pitaya_keva`) as well as 0-byte immutable `.tflite`/`.json.de` file locks.
- **Immutable Lock Restore Permissions:** Restoring a locked model directory now removes the `root:root`-owned lock directory (`chattr -i` + `rm -rf`) instead of leaving an unwritable `0700` root directory behind, and locks are only created when the owning app's data directory exists for that user profile.
- **On-Device Personalization Status Inspection:** System status checks for `ondevice_personalization` now verify both `device_config` kill-switches and global settings in addition to package state.

## [103-1.0.3] - 2026-12-17

### Fixed
- **WhatsApp Forward & Voice Call Crashes (#1):** Fixed a type mismatch in the WhatsApp feature-flag blocker that caused crashes when forwarding messages or starting voice calls.
- **WhatsApp AI Upsells & Preferences (#1):** Fixed preference handling so dismissed AI upsell prompts stay dismissed and existing consent/onboarding states are preserved.
- **Account Restriction Screens (#1):** Ensured WhatsApp account-restriction and appeal screens are never blocked.
- **App Versioning:** Fixed APK version metadata (`103` / `1.0.3`) so updates install cleanly over previous releases.

### Changed
- **Accounts Center & Cross-App Separation (#1):** Moved Meta Accounts Center, crossposting, OAuth linking, and wearable upsell screen blocking under the dedicated **Accounts Center, Waffle & FoA Bridges** toggle instead of the general UI blocker.
- Clarified WhatsApp toggle descriptions in the app UI (including `@bot` chat blocking and preference behavior).

## [102-1.0.2] - 2026-12-17

### Fixed
- **Android 14–16+ Bootloop Prevention:** Switched AdServices and SDK Sandbox blocking to a boot-safe approach so system components required during boot are never disabled.

### Added
- Built-in safeguard preventing boot-critical system packages from being disabled or uninstalled.
- Automatic recovery on status refresh that re-enables previously disabled boot-critical packages before the next reboot.
- Additional kill-switch hardening for Android On-Device Personalization.

## [101-1.0.1] - 2026-12-16

### Added
- Automatic conflict detection for standalone **FuckMetaX** installations with a one-tap uninstall option.
- Additional individually toggleable system targets: **Google App**, **Google Gemini**, **Google Speech Services**, **Google Feedback / Partner Setup / Wellbeing**, and **AOSPA FaceUnlock**.
- Custom adaptive **Cyber-Shield** app icon with monochrome themed icon support.

### Fixed
- Resolved crashes in Instagram during background ML model initialization while keeping on-device model directories write-protected.
- Improved stability of native library blocking in Instagram and TikTok across modern Android runtimes.
