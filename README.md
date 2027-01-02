# FuckAiX

**Modular System AI, Meta AI, TikTok Pitaya/ByteNN & Snapchat My AI Blocker for Android**

[![Version](https://img.shields.io/badge/version-1.1.1-00E5FF?style=flat-square)](CHANGELOG.md)
[![Android](https://img.shields.io/badge/Android-11%2B-3DDC84?style=flat-square&logo=android&logoColor=white)](https://developer.android.com)
[![libxposed](https://img.shields.io/badge/libxposed-API%20102-10B981?style=flat-square)](https://github.com/libxposed)
[![DexKit](https://img.shields.io/badge/DexKit-2.0.7-F59E0B?style=flat-square)](https://github.com/LuckyPray/DexKit)
[![Kotlin](https://img.shields.io/badge/Kotlin-2.2-7F52FF?style=flat-square&logo=kotlin&logoColor=white)](https://kotlinlang.org)
[![License](https://img.shields.io/badge/License-Closed%20Source-EF4444?style=flat-square)](#disclaimer--license)

*Jetpack Compose (Material 3) · Root (`su --mount-master`) · Split-APK DexKit 2.0 · Live `RemotePreferences` & `autoHotReload`*

---

## Overview

**FuckAiX** combines root-level system controls, immutable on-device ML model locks, and **`libxposed` API 102** runtime hooks into a single modular privacy shield for Android.

- **Zero Reboot Toggle Sync:** Xposed rules sync live to hooked processes via lock-free cached `RemotePreferences` (`OnSharedPreferenceChangeListener`) with `autoHotReload=true`.
- **Boot-Safe by Design:** Hardcoded safeguards prevent boot-critical APEX packages (`com.android.sdksandbox`, `com.android.adservices.api`) from ever being disabled or uninstalled on Android 14–16+.
- **Multi-User & Work Profile Ready:** Automatically discovers all active Android user profiles (`pm list users`) and uses `su --mount-master` to bypass Android 11+ per-app mount namespace isolation.
- **Stealth & Anti-Detection:** Neutral POSIX/ART exception messages, neutral cache/telemetry filenames, main-process UI hook guards, and split-APK-aware DexKit caching with cross-process `FileLock`.

---

## Supported Targets

### Root & System Layer

- **System AI & OEM Services**
  Google SafetyCore, AICore (Gemini Nano), System Intelligence, Assistant/Gemini, Speech/TTS, Key Verifier, AdServices/SDK Sandbox, On-Device Personalization, Federated Compute, Samsung Galaxy AI, Xiaomi HyperAI, AOSPA FaceUnlock.
  *Protection:* Per-target toggle/restore, boot-safe `device_config` kill-switches, **Balanced / Max Privacy / Meta-Only** presets.
- **Disk ML Locks (`chmod 555`/`444` + `chattr +i`)**
  Google App, GMS (`.tflite`), WhatsApp & W4B (`.json.de`, `ML_MODEL`), Instagram, Facebook, Messenger (`ODIN`), TikTok Global & Asia (`ByteNN`, `Pitaya`, `*.alog*`), Gboard ML, Chrome OptGuide.
  *Protection:* Immutable disk locks across all user profiles with clean UID/SELinux-safe restore.

### Xposed Layer (`libxposed` API 102)

- **WhatsApp & WhatsApp Business** (`com.whatsapp`, `com.whatsapp.w4b`)
  6-layer DexKit shield: 150+ ABProps, 6 gating classes, Falco/Voice Prewarmer, Waffle/FoA bridges, UI/FAB/Row guard, SharedPrefs blocker.
- **Instagram** (`com.instagram.android`)
  DexKit MobileConfig & Meta AI gating, ODIN/ExecuTorch disk & native shield, Tigon/Proxygen & OkHttp network shield, optional FBNS push blocker.
- **Facebook & Messenger** (`com.facebook.katana`, `com.facebook.orca`)
  Meta AI UI/activities, ODIN/ExecuTorch disk & native shield, Falco JNI logger & Tigon endpoints.
- **TikTok Global & Asia** (`com.zhiliaoapp.musically`, `com.ss.android.ugc.trill`)
  DexKit Pitaya & `PitayaExperiment` gating, ByteNN disk/native shield (`libbytebench` preserved), TTNet/Retrofit2/Cronet & OkHttp blocking.
- **Snapchat** (`com.snapchat.android`)
  My AI (`Merlin`) activities, UI labels/hints, OkHttp & HTTP endpoint blocking.

---

## Features

### 1. System AI & Telemetry Control (Root)

Every target displays its live status (`ACTIVE` / `BLOCKED` / `NOT INST.`) and supports one-tap toggle or restore.

#### Protection Presets & Recovery
- **Balanced:** Blocks telemetry, AdServices, SafetyCore, OEM AI, and on-device ML caches while keeping core Google Search/TTS functional.
- **Max Privacy:** Enables all System AI targets, disk locks, and Xposed rules (including FBNS push blocking).
- **Meta-Only:** Targets Meta AI & ODIN across WhatsApp, Instagram, Facebook, and Messenger without touching Google, TikTok, or Snapchat.
- **Restore All & Unlock Locks:** Confirmed one-tap recovery restoring all system targets and removing every `chattr +i` disk lock.

#### Google, OEM & Client-Side AI
- **Google System SafetyCore** (`com.google.android.safetycore`) — Disable or uninstall (`--user 0`).
- **Android AICore / Gemini Nano** (`com.google.android.aicore`)
- **Android System Intelligence & PCC** (`com.google.android.as`, `com.google.android.as.oss`)
- **Google Assistant / Gemini Interactor** — Unbinds `GsaVoiceInteractionService` & `NgaVoiceInteractionSessionService`.
- **Google App & Gemini App** (`com.google.android.googlequicksearchbox`, `com.google.android.apps.bard`)
- **Google Speech Services & Voice IME** (`com.google.android.tts`)
- **Google Key Verifier / Contact Keys** (`com.google.android.verifier`, `com.google.android.contactkeys`)
- **Google Feedback, Partner Setup & Wellbeing** (`feedback`, `partnersetup`, `wellbeing`)
- **Samsung Galaxy AI & Smart Suggestions** / **Xiaomi HyperAI & Content Extension**

#### Android System ML & Ad Profiling (APEX)
- **Android AdServices & SDK Sandbox** — Boot-safe `device_config` kill-switches, `adservices_enabled=0`, `appops` background deny.
- **On-Device Personalization** (`com.android.ondevicepersonalization.services`, `device_config` + global setting).
- **Federated Compute Services** (`com.android.federatedcompute.services`) & **AOSPA FaceUnlock** (`co.aospa.sense`).

#### Immutable On-Device ML Model Locks
- **Google App & GMS:** 0-byte immutable `.tflite` locks.
- **WhatsApp & W4B:** `ML_MODEL`, Meta AI cache, and `.json.de` locks.
- **Instagram, Facebook & Messenger:** `app_odin_models_data` & `app_models_data`.
- **TikTok Global & Asia:** `bytebench`, `keva/repo/pitaya_keva`, plus recursive `*pitaya*` and `*.alog*` log cleanup.
- **Gboard ML Models:** `expressive_concepts`, `tflite`, `neural_rescoring` (dictionaries preserved).
- **Chrome Optimization Guide ML:** `optimization_guide_model_store` & `OptGuideOnDeviceModel`.

---

### 2. Xposed Hooks (`libxposed` API 102)

#### Live Hook Telemetry & Shared Engine
- **Live Hook Telemetry Card:** Displays real-time per-app blocked event counts and category breakdowns (`abprops`, `gating`, `falco`, `tigon_net`, `odin_disk`, `pitaya_engine`, `ttnet_net`, `myai_net`, etc.) in the **Xposed 102** tab with automatic refresh on tab switch and resume. Uses multi-process isolated snapshots, random per-invocation UUID delimiters, and root-verified package attribution.
- **CommonShields & DexKitCacheStore:** Unified disk (`FileOutputStream`, `RandomAccessFile`, `FileChannel.open`, `File.mkdirs`), ART-safe native (`Runtime.loadLibrary0` throwing `UnsatisfiedLinkError`), and network (`URLConnection`, all `OkHttp` `url(...)` overloads, Tigon/Proxygen, TTNet/Retrofit2/Cronet) shields. Split-APK-aware DexKit 2.0 caching with cross-process `FileLock`, atomic `.tmp` writes, and main-process-only cold scans.

#### WhatsApp & WhatsApp Business (`com.whatsapp`, `com.whatsapp.w4b`)
1. **Meta AI ABProps (DexKit · 150+ Flags):** Signature-matched evaluators on dynamically resolved ABProps class (`X.00D`).
2. **Meta AI Master & FAB Gating (DexKit):** Forces `false` across all 6 resolved Meta AI gating classes.
3. **Meta Falco, Analytics & Voice Prewarmer:** Silences `WAFalcoLoggerImpl`, `FFSingletonJNILogger`, `FalcoProxyLogger`, `WAAnalyticsContext`, `MetaAiVoicePrewarmer`, and `WaffleDailyLogger`.
4. **Accounts Center, Waffle & FoA Bridges:** Blocks `WaAccountsCenterService`, `QuickSendsContactsProvider`, `WaffleFoaPeopleManager`, `CanonicalWaffleAuth`, Waffle/OAuth/Crossposting screens & Meta AI Widgets (keeps `WfacBanActivity` accessible).
5. **UI, Meta AI FAB & Chat Row Guard:** Closes Meta AI & `@bot` chat activities, hides `fab_second`, and collapses existing Meta AI conversation rows.
6. **SharedPreferences AI Key Blocker:** Forces AI feature flags to `false` while keeping `*_dismissed`/`*_seen` `true` and preserving `*_rendered`, `*_accepted`, and `*_ftux_state`.
- *Startup Conflict Check:* Detects standalone `io.github.fzer0x.fuckmetax` and offers one-tap uninstallation.

#### Instagram (`com.instagram.android`)
- **MobileConfig & Meta AI Gating (DexKit):** Concrete `MobileConfigUnsafeContext` & Meta AI gating resolution.
- **Meta AI UI, Prompts & Activities:** Blocks GenAI/AI Studio/Imagine launches, hides tooltips/buttons, neutralizes search hints.
- **Meta ODIN & On-Device ML:** Blocks `app_odin_models_data`/`app_models_data` writes, `ModelLoader` calls, and ExecuTorch/ODIN native libs.
- **Meta AI & ODIN Network:** Intercepts Meta Tigon/Proxygen, `OkHttp`, and `URL` endpoints.
- **Meta FBNS Push (Optional):** Blocks `InappFbnsService`.

#### Facebook & Messenger (`com.facebook.katana`, `com.facebook.orca`)
- Meta AI UI/activities, ODIN/ExecuTorch disk/native/loader shield, Falco JNI logger & Tigon endpoint blocking.

#### TikTok Global & Asia (`com.zhiliaoapp.musically`, `com.ss.android.ugc.trill`)
- **Pitaya Engine & Experiments (DexKit):** `PitayaCoreFactory`, `CoreDefaultImpl`, `PitayaProxy`, `CepEngineManager`, `PitayaExperiment`, and `libPitaya`.
- **ByteNN Models:** Blocks `*.bytenn`, `pitaya_keva`, and `libbytenn` (preserving `libbytebench` for stability).
- **Pitaya Telemetry:** Blocks `pitaya.alog` writes and ByteDance TTNet/Retrofit2/Cronet/OkHttp `/pitaya/` & `/client_ai/` endpoints.

#### Snapchat (`com.snapchat.android`)
- Blocks My AI (`Merlin`) activities, UI labels/hints, and `/myai` / `/merlin` endpoints.

---

### 3. Live Device Audit & Anonymized Export

On-demand forensic scanner in the **Audit** tab:

- **Active AI/ML & Target Processes**
- **GMS Phenotype / DeviceConfig Drift:** Detects when Play Services resets AdServices, SDK Sandbox, or On-Device Personalization kill-switches.
- **Local ML Model Scans:** Checks ODIN, Pitaya/ByteNN, and WhatsApp/W4B residues across all user profiles.
- **Immutable Lock Integrity (`chattr +i`):** Verifies active locks and detects orphaned lock directories from uninstalled apps.
- **Preinstalled Meta System Services:** Detects `com.facebook.system`, `appmanager`, `services`, and `com.meta.*` stubs.
- **One-Tap Anonymized Report Export:** Exports **Markdown** or **JSON** via Android share sheet with automatic redaction of user IDs (`/data/user/<uid>/`), JIDs, emails, phone numbers, and UUIDs.

---

## Requirements

- **Android 11+ (API 30+)** *(tested up to Android 16)*
- **Root:** Magisk, KernelSU, or APatch (with `--mount-master` support)
- **Xposed Framework:** LSPosed or Vector supporting **`libxposed` API 102**

---

## Installation & Setup

1. Download and install the latest release APK from the [Releases](../../releases) page.
2. Open your Xposed Manager (**LSPosed / Vector**), enable **FuckAiX**, and verify the target apps are checked in the module scope (static scope pre-selects supported apps).
3. Launch **FuckAiX** and grant **Superuser (Root)** permission when prompted.
4. *(Optional)* In the **System** tab, pick a preset (**Balanced**, **Max Privacy**, or **Meta-Only**) or toggle individual targets.
5. Force-stop hooked apps once (using the **Force-Stop** buttons in the **Xposed 102** tab) so DexKit and runtime hooks initialize cleanly.

> **Note — Upgrading from standalone FuckMetaX:** FuckAiX includes the complete FuckMetaX WhatsApp module. If `io.github.fzer0x.fuckmetax` is still installed, FuckAiX automatically detects it on startup and offers one-tap uninstallation to prevent duplicate hooks.

---

## Safety & Troubleshooting

> **Warning — Before uninstalling a locked app (WhatsApp, Instagram, TikTok, etc.):** Open the **Audit** tab and tap **Unlock All Model Locks (`chattr -i`)** first. Immutable directories inside `/data/user/<uid>/<pkg>` can otherwise prevent Android's `installd` from cleanly removing or reinstalling the package.

> **Important — Android 14–16+ Bootloop Protection:** Never manually run `pm disable` on `com.android.sdksandbox` or `com.android.adservices.api`. FuckAiX uses boot-safe `device_config` kill-switches instead and automatically re-enables any previously disabled boot-critical APEX package during status refresh.

---

## Changelog

See [CHANGELOG.md](CHANGELOG.md) for the full version history and release notes.

---

## Disclaimer & License

**All Rights Reserved (Closed Source).**  
FuckAiX is provided as prebuilt binary releases for **personal privacy, device ownership, and security research**. Redistribution, reverse engineering, or commercial use without explicit permission is prohibited. Use at your own risk; modifying system packages and runtime behavior requires root/Xposed privileges.
