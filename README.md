# FinalEditing — RisingOS 9 (Android 17) for Xiaomi Miatoll (SM6250)

Complete, clean, per-feature reference archive and reproducible `repo` local manifest for **RisingOS-Revived 9 (Android 17 / LineageOS 24.0)** customized for **Xiaomi Miatoll (Snapdragon 720G / SM6250)** by **AbdoElbanaa**.

Every modification across the entire ROM tree has been split into **atomic, single-purpose commits** (**63 commits across 23 modified repositories**, plus 2 mirrored dependency repositories = **25 repositories**). See **[CHANGELOG.md](CHANGELOG.md)** for the full commit-by-commit index with direct GitHub links.

---

## Key Features & Engineering Highlights

1. **RisingOS 9 Bringup & Overlays (`device/xiaomi/miatoll`)**
   - Full RisingOS 9 maintainer/device flags, synced `VENDOR_SECURITY_PATCH := $(PLATFORM_SECURITY_PATCH)`, TimeKeep migration (legacy `time_daemon` dropped), Android 17 `WifiOverlay` with Bridged Dual-AP & STA+AP concurrency, `SystemUIMiatoll` (`4G/4G+`, CPU temp divider, FPS sysnode + SEPolicy), `FrameworksMiatoll` color modes & IPS LCD overrides, `LineageSDKMiatoll` (`restart_systemui`), and `SettingsOverlayMiatoll`.
2. **True EXT4 Read-Write Dynamic Partitions (`device/xiaomi/miatoll`, `build/make`, `bootable/deprecated-ota`, `system/fs/fs_mgr`)**
   - `BOARD_EXT4_SHARE_DUP_BLOCKS := false`, free inodes (`-1`), 512 MiB reserved space across `system`/`system_ext`/`product`/`vendor`, non-AVB logical `fstab.qcom` with safe `ro` boot mounts, `dm-linear` `.force_writable = true`, and non-readonly `super.img` / OTA dynamic partition attributes.
3. **Hardware Bypass Charging + Manual Settings Switch + Live 1s Battery Telemetry (`kernel/xiaomi/sm6250`, `lineage-sdk`, `frameworks/base`, `packages/apps/Settings`, `packages/apps/LineageParts`, `device/xiaomi/miatoll`)**
   - Kernel SMB5 `BYPASS_VOTER` controlling `CHG_DISABLE`, `CP_DISABLE` (SMB1398/SMB1396), and `PL_DISABLE` while keeping `USBIN -> VPH_PWR` active, exposing `battery_charging_enabled` & `charging_enabled`.
   - New `LineageSettings.CHARGING_CONTROL_BYPASS_ENABLED` & `HealthInterface` API + dedicated **Bypass Charging** switch directly in **Settings -> Battery**, fully coordinated with `GameStateDispatcher`.
   - Revamped **Battery Information** page with 24 live 1-second hardware telemetry controllers (live mA/W/V/°C, VBUS/USBIN/FCC/charger IC temp, SoH/ESR/OCV/cycle count, hardware specs) and kernel-agnostic SEPolicy, localized in English & Arabic.
4. **Kernel-Agnostic KCAL Display Color Calibration (`device/xiaomi/miatoll`)**
   - Material 3 Expressive `XiaomiParts` app with Direct Boot storage, 5 presets, live color preview card, Quick Settings tile, dynamic Settings Search indexables, full EN/AR strings, and automatic hiding when booted on a kernel without KCAL.
5. **Hybrid 32+64-bit Ghosuto Dolby Atmos + `fakelogprint` Shim (`hardware/dolby`, `device/xiaomi/miatoll`)**
   - Clean `MistOS-Devices` audio HAL base (`@6.0`) integrated with `Ghosuto/hardware_dolby` upgraded to `compile_multilib: "both"` (all 9 matching 32-bit vendor libs shipped so 32-bit `android.hardware.audio.service` loads DAP/DVL/GameDAP/VQE/Spatializer cleanly), guarded VINTF/SEPolicy, and `fakelogprint` shim.
6. **Multi-Biometrics: Up to 25 Fingerprints & 20 Face Templates (`hardware/xiaomi`, `hardware/lineage/interfaces`, `frameworks/base`, `packages/apps/FaceUnlock`, `packages/apps/Settings`, `device/xiaomi/miatoll`)**
   - Configurable `persist.vendor.fingerprint.max_enrollments_per_user=25` across Xiaomi & Lineage AIDL HALs, full multi-face storage/removal/enumeration (up to 20 faces) in Megvii Sense `FaceUnlock`, dynamic multi-face UI + "Add another" button in `Settings` (keeping Setup Wizard at 1), and EN/AR plurals.
7. **Ghosuto Dialer Coexistence + Advanced Auto Redial Engine (`packages/apps/Dialer`, `vendor/gms`)**
   - Coexists side-by-side with `GoogleDialer` (disambiguated `ContentProvider` authorities, dropped `LOCAL_OVERRIDES_PACKAGES`).
   - Full Material 3 Expressive **Auto Redial** engine (`AutoRedialManager`, `AutoRedialService`, `RedialTrigger` safety classifier, per-cause timers/backoff, live home & in-call countdown UI, EN/AR strings, R8 keep rules).
8. **Google AI, Live Translate, AiAi & Mosey (Quick Share <-> AirDrop) (`frameworks/base`, `vendor/gms`, `vendor/lineage`, `vendor/pixel-style`, `vendor/rising`, `device/xiaomi/miatoll`)**
   - Fixed `DeviceConfigUtils` string comparison/locking bugs, enabled `pixel_experience_2021..2026` unconditionally, enabled Mosey (`nopauth` for ARMv8.2 SM6250) with DroidGuard protection, added Live Translate & AiAi permissions, and denied `ACCESS_CONTEXT_HUB` for `com.google.android.as` to eliminate CHRE crash loops.
9. **MiuiCamera Universal-5.0-Beta7.3 + Gallery/Editor/Scanner Suite (`device/xiaomi/miuicamera-miatoll`, `vendor/xiaomi/miuicamera-miatoll`)**
   - 38 isolated MiuiCamera native libraries (including 6 Qualcomm SNPE DSP libs), updated `MiuiCamera` & `MiuiExtraPhoto`, added `MIUIGallery` (coexisting with Glimpse/Photos), `MIUIGalleryEditor`, and `MiuiScanner` with Git LFS, complete privapp/default-permissions/sysconfig/hiddenapi configs, and Android 17 SEPolicy fixes.
10. **LMOFreeform, GameSpace & Sandbox Upstream Ports (`packages/apps/LMOFreeform`, `packages/apps/GameSpace`, `packages/apps/Sandbox`, `frameworks/base`)**
    - `LMOFreeform`: Ported all latest Lunaris-AOSP updates (edge-to-edge fullscreen pill redesign, gesture/button control mode, native/LMO launch switch, Room v6 reactive sync, `ax_gaming_mode_active` observer, slider auto-hide, and Android 17 `BubbleLauncherService` integration).
    - `GameSpace`: Applied all 11 upstream Lunaris-AOSP commits preserving original authors (Crosshair overlay, Music controller, Caller HUD, M3 Expressive Compose UI, screen recording toggle, R8 optimization).
    - `Sandbox`: Applied all 4 upstream Lunaris-AOSP commits preserving original authors.

---

## Quick Sync & Build Guide

### 1. Initialize RisingOS-Revived (Android 17)
```bash
repo init -u https://github.com/RisingOS-Revived/android -b seventeen --git-lfs
```

### 2. Clone this Local Manifest
```bash
git clone -b seventeen https://github.com/FinalEditing/local_manifests.git .repo/local_manifests
```

### 3. Sync Sources (with Git LFS)
```bash
repo sync -c --no-clone-bundle --optimized-fetch --prune --force-sync -j$(nproc --all)
```

### 4. KernelSU / BakaSU Submodule (if building kernel from source)
`kernel/xiaomi/sm6250/KernelSU` is gitignored upstream and cloned at build time per `kernel/xiaomi/sm6250/build.sh` if not already present.

### 5. Provision Local Signing Keys (Security Note)
> **Important:** Private release signing keys (`vendor/lineage-priv/keys/*.pk8`) are **intentionally excluded** from public GitHub repositories for security.
> `device/xiaomi/miatoll/lineage_miatoll.mk` uses `$(call inherit-product-if-exists, vendor/lineage-priv/keys/keys.mk)` so builds automatically sign with `release-keys` when your private keys are present locally, and still build cleanly without them.

### 6. Build
```bash
source build/envsetup.sh
lunch lineage_miatoll-cp2a-userdebug
m bacon
```

---

## Repository Map (25 Repositories)

| Local Path | GitHub Repository | Branch | Status |
| :--- | :--- | :---: | :--- |
| `device/xiaomi/miatoll` | [FinalEditing/device_xiaomi_miatoll](https://github.com/FinalEditing/device_xiaomi_miatoll/tree/17) | `17` | 12 custom commits |
| `vendor/xiaomi/miatoll` | [FinalEditing/vendor_xiaomi_miatoll](https://github.com/FinalEditing/vendor_xiaomi_miatoll/tree/17) | `17` | Clean mirror (MistOS-Devices) |
| `kernel/xiaomi/sm6250` | [FinalEditing/kernel_xiaomi_sm6250](https://github.com/FinalEditing/kernel_xiaomi_sm6250/tree/bakasu) | `bakasu` | 1 custom commit (Bypass Charging) |
| `device/xiaomi/miuicamera-miatoll` | [FinalEditing/android_device_xiaomi_miuicamera-miatoll](https://github.com/FinalEditing/android_device_xiaomi_miuicamera-miatoll/tree/17) | `17` | 3 custom commits |
| `vendor/xiaomi/miuicamera-miatoll` | [FinalEditing/android_vendor_xiaomi_miuicamera-miatoll](https://github.com/FinalEditing/android_vendor_xiaomi_miuicamera-miatoll/tree/17) | `17` | 2 custom commits (Git LFS) |
| `hardware/dolby` | [FinalEditing/hardware_dolby](https://github.com/FinalEditing/hardware_dolby/tree/16) | `16` | 2 custom commits (32+64-bit) |
| `hardware/xiaomi` | [FinalEditing/android_hardware_xiaomi](https://github.com/FinalEditing/android_hardware_xiaomi/tree/lineage-24.0) | `lineage-24.0` | 1 custom commit |
| `hardware/sony/timekeep` | [FinalEditing/android_hardware_sony_timekeep](https://github.com/FinalEditing/android_hardware_sony_timekeep/tree/lineage-24.0) | `lineage-24.0` | Clean mirror (LineageOS) |
| `hardware/lineage/interfaces` | [FinalEditing/android_hardware_lineage_interfaces](https://github.com/FinalEditing/android_hardware_lineage_interfaces/tree/lineage-24.0) | `lineage-24.0` | 1 custom commit |
| `frameworks/base` | [FinalEditing/android_frameworks_base](https://github.com/FinalEditing/android_frameworks_base/tree/seventeen) | `seventeen` | 5 custom commits |
| `lineage-sdk` | [FinalEditing/android_lineage-sdk](https://github.com/FinalEditing/android_lineage-sdk/tree/seventeen) | `seventeen` | 1 custom commit |
| `packages/apps/Settings` | [FinalEditing/android_packages_apps_Settings](https://github.com/FinalEditing/android_packages_apps_Settings/tree/seventeen) | `seventeen` | 3 custom commits |
| `packages/apps/LineageParts` | [FinalEditing/android_packages_apps_LineageParts](https://github.com/FinalEditing/android_packages_apps_LineageParts/tree/seventeen) | `seventeen` | 1 custom commit |
| `packages/apps/Dialer` | [FinalEditing/android_packages_apps_Dialer](https://github.com/FinalEditing/android_packages_apps_Dialer/tree/17) | `17` | 2 custom commits |
| `packages/apps/FaceUnlock` | [FinalEditing/android_packages_apps_FaceUnlock](https://github.com/FinalEditing/android_packages_apps_FaceUnlock/tree/seventeen) | `seventeen` | 1 custom commit |
| `packages/apps/GameSpace` | [FinalEditing/android_packages_apps_GameSpace](https://github.com/FinalEditing/android_packages_apps_GameSpace/tree/seventeen) | `seventeen` | 11 upstream-authored commits |
| `packages/apps/LMOFreeform` | [FinalEditing/android_packages_apps_LMOFreeform](https://github.com/FinalEditing/android_packages_apps_LMOFreeform/tree/seventeen) | `seventeen` | 3 custom commits |
| `packages/apps/Sandbox` | [FinalEditing/android_packages_apps_Sandbox](https://github.com/FinalEditing/android_packages_apps_Sandbox/tree/seventeen) | `seventeen` | 4 upstream-authored commits |
| `vendor/gms` | [FinalEditing/android_vendor_gms](https://github.com/FinalEditing/android_vendor_gms/tree/seventeen) | `seventeen` | 4 custom commits |
| `vendor/lineage` | [FinalEditing/android_vendor_lineage](https://github.com/FinalEditing/android_vendor_lineage/tree/seventeen) | `seventeen` | 1 custom commit |
| `vendor/pixel-style` | [FinalEditing/android_vendor_pixel-style](https://github.com/FinalEditing/android_vendor_pixel-style/tree/seventeen) | `seventeen` | 1 custom commit |
| `vendor/rising` | [FinalEditing/android_vendor_rising](https://github.com/FinalEditing/android_vendor_rising/tree/seventeen) | `seventeen` | 1 custom commit |
| `bootable/deprecated-ota` | [FinalEditing/android_bootable_deprecated-ota](https://github.com/FinalEditing/android_bootable_deprecated-ota/tree/lineage-24.0) | `lineage-24.0` | 1 custom commit |
| `build/make` | [FinalEditing/android_build](https://github.com/FinalEditing/android_build/tree/seventeen) | `seventeen` | 1 custom commit |
| `system/fs/fs_mgr` | [FinalEditing/android_system_fs_fs_mgr](https://github.com/FinalEditing/android_system_fs_fs_mgr/tree/cnb) | `cnb` | 1 custom commit |

Full commit links & details: **[CHANGELOG.md](CHANGELOG.md)**
