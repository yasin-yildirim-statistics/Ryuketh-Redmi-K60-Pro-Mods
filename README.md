# Ryuketh Redmi K60 Pro Mods

![Device](https://img.shields.io/badge/Device-Redmi%20K60%20Pro%20(socrates)-blue?style=flat-square)
![SoC](https://img.shields.io/badge/SoC-Snapdragon%208%20Gen%202%20(SM8550)-informational?style=flat-square)
![Target](https://img.shields.io/badge/Target-Android%2017%20AOSP-brightgreen?style=flat-square)
![Root](https://img.shields.io/badge/Root-Magisk%20%7C%20KernelSU%20%7C%20APatch-orange?style=flat-square)

Central hub for all unofficial **Redmi K60 Pro (`socrates`)** camera ports, media modules, LSPosed tweaks, GCam configs, custom recoveries, and multi-OS container ports built and tested on **LineageOS 24 (Android 17)** with **KernelSU Next** (should also work on **crDroid 17** and similar Android 17 AOSP ROMs).

---

## Modules & Projects Index

| # | Project | Type | Latest Release | Summary |
| :-: | :--- | :--- | :-: | :--- |
| 1 | [**HyperOS 3 Camera Port**](https://github.com/yasin-yildirim-statistics/Redmi-K60-Pro-Hyperos-Camera) | Magisk / KSU / APatch | [![Release](https://img.shields.io/github/v/release/yasin-yildirim-statistics/Redmi-K60-Pro-Hyperos-Camera?style=flat-square&label=)](https://github.com/yasin-yildirim-statistics/Redmi-K60-Pro-Hyperos-Camera/releases) | Native HyperOS 3 (`OS3.0.304.0`) MiuiCamera with MIVI 2.0, Minimal/Lite/Full builds, and WebUI OTA channel switcher. |
| 2 | [**HyperOS Gallery & HyperCore Fix**](https://github.com/yasin-yildirim-statistics/Redmi-K60-Pro-HyperOS-Gallery) | Magisk / KSU / APatch | [![Release](https://img.shields.io/github/v/release/yasin-yildirim-statistics/Redmi-K60-Pro-HyperOS-Gallery?style=flat-square&label=)](https://github.com/yasin-yildirim-statistics/Redmi-K60-Pro-HyperOS-Gallery/releases) | Camera-safe HyperCore, De-Googled / Stock HyperOS Gallery, A17 Media Editor fix, and WebUI channel switcher. |
| 3 | [**Socrates WA Cam Redirect**](https://github.com/yasin-yildirim-statistics/Redmi-K60-Pro-WhatsApp-Cam-Redirect) | LSPosed Module | [![Release](https://img.shields.io/github/v/release/yasin-yildirim-statistics/Redmi-K60-Pro-WhatsApp-Cam-Redirect?style=flat-square&label=)](https://github.com/yasin-yildirim-statistics/Redmi-K60-Pro-WhatsApp-Cam-Redirect/releases) | Redirects WhatsApp's in-app camera to HyperOS 3 Camera for full MIVI photo quality without patching WhatsApp. |
| 4 | [**Google Camera (BSG MGC 9.6) Config**](https://github.com/yasin-yildirim-statistics/Redmi-K60-Pro-GCam-Config) | GCam XML Config | [![Release](https://img.shields.io/github/v/release/yasin-yildirim-statistics/Redmi-K60-Pro-GCam-Config?style=flat-square&label=)](https://github.com/yasin-yildirim-statistics/Redmi-K60-Pro-GCam-Config/releases) | Live-verified max-quality BSG MGC 9.6 XML config tuned for `socrates` (IMX800 / OV08D10 / OV16A1Q). |
| 5 | [**OrangeFox Recovery R11.3 (Unofficial)**](https://github.com/yasin-yildirim-statistics/Redmi-K60-Pro-OrangeFox-Unofficial) | Custom Recovery | [![Release](https://img.shields.io/github/v/release/yasin-yildirim-statistics/Redmi-K60-Pro-OrangeFox-Unofficial?style=flat-square&label=)](https://github.com/yasin-yildirim-statistics/Redmi-K60-Pro-OrangeFox-Unofficial/releases) | Unofficial OrangeFox R11.3 with KeyMint V2 `/data` decryption, dual-slot KernelSU-Next installer, and Auto-OTA protector v3.0. |
| 6 | [**TWRP v9.0 (Unofficial)**](https://github.com/yasin-yildirim-statistics/Redmi-K60-Pro-TWRP-Unofficial) | Custom Recovery | [![Release](https://img.shields.io/github/v/release/yasin-yildirim-statistics/Redmi-K60-Pro-TWRP-Unofficial?style=flat-square&label=)](https://github.com/yasin-yildirim-statistics/Redmi-K60-Pro-TWRP-Unofficial/releases) | Unofficial TWRP v9.0 port for Android 17 with KeyMint V2 `/data` pattern/PIN decryption. |
| 7 | [**OneOS (Unofficial Multi-OS Port)**](https://github.com/yasin-yildirim-statistics/Redmi-K60-Pro-OneOS) | Root App (APK) | [![Release](https://img.shields.io/github/v/release/yasin-yildirim-statistics/Redmi-K60-Pro-OneOS?style=flat-square&label=)](https://github.com/yasin-yildirim-statistics/Redmi-K60-Pro-OneOS/releases) | Unofficial OneOS port to run a second Android OS (ColorOS 17, HyperOS, Pixel, etc.) alongside LineageOS 24 without flashing. |

---

## Camera & Media Mods

### 1. [HyperOS 3 Camera Port](https://github.com/yasin-yildirim-statistics/Redmi-K60-Pro-Hyperos-Camera)
> **Downloads:** [GitHub Releases](https://github.com/yasin-yildirim-statistics/Redmi-K60-Pro-Hyperos-Camera/releases) · **Type:** Magisk / KernelSU / KernelSU Next / APatch Module

Ports the native **HyperOS 3 (`OS3.0.304.0.WMKCNXM`) MiuiCamera** directly from Redmi K60 Pro (`socrates`) to Android 17 AOSP ROMs.
- Enables full **MIVI 2.0** rear and front photo processing (full-res `4096x3072`, Night, HDR, Portrait, Pro, 0.6x Ultrawide, 8K Video).
- Available in **3 packages** — **Minimal** (~120 MB), **Lite** (~310 MB, recommended; includes LineageOS Dec 2026+ dropped camera blobs + Motion Tracking Focus crash guard), and **Full** (~405 MB; adds all 11 Motion Tracking Focus AI models + AI Deblur models).
- Includes a touchscreen **KernelSU / KernelSU Next / APatch WebUI** for one-tap switching between Minimal, Lite, and Full OTA update channels, plus `libmiai_deblur.so` crash fix, Android 17 SEPolicy, 16KB page-aligned `.so` libraries, and startup toast removal.

---

### 2. [HyperOS Gallery & HyperCore Fix](https://github.com/yasin-yildirim-statistics/Redmi-K60-Pro-HyperOS-Gallery)
> **Downloads:** [GitHub Releases](https://github.com/yasin-yildirim-statistics/Redmi-K60-Pro-HyperOS-Gallery/releases) · **Type:** Magisk / KernelSU / KernelSU Next / APatch Module

Brings **HyperOS Gallery 4.3.1.15**, **MiMediaEditor 2.3.0.9.1**, and a **camera-safe HyperCore** framework to Android 17 AOSP without breaking camera apps.
- Strips conflicting legacy Adreno 640 OpenCL libraries and CTA props so HyperOS Camera, GCam, and Stock Camera continue working at full resolution.
- Patches the Android 17 `ResourcesManager` reflection crash in `MiMediaEditor` so photo editing works reliably.
- Available in **3 packages** (**HyperCore Fix only**, **De-Googled Gallery**, or **Stock Gallery**) with a touchscreen **KernelSU / KernelSU Next / APatch WebUI** to switch OTA channels with one tap.

---

### 3. [Socrates WA Cam Redirect](https://github.com/yasin-yildirim-statistics/Redmi-K60-Pro-WhatsApp-Cam-Redirect)
> **Downloads:** [GitHub Releases](https://github.com/yasin-yildirim-statistics/Redmi-K60-Pro-WhatsApp-Cam-Redirect/releases) · **Type:** LSPosed Module

Redirects WhatsApp's in-app camera button to **HyperOS 3 Camera** so photos sent from WhatsApp use Xiaomi's multi-frame **MIVI** processing instead of WhatsApp's noisy single-frame capture.
- Works purely via standard `Activity.startActivityForResult` interception — never modifies WhatsApp's APK, stays compatible with WaEnhancer, and keeps the long-press video note gesture intact.
- Supports `quickCapture` mode (skips confirmation checkmark), temporary internal cache with 10-minute auto-cleanup (or optional `DCIM/Camera` saving), and preserves chat `jid` + draft captions.
- **Requires:** LSPosed + [HyperOS 3 Camera Port](https://github.com/yasin-yildirim-statistics/Redmi-K60-Pro-Hyperos-Camera).

---

### 4. [Google Camera (BSG MGC 9.6) Max Quality Config](https://github.com/yasin-yildirim-statistics/Redmi-K60-Pro-GCam-Config)
> **Downloads:** [GitHub Releases](https://github.com/yasin-yildirim-statistics/Redmi-K60-Pro-GCam-Config/releases) · **Type:** GCam XML Config

A live-verified **BSG `MGC_9.6.080_V54`** configuration tailored specifically for `socrates` hardware on Android 16/17 AOSP.
- Clean lens whitelist (`0,1,2`) mapping Main Sony IMX800 (1x), Ultrawide OV08D10 (0.6x), and Front OV16A1Q while hiding the unused 2MP macro sensor.
- Enables HDR+ Enhanced, 100% JPEG quality, 4K 60fps with Audio Zoom, RAW+JPEG toggle, and Selfie Mirror.

---

## Custom Recoveries

### 5. [OrangeFox Recovery R11.3 (Unofficial)](https://github.com/yasin-yildirim-statistics/Redmi-K60-Pro-OrangeFox-Unofficial)
> **Downloads:** [GitHub Releases](https://github.com/yasin-yildirim-statistics/Redmi-K60-Pro-OrangeFox-Unofficial/releases) · **Type:** Custom Recovery (`.img` & flashable `.zip`)

Unofficial **OrangeFox R11.3** port for Redmi K60 Pro (`socrates`) built and tested on **LineageOS 24.0 (Android 17, Kernel `5.15.223`)**.
- Working touchscreen, English default UI, `/sdcard` access, and KeyMint V2 `/data` pattern/PIN decryption.
- Built-in **"Install KernelSU Next after flashing"** ROM-install option now patches **both A and B slots** (`android13-5.15` LKM).
- Includes the **Auto-OTA Protector v3.0** module (`--kmi android13-5.15` + `blockdev --setrw` fix) with in-app KernelSU-Next OTA `updateJson` support.

---

### 6. [TWRP v9.0 (Unofficial)](https://github.com/yasin-yildirim-statistics/Redmi-K60-Pro-TWRP-Unofficial)
> **Downloads:** [GitHub Releases](https://github.com/yasin-yildirim-statistics/Redmi-K60-Pro-TWRP-Unofficial/releases) · **Type:** Custom Recovery (`.img` & flashable `.zip`)

Unofficial **TWRP v9.0** port for Redmi K60 Pro (`socrates`) built and tested on **LineageOS 24.0 (Android 17, Kernel `5.15.223`)**.
- Supports KeyMint V2 `/data` pattern/PIN decryption on Android 17.
- Provided as both standalone Fastboot `.img` and dual-slot (`recovery_a` + `recovery_b`) recovery-flashable `.zip`.

---

## Multi-OS / Container Ports

### 7. [OneOS (Unofficial Multi-OS Port)](https://github.com/yasin-yildirim-statistics/Redmi-K60-Pro-OneOS)
> **Downloads:** [GitHub Releases](https://github.com/yasin-yildirim-statistics/Redmi-K60-Pro-OneOS/releases) · **Type:** Root App (APK)

Ports [`fahadalijaved/OneOS`](https://github.com/fahadalijaved/OneOS) from Samsung One UI to **Redmi K60 Pro (`socrates`, SM8550)** running **LineageOS 24 (Android 17)** with **KernelSU Next** — letting you hot-switch into a second Android system in a container without flashing anything.
- Verified booting **ColorOS 17 (Find X9 Ultra IN)** with 1440×3200 @ 120Hz VRR display, 5G cellular, Wi-Fi, Bluetooth, Audio, and Camera2 (via GCam / Open Camera).
- Includes automatic on-device `service-connectivity.jar` compatibility patching, LineageOS 24 AOSP `IInstalld` (55-method) support, and `PORTING_GUIDE.md` for easy upstream rebasing.
- Return to LineageOS 24 anytime by holding **Volume Up + Volume Down for 3 seconds** or via the in-guest **OneOS** app. *(Experimental: back up data, remove host screen lock before switching, and do not enroll guest fingerprints.)*

---

## Recommended Setup Order (Android 17 AOSP)

1. **Custom Recovery:** Flash [OrangeFox R11.3](https://github.com/yasin-yildirim-statistics/Redmi-K60-Pro-OrangeFox-Unofficial) *(recommended)*.
2. **Camera:** Flash [HyperOS 3 Camera Port](https://github.com/yasin-yildirim-statistics/Redmi-K60-Pro-Hyperos-Camera) in KernelSU Next (or Magisk / APatch) and reboot.
3. **Gallery (Optional):** Flash your preferred package from [HyperOS Gallery & HyperCore Fix](https://github.com/yasin-yildirim-statistics/Redmi-K60-Pro-HyperOS-Gallery).
4. **Extras (Optional):** Install [Socrates WA Cam Redirect](https://github.com/yasin-yildirim-statistics/Redmi-K60-Pro-WhatsApp-Cam-Redirect) via LSPosed for MIVI quality in WhatsApp, and/or load the [BSG MGC 9.6 Config](https://github.com/yasin-yildirim-statistics/Redmi-K60-Pro-GCam-Config) for Google Camera.

---

> [!WARNING]
> **Disclaimer:** All repositories listed here are **unofficial** community projects and are not affiliated with Xiaomi, OrangeFox, TWRP, or LineageOS.
> - **Tested Environment:** Built and tested **exclusively on LineageOS 24 (Android 17)** with **KernelSU Next**. They should also work on **crDroid 17** (and other Android 17 AOSP ROMs / root managers), but have not been directly tested there.
> - Always back up your data before flashing — you are solely responsible for any issues that may occur.
