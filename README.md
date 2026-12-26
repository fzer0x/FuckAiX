<div align="center">

# FuckAiX

**Modular System AI, Meta AI, TikTok Pitaya/ByteNN & Snapchat My AI Blocker for Android**

[![Version](https://img.shields.io/badge/version-1.1.0-00E5FF?style=for-the-badge)](CHANGELOG.md)
[![Android](https://img.shields.io/badge/Android-11%2B%20(API%2030%2B)-3DDC84?style=for-the-badge&logo=android&logoColor=white)](https://developer.android.com)
[![Kotlin](https://img.shields.io/badge/Kotlin-2.2-7F52FF?style=for-the-badge&logo=kotlin&logoColor=white)](https://kotlinlang.org)
[![libxposed](https://img.shields.io/badge/libxposed-API%20102-10B981?style=for-the-badge)](https://github.com/libxposed)
[![DexKit](https://img.shields.io/badge/DexKit-2.0.7-F59E0B?style=for-the-badge)](https://github.com/LuckyPray/DexKit)

*Jetpack Compose (Material 3) • Root (`su --mount-master`) • Split-APK DexKit 2.0 • Live `RemotePreferences` & `autoHotReload`*

</div>

---

## Table of Contents

- [Overview](#overview)
- [Supported Targets](#supported-targets)
- [Features](#features)
  - [1. System AI & Telemetry Control (Root)](#1-system-ai--telemetry-control-root)
  - [2. Xposed Hooks (`libxposed` API 102)](#2-xposed-hooks-libxposed-api-102)
  - [3. Live Device Audit & Anonymized Export](#3-live-device-audit--anonymized-export)
- [Requirements](#requirements)
- [Installation & Setup](#installation--setup)
- [Safety & Troubleshooting](#safety--troubleshooting)
- [Build from Source](#build-from-source)
- [Changelog](#changelog)
- [Disclaimer & License](#disclaimer--license)

---

## Overview

**FuckAiX** combines root-level system controls, immutable on-device ML model locks, and modern **`libxposed` API 102** runtime hooks into a single modular privacy shield for Android.

* **Zero Reboot Toggle Sync:** Xposed rules sync live to hooked processes via lock-free cached `RemotePreferences` (`OnSharedPreferenceChangeListener`) with `autoHotReload=true`.
* **Boot-Safe by Design:** Hardcoded safeguards prevent boot-critical APEX packages (`com.android.sdksandbox`, `com.android.adservices.api`) from ever being disabled or uninstalled on Android 14–16+.
* **Multi-User & Work Profile Ready:** Automatically discovers all active Android user profiles (`pm list users`) and uses `su --mount-master` to bypass Android 11+ per-app mount namespace isolation.
* **Stealth & Anti-Detection:** Neutral POSIX/ART exception messages, neutral cache/telemetry filenames, main-process UI hook guards, and split-APK-aware DexKit caching with cross-process `FileLock`.

---

## Supported Targets

| Layer | Targets | Protection Highlights |
|---|---|---|
| **System AI (Root)** | Google SafetyCore, AICore (Gemini Nano), System Intelligence, Assistant/Gemini, Speech/TTS, Key Verifier, AdServices/SDK Sandbox, On-Device Personalization, Federated Compute, Samsung Galaxy AI, Xiaomi HyperAI, AOSPA FaceUnlock | Per-target toggle/restore, boot-safe `device_config` kill-switches, **Balanced / Max Privacy / Meta-Only** presets |
| **Disk ML Locks (Root)** | Google App, GMS (`.tflite`), WhatsApp & W4B (`.json.de`, `ML_MODEL`), Instagram, Facebook, Messenger (`ODIN`), TikTok Global & Asia (`ByteNN` / `Pitaya`), Gboard ML, Chrome OptGuide | `chmod 555`/`444` + `chattr +i` locks across all user profiles with clean UID/SELinux-safe restore |
| **WhatsApp & W4B** | `com.whatsapp`, `com.whatsapp.w4b` | 6-layer DexKit shield (150+ ABProps, 6 gating classes, Falco/Voice Prewarmer, Waffle/FoA, UI/FAB/Row guard, SharedPrefs) |
| **Instagram** | `com.instagram.android` | DexKit MobileConfig & Meta AI gating, ODIN/ExecuTorch disk/native shield, Tigon/Proxygen & OkHttp network shield, optional FBNS push |
| **Facebook & Messenger** | `com.facebook.katana`, `com.facebook.orca` | Meta AI UI/activities, ODIN/ExecuTorch disk & native shield, Falco JNI logger & Tigon endpoints |
| **TikTok Global & Asia** | `com.zhiliaoapp.musically`, `com.ss.android.ugc.trill` | DexKit Pitaya & `PitayaExperiment` gating, ByteNN disk/native shield (`libbytebench` preserved), TTNet/Retrofit2/Cronet & OkHttp |
| **Snapchat** | `com.snapchat.android` | My AI (`Merlin`) activities, UI labels/hints, OkHttp & HTTP endpoint blocking |

---

## Features

### 1. System AI & Telemetry Control (Root)

Every target shows its live status (`ACTIVE` / `BLOCKED` / `NOT INST.`) and supports one-tap toggle or restore:

* **Protection Presets & Recovery**
  * **Balanced** — Blocks telemetry, AdServices, SafetyCore, OEM AI, and on-device ML caches while keeping core Google Search/TTS functional.
  * **Max Privacy** — Enables all System AI targets, disk locks, and Xposed rules (including FBNS push blocking).
  * **Meta-Only** — Targets Meta AI & ODIN across WhatsApp, Instagram, Facebook, and Messenger without touching Google/TikTok/Snapchat.
  * **Restore All & Unlock Locks** — Confirmed one-tap safety recovery restoring all system targets and removing every `chattr +i` disk lock.

<details>
<summary><strong>View all System AI & Disk ML Lock targets</strong></summary>

* **Google, OEM & Client-Side AI**
  * **Google System SafetyCore** (`com.google.android.safetycore`) — Disable or uninstall (`--user 0`).
  * **Android AICore (Gemini Nano)** (`com.google.android.aicore`)
  * **Android System Intelligence & Private Compute Services** (`com.google.android.as`, `com.google.android.as.oss`)
  * **Google Assistant / Gemini Interactor** — Unbinds `GsaVoiceInteractionService` & `NgaVoiceInteractionSessionService`.
  * **Google App** (`com.google.android.googlequicksearchbox`) & **Google Gemini App** (`com.google.android.apps.bard`)
  * **Google Speech Services & Voice IME** (`com.google.android.tts`)
  * **Google Key Verifier / Contact Keys** (`com.google.android.verifier`, `com.google.android.contactkeys`)
  * **Google Feedback, Partner Setup & Wellbeing** (`feedback`, `partnersetup`, `wellbeing`)
  * **Samsung Galaxy AI & Smart Suggestions** / **Xiaomi HyperAI & Content Extension**
* **Android System ML & Ad Profiling (APEX)**
  * **Android AdServices & SDK Sandbox** — Boot-safe `device_config` kill-switches, `adservices_enabled=0`, `appops` background deny.
  * **On-Device Personalization** (`com.android.ondevicepersonalization.services`, `device_config` + global setting).
  * **Federated Compute Services** (`com.android.federatedcompute.services`) & **AOSPA FaceUnlock** (`co.aospa.sense`).
* **Immutable On-Device ML Model Locks (`chmod 555`/`444` + `chattr +i`)**
  * **Google App & GMS** (0-byte immutable `.tflite` locks)
  * **WhatsApp & WhatsApp Business** (`ML_MODEL`, Meta AI cache, `.json.de` locks)
  * **Instagram, Facebook & Messenger** (`app_odin_models_data`, `app_models_data`)
  * **TikTok Global & Asia** (`bytebench`, `keva/repo/pitaya_keva`)
  * **Gboard On-Device ML Models** (`expressive_concepts`, `tflite`, `neural_rescoring` — dictionaries preserved)
  * **Chrome Optimization Guide ML** (`optimization_guide_model_store`, `OptGuideOnDeviceModel`)

</details>

---

### 2. Xposed Hooks (`libxposed` API 102)

* **Live Hook Telemetry Card**
  * Displays real-time per-app blocked event counts and category breakdowns (`abprops`, `gating`, `falco`, `tigon_net`, `odin_disk`, `pitaya_engine`, `ttnet_net`, `myai_net`, etc.) in the **Xposed 102** tab with automatic refresh on tab switch and `ON_RESUME`.
  * Multi-process isolated snapshots with per-invocation random UUID delimiters and root-verified package attribution to prevent cross-package spoofing.
* **Shared Engine (`CommonShields` & `DexKitCacheStore`)**
  * Unified disk (`FileOutputStream`, `RandomAccessFile`, `FileChannel.open`, `File.mkdirs`), ART-safe native (`Runtime.loadLibrary0` throwing `UnsatisfiedLinkError`), and network (`URLConnection`, all `OkHttp` `url(...)` overloads, Tigon/Proxygen, TTNet/Retrofit2/Cronet) shields.
  * Split-APK-aware DexKit 2.0 resolution with cross-process `FileLock`, atomic `.tmp` cache writes, and main-process-only cold scans.

<details>
<summary><strong>View detailed per-app Xposed hook layers</strong></summary>

* **WhatsApp & WhatsApp Business (`com.whatsapp`, `com.whatsapp.w4b`)**
  1. **Meta AI ABProps (DexKit • 150+ Flags)** — Signature-matched evaluators on dynamically resolved ABProps class (`X.00D`).
  2. **Meta AI Master & FAB Gating (DexKit)** — Forces `false` across all 6 resolved Meta AI gating classes.
  3. **Meta Falco, Analytics & Voice Prewarmer** — Silences `WAFalcoLoggerImpl`, `FFSingletonJNILogger`, `FalcoProxyLogger`, `WAAnalyticsContext`, `MetaAiVoicePrewarmer`, and `WaffleDailyLogger`.
  4. **Accounts Center, Waffle & FoA Bridges** — Blocks `WaAccountsCenterService`, `QuickSendsContactsProvider`, `WaffleFoaPeopleManager`, `CanonicalWaffleAuth`, Waffle/OAuth/Crossposting screens & Meta AI Widgets (keeps `WfacBanActivity` accessible).
  5. **UI, Meta AI FAB & Chat Row Guard** — Closes Meta AI & `@bot` chat activities, hides `fab_second`, and collapses existing Meta AI conversation rows.
  6. **SharedPreferences AI Key Blocker** — Forces AI feature flags to `false` while keeping `*_dismissed`/`*_seen` `true` and preserving `*_rendered`, `*_accepted`, and `*_ftux_state`.
  * *Startup Conflict Check:* Automatically detects standalone `io.github.fzer0x.fuckmetax` and offers one-tap uninstallation.
* **Instagram (`com.instagram.android`)**
  * **MobileConfig & Meta AI Gating (DexKit)** — Concrete `MobileConfigUnsafeContext` & Meta AI gating resolution.
  * **Meta AI UI, Prompts & Activities** — Blocks GenAI/AI Studio/Imagine launches, hides tooltips/buttons, neutralizes search hints.
  * **Meta ODIN & On-Device ML** — Blocks `app_odin_models_data`/`app_models_data` writes, `ModelLoader` calls, and ExecuTorch/ODIN native libs.
  * **Meta AI & ODIN Network** — Intercepts Meta Tigon/Proxygen, `OkHttp`, and `URL` endpoints.
  * **Meta FBNS Push (Optional)** — Blocks `InappFbnsService`.
* **Facebook & Messenger (`com.facebook.katana`, `com.facebook.orca`)**
  * Meta AI UI/activities, ODIN/ExecuTorch disk/native/loader shield, Falco JNI logger & Tigon endpoint blocking.
* **TikTok Global & Asia (`com.zhiliaoapp.musically`, `com.ss.android.ugc.trill`)**
  * **Pitaya Engine & Experiments (DexKit)** — `PitayaCoreFactory`, `CoreDefaultImpl`, `PitayaProxy`, `CepEngineManager`, `PitayaExperiment`, and `libPitaya`.
  * **ByteNN Models** — Blocks `*.bytenn`, `pitaya_keva`, and `libbytenn` (preserving `libbytebench` for stability).
  * **Pitaya Telemetry** — Blocks `pitaya.alog` writes and ByteDance TTNet/Retrofit2/Cronet/OkHttp `/pitaya/` & `/client_ai/` endpoints.
* **Snapchat (`com.snapchat.android`)**
  * Blocks My AI (`Merlin`) activities, UI labels/hints, and `/myai` / `/merlin` endpoints.

</details>

---

### 3. Live Device Audit & Anonymized Export

On-demand forensic scanner in the **Audit** tab:

* **Active AI/ML & Target Processes**
* **GMS Phenotype / DeviceConfig Drift** — Detects when Google Play Services resets AdServices, SDK Sandbox, or On-Device Personalization kill-switches.
* **Local ML Model Scans** — Checks ODIN, Pitaya/ByteNN, and WhatsApp/W4B residues across all user profiles.
* **Immutable Lock Integrity (`chattr +i`)** — Verifies active locks and detects orphaned lock directories from uninstalled apps.
* **Preinstalled Meta System Services** — Detects `com.facebook.system`, `appmanager`, `services`, and `com.meta.*` stubs.
* **One-Tap Anonymized Report Export** — Exports **Markdown** or **JSON** via the Android share sheet with automatic redaction of Android user IDs (`/data/user/<uid>/`), JIDs, emails, international phone numbers, and UUIDs.

---

## Requirements

* **Android 11+ (API 30+)** *(tested up to Android 16)*
* **Root:** Magisk, KernelSU, or APatch (with `--mount-master` support)
* **Xposed Framework:** LSPosed or Vector supporting **`libxposed` API 102**

---

## Installation & Setup

1. Download and install the latest release APK (or [build from source](#build-from-source)).
2. Open your Xposed Manager (**LSPosed / Vector**), enable **FuckAiX**, and verify the target apps are checked in the module scope (static scope pre-selects supported apps).
3. Launch **FuckAiX** and grant **Superuser (Root)** permission when prompted.
4. *(Optional)* In the **System** tab, pick a preset (**Balanced**, **Max Privacy**, or **Meta-Only**) or toggle individual targets.
5. Force-stop hooked apps once (using the **Force-Stop** buttons in the **Xposed 102** tab) so DexKit and runtime hooks initialize cleanly.

> [!NOTE]
> **Upgrading from standalone FuckMetaX:** FuckAiX includes the complete FuckMetaX WhatsApp module. If `io.github.fzer0x.fuckmetax` is still installed, FuckAiX automatically detects it on startup and offers one-tap uninstallation to prevent duplicate hooks.

---

## Safety & Troubleshooting

> [!WARNING]
> **Before uninstalling a locked app (WhatsApp, Instagram, TikTok, etc.):** Open the **Audit** tab and tap **Unlock All Model Locks (`chattr -i`)** first. Immutable directories inside `/data/user/<uid>/<pkg>` can otherwise prevent Android's `installd` from cleanly removing or reinstalling the package.

> [!IMPORTANT]
> **Android 14–16+ Bootloop Protection:** Never manually run `pm disable` on `com.android.sdksandbox` or `com.android.adservices.api`. FuckAiX uses boot-safe `device_config` kill-switches instead and automatically re-enables any previously disabled boot-critical APEX package during status refresh.

---

## Build from Source

```bash
# Run all unit tests
./gradlew :app:testDebugUnitTest

# Build debug APK
./gradlew :app:assembleDebug

# Build release APK (R8 minified)
./gradlew :app:assembleRelease
```

Release signing is configured automatically when either `keystore.properties` in the project root or the environment variables `RELEASE_STORE_FILE`, `RELEASE_STORE_PASSWORD`, `RELEASE_KEY_ALIAS`, and `RELEASE_KEY_PASSWORD` are provided (otherwise release falls back to debug signing).

---

## Changelog

See [CHANGELOG.md](CHANGELOG.md) for the full version history and release notes.

---

## Disclaimer & License

This project is intended for **personal privacy, device ownership, and security research**. Use at your own risk; modifying system packages and runtime behavior requires root/Xposed privileges.
