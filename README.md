# FinalEditing — RisingOS 9 (Android 17) Local Manifests (`2026-11-28`)

Complete, reproducible local manifest and reference repository for **Xiaomi Miatoll (SM6250 / Snapdragon 720G)** built on **RisingOS-Revived 9 (Android 17)** — dated snapshot **`2026-11-28`**.

All **70 atomic commits** across **22 modified repositories** (plus **2 clean upstream mirrors**) are published on dedicated dated branches (`*-2026-11-28`) so prior branches remain fully preserved.

See [`CHANGELOG.md`](./CHANGELOG.md) for the complete repository-by-repository table and direct commit links.

---

## Key Features Included (`2026-11-28`)

1. **AndroidOne-Experience Miatoll Base + RisingOS 9 Bringup (`device/xiaomi/miatoll`, `vendor/xiaomi/miatoll`)**
   - Clean `lineage_miatoll` bringup with source-built kernel (`kernel/xiaomi/sm6250`), synced `VENDOR_SECURITY_PATCH`, `CameraProviderExtension` torch control, `fakelogprint` shim, FaceDetectpp/libfacedet blob fixups, and complete RisingOS 9 / LineageOS 24 overlays.
2. **RW-Capable EXT4 Dynamic Partitions (`device/xiaomi/miatoll`, `build/make`, `bootable/deprecated-ota`, `system/fs/fs_mgr`)**
   - Full read-write EXT4 dynamic partitions (`BOARD_EXT4_SHARE_DUP_BLOCKS=false`, non-readonly super image & dm-linear flags, AVB flags dropped in `fstab.qcom` & `fstab.recovery`).
3. **KazeSU v1.0.1 + SUSFS v2.4.0 + Hideapps SU Stealth Suite (`kernel/xiaomi/sm6250`, `kernel/xiaomi/sm6250/KernelSU`)**
   - Linux 4.14 (SM6250) manual-hook KazeSU v1.0.1+ upgrade with full SUSFS v2.4.0, Cambyses v0.7.2 WALT scheduler, kcompressd v0.5, zram slot unlock optimization, and hardware Bypass Charging (`BYPASS_VOTER`).
   - Full **Hideapps SU** per-UID stealth architecture across kernel (`hideapps.c`/`hideapps.h`, procfs pid/cmdline/mounts, SUSFS, 4.14 SELinux avc/hooks/selinuxfs), `ksud` CLI/IPC, and KazeSU Manager UI (Material 3 & Miuix, JNI bridge, ViewModel, EN/AR strings, unit tests).
4. **Hardware Bypass Charging Shield, QS Tile & Live Battery Telemetry (`lineage-sdk`, `frameworks/base`, `packages/apps/Settings`, `device/xiaomi/miatoll`)**
   - Live `lineage_bypass_charging_active` state published from `ChargingControlController` to SystemUI & Settings.
   - Battery icon **Shield badge** in status bar / unified battery composable, dedicated lockscreen indication, and **Bypass Charging** Quick Settings tile (EN/AR).
   - Expanded **Battery Information** with 1s live hardware telemetry (`VPH_PWR`, direct system load, BMS ETA, USB-PD contract, Type-C port/moisture, thermal throttling & IC health, JEITA/step/FFC protections, authenticity/aging, raw SOC, nominal ESR).
5. **Flash Notification Customization (`frameworks/base`, `packages/apps/Settings`)**
   - Universal Flash Notification Customization under Notifications and Flash Notifications: pulse count, speed presets, frequency (pulses/sec), custom on/off durations (ms), torch strength, call & alarm flash speed, live previews, exact custom values dialog, reset action, EN/AR localization, and unit/Robolectric tests.
6. **Integrated MiuiCamera Suite (`device/xiaomi/miatoll`, `vendor/xiaomi/miatoll`)**
   - Unified `MiuiCamera`, `MIUIGallery`, `MIUIGalleryEditor`, `MiuiScanner`, `MiuiExtraPhoto`, `miui-gson`/`miui-stat` shared libs, private native libraries, updated JNI blobs + `libSNPE.so` public library, complete privapp/default-permissions/hiddenapi/sysconfig XMLs, and Android 17 SEPolicy.
7. **XiaomiParts Dynamic KCAL Display Color Calibration (`device/xiaomi/miatoll`)**
   - Material 3 Expressive KCAL calibration app, presets, live preview, Quick Settings tile, boot restoration, EN/AR strings, ueventd & `sysfs_kcal` SEPolicy.
8. **Multi-Biometrics: Up to 25 Fingerprints & 20 Face Templates (`hardware/xiaomi`, `hardware/lineage/interfaces`, `frameworks/base`, `packages/apps/FaceUnlock`, `packages/apps/Settings`)**
   - Plus `DSPVolumeSynchronizer` in `hardware/xiaomi`.
9. **Dolby Atmos v1.3 (`vendor/dolby`), Ghosuto Dialer Auto Redial (`packages/apps/Dialer`), Google AI / Live Translate / Mosey (`vendor/gms`, `vendor/lineage`, `vendor/pixel-style`, `vendor/rising`), LMOFreeform, GameSpace & Sandbox**.

---

## Quick Sync & Build Guide (`2026-11-28` Snapshot)

### 1. Initialize RisingOS-Revived (Android 17)
```bash
repo init -u https://github.com/RisingOS-Revived/android -b seventeen --git-lfs
```

### 2. Clone this Dated Local Manifest Branch
```bash
git clone -b seventeen-2026-11-28 https://github.com/FinalEditing/local_manifests.git .repo/local_manifests
```

### 3. Sync All Sources (including `kernel/xiaomi/sm6250/KernelSU` & `vendor/dolby`)
```bash
repo sync -c --no-clone-bundle --optimized-fetch --prune --force-sync -j$(nproc --all)
```

### 4. Security & Exclusions
- Private signing keys (`vendor/lineage-priv/keys/*.pk8`) are intentionally excluded from public repositories (`lineage_miatoll.mk` uses `inherit-product-if-exists`).
- Server-local build hooks (`build/soong/ui/build/config.go` SRA ninja) and auto-generated OTA JSON (`vendor/official_devices/OTA/device/VANILLA/miatoll.json`) are intentionally excluded.
- Prebuilt kernel flashable zips and built APKs are excluded from git source history.
