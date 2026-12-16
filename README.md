# FuckAiX

**Modular System AI, Meta AI (WhatsApp + Instagram ODIN/ML), and TikTok Pitaya/ByteNN Blocker for Android.**

Built with **Kotlin 2.2**, **Jetpack Compose (Material 3)**, **Root (`su`)**, **DexKit 2.0**, and **`libxposed` API 102** (with live `RemotePreferences` and `autoHotReload=true`).

---

## Features

### 1. System AI & Telemetry Control (Root)
Every target displays its live state (`ACTIVE` / `BLOCKED` / `NOT INST.`) and can be individually toggled or restored:

* **Google / Client-Side AI**
  * **Google System SafetyCore** (`com.google.android.safetycore`) — Disable or uninstall (`--user 0`) hidden on-device content scanning & federated learning.
  * **Android AICore (Gemini Nano)** (`com.google.android.aicore`)
  * **Android System Intelligence & Private Compute Services** (`com.google.android.as`, `com.google.android.as.oss`)
  * **Google Assistant / Gemini Interactor** — Unbinds `GsaVoiceInteractionService` & `NgaVoiceInteractionSessionService`.
  * **Google App** (`com.google.android.googlequicksearchbox`) — Full disable/enable toggle.
  * **Google Gemini App** (`com.google.android.apps.bard`) — Disable or uninstall.
  * **Google Speech Services & Voice IME** (`com.google.android.tts`)
  * **Google Key Verifier / Contact Keys** (`com.google.android.verifier`, `com.google.android.contactkeys`)
  * **Google Feedback, Partner Setup & Wellbeing** (`feedback`, `partnersetup`, `wellbeing`)
* **Android System ML & Ad Profiling (APEX)**
  * **Android AdServices & SDK Sandbox** (`com.android.adservices.api`, `com.android.sdksandbox`, `adservices_enabled=0`)
  * **On-Device Personalization** (`com.android.ondevicepersonalization.services`, `on_device_personalization_enabled=0`)
  * **Federated Compute Services** (`com.android.federatedcompute.services`)
  * **AOSPA FaceUnlock ML Service** (`co.aospa.sense`)
* **Immutable On-Device ML Model Locks (`chmod 000` + `chattr +i`)**
  * Cleans and immutably locks local ML model directories in **Google App**, **GMS**, **WhatsApp**, **Instagram (`app_odin_models_data` / `app_models_data`)**, and **TikTok (`bytebench` / `pitaya_keva`)** so apps cannot re-download models.

---

### 2. Xposed Hooks (`libxposed` API 102)
All rules sync live to hooked processes via `XposedService.getRemotePreferences("fuckaix_prefs")`:

* **WhatsApp (`com.whatsapp`, `com.whatsapp.w4b`) — Full FuckMetaX Integration (DexKit + 6 Layers)**
  1. **Meta AI ABProps (DexKit • 150+ Flags)** — Signature-matched evaluators on dynamically resolved ABProps class (`X.00D`), cached per APK build.
  2. **Meta AI Master & FAB Gating (DexKit)** — Forces `false` across all 6 resolved Meta AI master, eligibility, FAB, Hatch, Bot & Thread gating classes.
  3. **Meta Falco, Analytics & Voice Prewarmer** — Silences `WAFalcoLoggerImpl`, `FFSingletonJNILogger`, `FalcoProxyLogger`, `WAAnalyticsContext`, `MetaAiVoicePrewarmer`, and `WaffleDailyLogger`.
  4. **Accounts Center, Waffle & FoA Bridges** — Blocks `WaAccountsCenterService`, `QuickSendsContactsProvider`, `WaffleFoaPeopleManager`, `CanonicalWaffleAuth`, and Meta AI Widgets.
  5. **UI, Meta AI FAB & Chat Row Guard** — Closes Meta AI/Bot/Waffle activities, hides `fab_second`, and collapses existing Meta AI conversation rows.
  6. **SharedPreferences AI Key Blocker** — Forces `false` for `bonsai`, `meta_ai`, `straw_hat`, `ai_ring`, `prompt_chip` keys.
  * *Startup Conflict Check:* Automatically detects if standalone `io.github.fzer0x.fuckmetax` is still installed and offers one-tap uninstallation since FuckAiX includes the complete module.
* **Instagram (`com.instagram.android`)**
  * **Meta AI UI, Prompts & Activities** — Blocks GenAI/AI Studio/Imagine activities, hides Meta AI tooltips/buttons, neutralizes search hints.
  * **Meta ODIN & On-Device ML Models** — Blocks writes/mkdirs to `app_odin_models_data` & `app_models_data`, hooks `ModelLoader` classes, and blocks native ODIN/ExecuTorch libraries via ART-safe `Runtime.loadLibrary0`.
  * **Meta AI & ODIN Network Endpoints** — Blocks `meta_ai`, `genai`, `ai_studio`, `odin_model`, `dcp_model` requests.
  * **Meta FBNS Background Push (Optional)** — Blocks `InappFbnsService`.
* **TikTok (`com.zhiliaoapp.musically`, `com.ss.android.ugc.trill`)**
  * **Pitaya Client-AI Engine** — Hooks `PitayaCoreFactory`, `CoreDefaultImpl`, `PitayaProxy`, `CepEngineManager` (`isReady() -> false`, no-op `init`/`setup`/`runTask`/`downloadPackage`) and blocks `libPitaya`.
  * **ByteNN On-Device Neural Networks** — Blocks `*.bytenn` writes (`bytebench`), `pitaya_keva`, and `libbytenn` via `Runtime.loadLibrary0`.
  * **Pitaya AI Logs & Telemetry** — Blocks `pitaya.alog` writes and `/pitaya/` / `/client_ai/` endpoints.

---

### 3. Live Device Audit
On-demand forensic scanner verifying active AI/ML processes, local ODIN/ByteNN/WhatsApp model counts on disk, preinstalled Meta system stubs, and a live activity log.

---

## Requirements

* **Android 11+ (API 30+)** (tested on Android 16)
* **Root (Magisk / KernelSU)** for System AI & immutable disk lock controls
* **LSPosed / Vector with `libxposed` API 102** for WhatsApp, Instagram, and TikTok hooks

---

## License

For personal privacy and security research use.
