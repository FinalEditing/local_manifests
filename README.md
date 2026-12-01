# FinalEditing — RisingOS 9 (Android 17) Local Manifests

Complete, reproducible local manifest and reference repository for **Xiaomi Miatoll (SM6250 / Snapdragon 720G)** built on **RisingOS-Revived 9 (Android 17)**.

All **169 custom/ported atomic commits** across **30 modified manifest repositories** (plus 5 synced Material 3 `DolbyDaxUI` commits on [`vendor_dolby`](https://github.com/FinalEditing/vendor_dolby/tree/v1.3) and the clean [`android_hardware_sony_timekeep`](https://github.com/FinalEditing/android_hardware_sony_timekeep/tree/lineage-24.0) mirror — **32 manifest repositories total**, alongside the standalone [`ObsidianStudio`](https://github.com/FinalEditing/ObsidianStudio/tree/main) root/AI companion repository with 6 commits and synchronized kernel mirrors [`Kernel23`](https://github.com/FinalEditing/Kernel23/tree/kazesu) / [`kazesu-kernel`](https://github.com/FinalEditing/kazesu-kernel/tree/kazesu)) are consolidated directly onto each repository's single canonical Android 17 branch under [`FinalEditing`](https://github.com/FinalEditing).

See [`CHANGELOG.md`](./CHANGELOG.md) for the complete repository-by-repository commit index and direct links.

---

## Key Features Included

1. **ClockStyles / LockStyles Engine, Home Clocks, Spatial Depth & Direct Boot Integration (`frameworks/base`, `packages/apps/LockStyles`, `packages/apps/Launcher3`, `packages/apps/Personalizations`, `packages/apps/Settings`, `packages/apps/VendorSupport`, `vendor/google/apps/SettingsGoogle`)**
   - Full LockStyles/ClockMaker suite: 3D parallax tilt, dynamic lockscreen clock animations, OneUI-like clock stretch (`[1/2]`–`[2/3]`), Home Screen clocks with layout controls (`[1/3]`–`[3/3]`), AOD editor & per-element AOD visibility, Spatial depth segmentation, Material 3 Expressive UI, and `IWallpaperZoomListener` integration.
   - RisingOS-specific adaptations (`SystemUI` Direct Boot DE storage & `UserManager` unlock readiness, `LockStyles` DE storage fallback + `ContentObserver` guards + `<queries>` provider declaration), TFLite JNI embedding in `SettingsGoogle`, and on-demand shared depth model streaming via `VendorSupport`/`Personalizations` while dropping redundant bundled depth assets in `Settings`.

2. **Dynamic Island Split Secondary Bubble, Combined Dual-SIM Signal & Customizations (`frameworks/base`, `packages/apps/Personalizations`, `packages/apps/VendorSupport`)**
   - Split multi-event secondary bubble (`SplitIslandStateMachine`, `SecondaryIslandCircle`) supporting Default and ColorOS styles, Elastic Detach / Scale & Pop / Slide & Fade animations, perimeter progress ring, multi-event badge, symmetric 5-bar waveform, and tap / long-press / swipe gestures.
   - Complete `Settings > Personalize > Statusbar > Dynamic island` UI (`DynamicIslandSettings`, `dynamic_island_settings.xml`, full EN/AR strings and arrays, reset dialog).
   - **Combined Dual-SIM Signal Icon (`status_bar_combine_signal_icons`)**: Toggleable stacked/side-by-side dual-SIM statusbar rendering (`StatusBarSignalPolicy`, `SignalDrawable`) with live icon-reload broadcasts in `Personalizations`.
   - `ColorPickerPreference` safe `#AARRGGBB` / `0xAARRGGBB` default color parsing (fixing `NumberFormatException` on `"FF000000"`) and `alphaSlider` preview fix in `VendorSupport`.

3. **Multi-Format & Multi-Weight Custom Font Picker (`frameworks/base`, `packages/apps/Personalizations`, `packages/apps/Settings`)**
   - Supports `TTF`, `OTF`, `TTC`/`OTC` collections (e.g. multi-weight Arabic/Latin fonts), `WOFF 1.0`, `WOFF 2.0` (via `brotli-java`), Variable Fonts (`fvar`), `ZIP` archives, and multi-file selection.
   - Atomic multi-face family installation (`IFontManager.installCustomFontFamily`, `UpdatableFontDir`, `FontController`) with Material 3 `FontCollectionPickerSheetTheme` bottom-sheet styling (`ThemeOverlay_Material3_DynamicColors_DayNight`), plus `Theme.Settings.Expressive` Material/AppCompat color attribute completion (`28e72466ec5`).

4. **XiaomiParts Suite & WCN3990 SoftAP Fix (`device/xiaomi/miatoll`, `hardware/interfaces`, `kernel/xiaomi/sm6250`)**
   - **Dynamic KCAL Display Color Calibration** with deferred neutral HSIC reset on disable in kernel.
   - **Hardware-Calibrated Anti-Flicker Mode** (`Regular` vs `Low light` WLED5 DC dimming + CABC lock).
   - **Vendor-Probed Display Resolution Switcher** (`qHD+` to `QHD+`, 15s auto-revert safety watchdog, QS tile).
   - **Expressive Clear Speaker** (dual 5s lower + upper speaker acoustic cleaner, QS tile, wired/USB headset guard).
   - **Wi-Fi Bridged AP / Hotspot Fix**: Disables unsupported non-DBS bridged SoftAP in `miatoll` `WifiOverlay` (`74b4767454`) and hardens `hardware/interfaces` Wi-Fi AIDL bridged AP creation failure cleanup with unit tests (`4cbec081a3`).

5. **System-Wide Rounded UI Overlays, Prebuilt 32-bit Audio HAL, Material 3 DolbyDaxUI v1.3, DeviceAsWebcam, Thermal & GMS Defaults (`device/xiaomi/miatoll`, `vendor/xiaomi/miatoll`, `vendor/dolby`)**
   - Product-level static RRO overlays (`MiatollRoundedFrameworks`, `MiatollRoundedSystemUI`, `MiatollRoundedSettings`, `MiatollRoundedLauncher`, `MiatollRoundedNexusLauncher`, `MiatollRoundedLawnchair`) plus missing `SM6250Frameworks` display rounded-corner defaults for smooth, non-sharp corners across Framework dialogs/popups/buttons, SystemUI/WM Shell, Settings/Personalizations, and all bundled launchers.
   - 32-bit prebuilt `audio.primary.atoll` HAL with `fakelogprint` shim, updated `mixer_paths_wcd937x.xml`, 24-bit profiles, and `vendor/dolby` v1.3 (`4063df04b0`) with Material 3 borderless cards, audio-route profile switching, bidirectional BT Spatial Audio sync, 3 EQ styles, and dB toggle.
   - `DeviceAsWebcam` UVC support (`DeviceAsWebcamMiatoll`), relaxed normal/camera thermal-engine setpoints, LTE+ 0 kHz threshold, and `WITH_GMS := true` default.

6. **Obsidian Kernel (Linux 4.14.357), Obsidian AI Engine, KazeSU v35071, Hideapps ABI v3, Stealth KPM & ObsidianStudio (`kernel/xiaomi/sm6250`, `KazeSU`, `KazeZygisk`, `ObsidianStudio`)**
   - Source-built **Obsidian** kernel (`clang-r547379`) with in-kernel **Obsidian AI (`sched/ai`)** real-time workload classifier, custom cpufreq governor suite, BPF JIT/hashtab & MGLRU reclaim fixes, calibrated skin/GPU thermal probes, and dmesg noise cleanup.
   - Native **ARM64 KPM (`0.14.0` / `CONFIG_KPM=y`)** + `obsidian_stealth.kpm`, **SUSFS v2.4.0**, **Hideapps SU ABI v3** (12 isolation layers, 64-app cloak limit, FUSE isolation, TracerPid mask, `/data/local/tmp` inode & SELinux stock type mask normalization), **KazeZygisk**, `adbroot` sanitization, and `kazesu-4.14-complete` CI patch suite.
   - Consolidated on [`FinalEditing/kernel_xiaomi_sm6250`](https://github.com/FinalEditing/kernel_xiaomi_sm6250/tree/kazesu) (`kazesu`), [`FinalEditing/KazeSU`](https://github.com/FinalEditing/KazeSU/tree/main) (`main`), [`FinalEditing/KazeZygisk`](https://github.com/FinalEditing/KazeZygisk/tree/main) (`main`), and companion app [`FinalEditing/ObsidianStudio`](https://github.com/FinalEditing/ObsidianStudio/tree/main) (`main`, `v1.0.0-Obsidian` – `v1.1.4-ObsidianAI`).

7. **OmniJaws AQI, Quick Tap (`ColumbusService`), SystemUIClocks & Screen Lock Summary (`frameworks/base`, `lineage-sdk`, `packages/apps/Settings`, `packages/apps/SystemUIClocks`)**
   - Added `OmniJawsClient` AQI/PM2.5/PM10 projections, Quick Tap broadcast/keys/WM hooks, `LMOClockCatalog` `R` import fix, and Knock Code summary identification.

8. **Core Bringup, RW EXT4, Bypass Charging, Flash Notification & Multi-Biometrics (2026-11-26 – 2026-11-28)**
   - RW EXT4 dynamic partitions (`device/xiaomi/miatoll`, `build/make`, `bootable/deprecated-ota`, `system/fs/fs_mgr`).
   - Hardware Bypass Charging (`BYPASS_VOTER`), Shield UI/QS tile, and live 1s Battery Information telemetry.
   - Universal Flash Notification customization, up to 25 fingerprints / 20 face templates, integrated MiuiCamera suite (`MiuiCamera`, `MIUIGallery`, `MIUIGalleryEditor`, `MiuiScanner`, `MiuiExtraPhoto`), Ghosuto Dialer Auto Redial, Google AI / Live Translate / Mosey, LMOFreeform, GameSpace & Sandbox.

---

## Quick Sync & Build Guide

### 1. Initialize RisingOS-Revived (Android 17)
```bash
repo init -u https://github.com/RisingOS-Revived/android -b seventeen --git-lfs
```

### 2. Clone the Unified Local Manifest
```bash
git clone -b seventeen https://github.com/FinalEditing/local_manifests.git .repo/local_manifests
```

### 3. Sync All Repositories
```bash
repo sync -c --no-clone-bundle --optimized-fetch --prune --force-sync -j$(nproc --all)
```

### 4. Build RisingOS 9 for `miatoll`
```bash
source build/envsetup.sh
riseup miatoll user
m bacon -j$(nproc --all)
```
*(Optional: add private release keys in `vendor/lineage-priv/keys/keys.mk`, or toggle `WITH_GMS := false` in `device/xiaomi/miatoll/lineage_miatoll.mk` for Vanilla builds.)*
