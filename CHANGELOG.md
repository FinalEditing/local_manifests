# Complete Commit Reference — FinalEditing (RisingOS 9 / Android 17 / Xiaomi Miatoll)

This document indexes all **63 atomic commits** across **23 modified repositories** (plus 2 mirrored upstream dependencies) hosted under [`FinalEditing`](https://github.com/FinalEditing). Every feature, fix, and upstream port is separated into its own clean, self-contained commit.

## Index by Repository

| Repository | Local Path | Branch | Commits |
| :--- | :--- | :---: | :---: |
| [`device_xiaomi_miatoll`](https://github.com/FinalEditing/device_xiaomi_miatoll/tree/17) | `device/xiaomi/miatoll` | `17` | 12 |
| [`kernel_xiaomi_sm6250`](https://github.com/FinalEditing/kernel_xiaomi_sm6250/tree/bakasu) | `kernel/xiaomi/sm6250` | `bakasu` | 1 |
| [`android_frameworks_base`](https://github.com/FinalEditing/android_frameworks_base/tree/seventeen) | `frameworks/base` | `seventeen` | 5 |
| [`android_lineage-sdk`](https://github.com/FinalEditing/android_lineage-sdk/tree/seventeen) | `lineage-sdk` | `seventeen` | 1 |
| [`android_packages_apps_Settings`](https://github.com/FinalEditing/android_packages_apps_Settings/tree/seventeen) | `packages/apps/Settings` | `seventeen` | 3 |
| [`android_packages_apps_LineageParts`](https://github.com/FinalEditing/android_packages_apps_LineageParts/tree/seventeen) | `packages/apps/LineageParts` | `seventeen` | 1 |
| [`android_packages_apps_Dialer`](https://github.com/FinalEditing/android_packages_apps_Dialer/tree/17) | `packages/apps/Dialer` | `17` | 2 |
| [`android_packages_apps_FaceUnlock`](https://github.com/FinalEditing/android_packages_apps_FaceUnlock/tree/seventeen) | `packages/apps/FaceUnlock` | `seventeen` | 1 |
| [`android_packages_apps_GameSpace`](https://github.com/FinalEditing/android_packages_apps_GameSpace/tree/seventeen) | `packages/apps/GameSpace` | `seventeen` | 11 |
| [`android_packages_apps_LMOFreeform`](https://github.com/FinalEditing/android_packages_apps_LMOFreeform/tree/seventeen) | `packages/apps/LMOFreeform` | `seventeen` | 3 |
| [`android_packages_apps_Sandbox`](https://github.com/FinalEditing/android_packages_apps_Sandbox/tree/seventeen) | `packages/apps/Sandbox` | `seventeen` | 4 |
| [`android_vendor_gms`](https://github.com/FinalEditing/android_vendor_gms/tree/seventeen) | `vendor/gms` | `seventeen` | 4 |
| [`android_vendor_lineage`](https://github.com/FinalEditing/android_vendor_lineage/tree/seventeen) | `vendor/lineage` | `seventeen` | 1 |
| [`android_vendor_pixel-style`](https://github.com/FinalEditing/android_vendor_pixel-style/tree/seventeen) | `vendor/pixel-style` | `seventeen` | 1 |
| [`android_vendor_rising`](https://github.com/FinalEditing/android_vendor_rising/tree/seventeen) | `vendor/rising` | `seventeen` | 1 |
| [`hardware_dolby`](https://github.com/FinalEditing/hardware_dolby/tree/16) | `hardware/dolby` | `16` | 2 |
| [`android_hardware_lineage_interfaces`](https://github.com/FinalEditing/android_hardware_lineage_interfaces/tree/lineage-24.0) | `hardware/lineage/interfaces` | `lineage-24.0` | 1 |
| [`android_hardware_xiaomi`](https://github.com/FinalEditing/android_hardware_xiaomi/tree/lineage-24.0) | `hardware/xiaomi` | `lineage-24.0` | 1 |
| [`android_device_xiaomi_miuicamera-miatoll`](https://github.com/FinalEditing/android_device_xiaomi_miuicamera-miatoll/tree/17) | `device/xiaomi/miuicamera-miatoll` | `17` | 3 |
| [`android_vendor_xiaomi_miuicamera-miatoll`](https://github.com/FinalEditing/android_vendor_xiaomi_miuicamera-miatoll/tree/17) | `vendor/xiaomi/miuicamera-miatoll` | `17` | 2 |
| [`android_bootable_deprecated-ota`](https://github.com/FinalEditing/android_bootable_deprecated-ota/tree/lineage-24.0) | `bootable/deprecated-ota` | `lineage-24.0` | 1 |
| [`android_build`](https://github.com/FinalEditing/android_build/tree/seventeen) | `build/make` | `seventeen` | 1 |
| [`android_system_fs_fs_mgr`](https://github.com/FinalEditing/android_system_fs_fs_mgr/tree/cnb) | `system/fs/fs_mgr` | `cnb` | 1 |

---

### [`FinalEditing/device_xiaomi_miatoll`](https://github.com/FinalEditing/device_xiaomi_miatoll/tree/17) — `device/xiaomi/miatoll` (`17`)

| # | Commit | Author | Subject |
| :-: | :--- | :--- | :--- |
| 1 | [`dd381c6`](https://github.com/FinalEditing/device_xiaomi_miatoll/commit/dd381c653e83a051d094ad252cd44ebf9630f6c5) | AbdoElbanaa | miatoll: Bringup for RisingOS 9 (Android 17) |
| 2 | [`53d7794`](https://github.com/FinalEditing/device_xiaomi_miatoll/commit/53d7794f8869dd61e0ef07ed4ec9a80e73242b63) | AbdoElbanaa | miatoll: Sync vendor security patch level with platform |
| 3 | [`7960a03`](https://github.com/FinalEditing/device_xiaomi_miatoll/commit/7960a03a24a89951e9c81b94b7e9186329fac6e6) | AbdoElbanaa | miatoll: Enable Mosey (Quick Share AirDrop) with nopauth |
| 4 | [`47f0c78`](https://github.com/FinalEditing/device_xiaomi_miatoll/commit/47f0c78190df9dbcd71537cb7a960006ae9e9fca) | AbdoElbanaa | miatoll: Inherit private release signing keys if present |
| 5 | [`08a177d`](https://github.com/FinalEditing/device_xiaomi_miatoll/commit/08a177df6f423692fedc1950ca58fb19c0674517) | AbdoElbanaa | miatoll: Configure EXT4 read-write dynamic partitions and drop AVB on logical partitions |
| 6 | [`ce956f3`](https://github.com/FinalEditing/device_xiaomi_miatoll/commit/ce956f34aed81baec6bc6c87c57f51815e139190) | AbdoElbanaa | miatoll: Switch to TimeKeep and drop legacy Qualcomm time_daemon |
| 7 | [`452d9ed`](https://github.com/FinalEditing/device_xiaomi_miatoll/commit/452d9ed19ae2c8c067d1f7f2c773e60105ca5415) | AbdoElbanaa | miatoll: Update overlays for RisingOS 9 and Android 17 |
| 8 | [`f109fbe`](https://github.com/FinalEditing/device_xiaomi_miatoll/commit/f109fbec65530b6034a9602511eb3c96c820dfd3) | AbdoElbanaa | miatoll: Support up to 25 fingerprints and 20 face templates |
| 9 | [`cbfcbe0`](https://github.com/FinalEditing/device_xiaomi_miatoll/commit/cbfcbe08205a7cc7e8bbf775f7f104997a4c6ef5) | AbdoElbanaa | miatoll: Add kernel-agnostic KCAL display calibration (XiaomiParts) |
| 10 | [`b20bba5`](https://github.com/FinalEditing/device_xiaomi_miatoll/commit/b20bba5991ad4b43560280026b492f643ed04d47) | AbdoElbanaa | miatoll: Enable hardware Bypass Charging and live battery telemetry permissions |
| 11 | [`e79b25a`](https://github.com/FinalEditing/device_xiaomi_miatoll/commit/e79b25a70e7d01dfba6979e97b851df6777a0784) | AbdoElbanaa | miatoll: Add fakelogprint audio shim |
| 12 | [`1548637`](https://github.com/FinalEditing/device_xiaomi_miatoll/commit/1548637972dbecc8368ef41ccf0998ebfd56361f) | AbdoElbanaa | miatoll: Integrate Ghosuto Dolby Atmos (32+64-bit) audio and VINTF config |

---

### [`FinalEditing/kernel_xiaomi_sm6250`](https://github.com/FinalEditing/kernel_xiaomi_sm6250/tree/bakasu) — `kernel/xiaomi/sm6250` (`bakasu`)

| # | Commit | Author | Subject |
| :-: | :--- | :--- | :--- |
| 1 | [`259f29c21`](https://github.com/FinalEditing/kernel_xiaomi_sm6250/commit/259f29c216296b72712c7f90ba8c79564340785a) | AbdoElbanaa | power: supply: qcom: Implement hardware Bypass Charging via BYPASS_VOTER |

---

### [`FinalEditing/android_frameworks_base`](https://github.com/FinalEditing/android_frameworks_base/tree/seventeen) — `frameworks/base` (`seventeen`)

| # | Commit | Author | Subject |
| :-: | :--- | :--- | :--- |
| 1 | [`36ed3679a906`](https://github.com/FinalEditing/android_frameworks_base/commit/36ed3679a906612c42171d1fe51221d48100e254) | AbdoElbanaa | SystemUI: Add BubbleLauncherService and expose Bubbles binder for LMOFreeform |
| 2 | [`c043ad1a0093`](https://github.com/FinalEditing/android_frameworks_base/commit/c043ad1a0093ae4acacc1c55bf8f18fc93cfca9f) | AbdoElbanaa | PixelPropsUtils: Enable Mosey Pixel spoofing and guard DroidGuard process |
| 3 | [`5d720a70e43c`](https://github.com/FinalEditing/android_frameworks_base/commit/5d720a70e43c17faf5ff9f3be8d113e89901b44c) | AbdoElbanaa | DeviceConfigUtils: Fix property locking/filtering and add Pixel AI spoof targets |
| 4 | [`948c6cf8e311`](https://github.com/FinalEditing/android_frameworks_base/commit/948c6cf8e311e8e0f8e6c7e247ce31f290e16337) | AbdoElbanaa | biometrics: Support up to 25 fingerprints and 20 face templates per user |
| 5 | [`7c1d18cf832d`](https://github.com/FinalEditing/android_frameworks_base/commit/7c1d18cf832d951f50c9855c0af3f87c2165e5db) | AbdoElbanaa | wm: Preserve charging control state and respect manual bypass in GameStateDispatcher |

---

### [`FinalEditing/android_lineage-sdk`](https://github.com/FinalEditing/android_lineage-sdk/tree/seventeen) — `lineage-sdk` (`seventeen`)

| # | Commit | Author | Subject |
| :-: | :--- | :--- | :--- |
| 1 | [`ba000323`](https://github.com/FinalEditing/android_lineage-sdk/commit/ba000323323d35165ed912291085fa88308aecaf) | AbdoElbanaa | lineage-sdk: Add manual Bypass Charging setting and HealthInterface API |

---

### [`FinalEditing/android_packages_apps_Settings`](https://github.com/FinalEditing/android_packages_apps_Settings/tree/seventeen) — `packages/apps/Settings` (`seventeen`)

| # | Commit | Author | Subject |
| :-: | :--- | :--- | :--- |
| 1 | [`cbaf96a605f`](https://github.com/FinalEditing/android_packages_apps_Settings/commit/cbaf96a605f1271906d63fb22ad7852236ab4754) | AbdoElbanaa | Settings: Support multi-face management (up to 20) and 25 fingerprint enrollments |
| 2 | [`5b86b190dfe`](https://github.com/FinalEditing/android_packages_apps_Settings/commit/5b86b190dfe7ae8443f10673a3d9376eb276e5c3) | AbdoElbanaa | Settings: Revamp Battery Information with live 1s hardware telemetry |
| 3 | [`2bea24c1575`](https://github.com/FinalEditing/android_packages_apps_Settings/commit/2bea24c1575575dd7017dfea80d2582908caaa86) | AbdoElbanaa | Settings: Add manual Bypass Charging toggle in Battery settings |

---

### [`FinalEditing/android_packages_apps_LineageParts`](https://github.com/FinalEditing/android_packages_apps_LineageParts/tree/seventeen) — `packages/apps/LineageParts` (`seventeen`)

| # | Commit | Author | Subject |
| :-: | :--- | :--- | :--- |
| 1 | [`88cbcff`](https://github.com/FinalEditing/android_packages_apps_LineageParts/commit/88cbcff64f58162cf7502ab66333956315dbf874) | AbdoElbanaa | LineageParts: Clamp charging limit slider to valid range [70, 100] |

---

### [`FinalEditing/android_packages_apps_Dialer`](https://github.com/FinalEditing/android_packages_apps_Dialer/tree/17) — `packages/apps/Dialer` (`17`)

| # | Commit | Author | Subject |
| :-: | :--- | :--- | :--- |
| 1 | [`36a3ce486`](https://github.com/FinalEditing/android_packages_apps_Dialer/commit/36a3ce486b3aba0f7b34c98f46b818067eec9a58) | AbdoElbanaa | Dialer: Disambiguate ContentProvider authorities to coexist with GoogleDialer |
| 2 | [`0fee0c62d`](https://github.com/FinalEditing/android_packages_apps_Dialer/commit/0fee0c62d56b667257c0687a4fe80bd19c6102c4) | AbdoElbanaa | Dialer: Implement advanced Auto Redial engine and Material 3 Expressive UI |

---

### [`FinalEditing/android_packages_apps_FaceUnlock`](https://github.com/FinalEditing/android_packages_apps_FaceUnlock/tree/seventeen) — `packages/apps/FaceUnlock` (`seventeen`)

| # | Commit | Author | Subject |
| :-: | :--- | :--- | :--- |
| 1 | [`7420d8f`](https://github.com/FinalEditing/android_packages_apps_FaceUnlock/commit/7420d8f35295d822d30774c8eb456175d03fa4e4) | AbdoElbanaa | FaceUnlock: Support multi-face enrollment and management (up to 20 templates) |

---

### [`FinalEditing/android_packages_apps_GameSpace`](https://github.com/FinalEditing/android_packages_apps_GameSpace/tree/seventeen) — `packages/apps/GameSpace` (`seventeen`)

| # | Commit | Author | Subject |
| :-: | :--- | :--- | :--- |
| 1 | [`bed2e07`](https://github.com/FinalEditing/android_packages_apps_GameSpace/commit/bed2e079b7356faa2f3f20780dd30c42c231afbf) | Saikrishna1504 | GameSpace: Introduce Custom Crosshair Overlay |
| 2 | [`b029934`](https://github.com/FinalEditing/android_packages_apps_GameSpace/commit/b029934a61f0c2dc1362c176100a58ba3c1d012b) | Saikrishna1504 | GameSpace: Introduce Music Player Controller |
| 3 | [`930cf20`](https://github.com/FinalEditing/android_packages_apps_GameSpace/commit/930cf200541ec87d61f81566f5e4baacc96d158c) | Saikrishna1504 | GameSpace: Add sliding caller name HUD to CallOverlay |
| 4 | [`f9badd3`](https://github.com/FinalEditing/android_packages_apps_GameSpace/commit/f9badd329684ca0bcfb8a4d1f450944ad01afd1c) | Saikrishna1504 | GameSpace: Fix background FPS graph tracking when panel is minimized |
| 5 | [`0c71bc0`](https://github.com/FinalEditing/android_packages_apps_GameSpace/commit/0c71bc098649a0b66600d4d4f1202e6a71421860) | Ghosuto | GameSpace: Redesign settings with Material 3 Expressive Compose UI |
| 6 | [`3ececa9`](https://github.com/FinalEditing/android_packages_apps_GameSpace/commit/3ececa9bb6c50848b50fae75f128dead65db917f) | Ghosuto | Disable in-game music controller by default |
| 7 | [`dd45ea7`](https://github.com/FinalEditing/android_packages_apps_GameSpace/commit/dd45ea7312047fec39ae5f82e8f7349a7e388e1f) | Ghosuto | Use brighter card background |
| 8 | [`548af86`](https://github.com/FinalEditing/android_packages_apps_GameSpace/commit/548af865ecb54ce6992d7cd2e796c0151db3424f) | Ghosuto | Fix bottom sheet bounce on excessive dragging |
| 9 | [`905f7ae`](https://github.com/FinalEditing/android_packages_apps_GameSpace/commit/905f7aeaf59cd690730158383cbe633b827abb11) | ali-nasiri-80 | Gamespace: Disable in-game statusbar DT2S |
| 10 | [`663cffa`](https://github.com/FinalEditing/android_packages_apps_GameSpace/commit/663cffa87169d232073c539db66183814acdfe57) | Ghosuto | Add screen recording button to expanded game bar |
| 11 | [`76d14ef`](https://github.com/FinalEditing/android_packages_apps_GameSpace/commit/76d14ef890e725d6863036f0f56b1103183609d8) | Pranav Vashi | GameSpace: Enable R8 optimization and drop unused libs |

---

### [`FinalEditing/android_packages_apps_LMOFreeform`](https://github.com/FinalEditing/android_packages_apps_LMOFreeform/tree/seventeen) — `packages/apps/LMOFreeform` (`seventeen`)

| # | Commit | Author | Subject |
| :-: | :--- | :--- | :--- |
| 1 | [`4e38e44`](https://github.com/FinalEditing/android_packages_apps_LMOFreeform/commit/4e38e4431d25a44b364982cfe2a28a74c94423b9) | AbdoElbanaa | LMOFreeform: Add native/LMO freeform launch mode switch (default LMO) |
| 2 | [`78a8c13`](https://github.com/FinalEditing/android_packages_apps_LMOFreeform/commit/78a8c13d10e08d93bdaf283aee71c7a43f4c55d4) | AbdoElbanaa | LMOFreeform: Adopt edge-to-edge fullscreen pill design and gesture/button controls |
| 3 | [`fe25d4d`](https://github.com/FinalEditing/android_packages_apps_LMOFreeform/commit/fe25d4da09a950e5e004f26ad090d155fc4c0590) | AbdoElbanaa | sidebar: Update for Android 17 with Bubble launch popup, Room v6, gaming observer, and auto-hide |

---

### [`FinalEditing/android_packages_apps_Sandbox`](https://github.com/FinalEditing/android_packages_apps_Sandbox/tree/seventeen) — `packages/apps/Sandbox` (`seventeen`)

| # | Commit | Author | Subject |
| :-: | :--- | :--- | :--- |
| 1 | [`9993ac5`](https://github.com/FinalEditing/android_packages_apps_Sandbox/commit/9993ac54c85f5663ab1c64fcd8e1bc7a08274659) | Ghosuto | sandbox: Fix spoof toggle updates and backup restoration |
| 2 | [`554a8eb`](https://github.com/FinalEditing/android_packages_apps_Sandbox/commit/554a8eb415021a0a1b1356b31edc3dcf9a14e395) | Ghosuto | sandbox: Fix crash when app list partitions are empty |
| 3 | [`604a587`](https://github.com/FinalEditing/android_packages_apps_Sandbox/commit/604a587d4e4dab574a1d486e6d219e7e68979248) | Sanjivns | sandbox: Do not tear the app down when the auth screen pauses |
| 4 | [`f22878b`](https://github.com/FinalEditing/android_packages_apps_Sandbox/commit/f22878bd5c57a1f6c9314079810df959219d2f80) | Sanjivns | Sandbox: Use a regular window for the prompt on secondary displays |

---

### [`FinalEditing/android_vendor_gms`](https://github.com/FinalEditing/android_vendor_gms/tree/seventeen) — `vendor/gms` (`seventeen`)

| # | Commit | Author | Subject |
| :-: | :--- | :--- | :--- |
| 1 | [`c882ac3`](https://github.com/FinalEditing/android_vendor_gms/commit/c882ac37dc3c62c088f22f2acb44317ebe7ec0fc) | AbdoElbanaa | gms: Enable Pixel experience feature overlays by default for all devices |
| 2 | [`f962850`](https://github.com/FinalEditing/android_vendor_gms/commit/f962850962eb5517ea68706727bc961658aea6cf) | AbdoElbanaa | gms: Enable full Google AI, Live Translate, and AiAi/Velvet permissions |
| 3 | [`1bb6d65`](https://github.com/FinalEditing/android_vendor_gms/commit/1bb6d65473ae9f8f1102f2300a0d303551df1825) | AbdoElbanaa | gms: Allow AOSP/Ghosuto Dialer to coexist with GoogleDialer |
| 4 | [`dd1727b`](https://github.com/FinalEditing/android_vendor_gms/commit/dd1727bffd1d432f38236999f234feb0a420fcae) | AbdoElbanaa | gms: Deny ACCESS_CONTEXT_HUB for com.google.android.as to fix CHRE crashes |

---

### [`FinalEditing/android_vendor_lineage`](https://github.com/FinalEditing/android_vendor_lineage/tree/seventeen) — `vendor/lineage` (`seventeen`)

| # | Commit | Author | Subject |
| :-: | :--- | :--- | :--- |
| 1 | [`2a34eef9`](https://github.com/FinalEditing/android_vendor_lineage/commit/2a34eef9cf6db038f5e7cfbde18e1e355d655007) | AbdoElbanaa | overlay: Enable Google AI, Live Translate, and Pixel DeviceConfig flags |

---

### [`FinalEditing/android_vendor_pixel-style`](https://github.com/FinalEditing/android_vendor_pixel-style/tree/seventeen) — `vendor/pixel-style` (`seventeen`)

| # | Commit | Author | Subject |
| :-: | :--- | :--- | :--- |
| 1 | [`a4af881`](https://github.com/FinalEditing/android_vendor_pixel-style/commit/a4af8818be327fcf00a1e7fa9bbd0be9967485ed) | AbdoElbanaa | pixel-style: Enable Pixel AI, Live Translate, and smart features overlays |

---

### [`FinalEditing/android_vendor_rising`](https://github.com/FinalEditing/android_vendor_rising/tree/seventeen) — `vendor/rising` (`seventeen`)

| # | Commit | Author | Subject |
| :-: | :--- | :--- | :--- |
| 1 | [`df0af83f`](https://github.com/FinalEditing/android_vendor_rising/commit/df0af83f6267553fd445d444911421d8d417abca) | AbdoElbanaa | overlays: Sync Pixel AI and AiAi DeviceConfig flags |

---

### [`FinalEditing/hardware_dolby`](https://github.com/FinalEditing/hardware_dolby/tree/16) — `hardware/dolby` (`16`)

| # | Commit | Author | Subject |
| :-: | :--- | :--- | :--- |
| 1 | [`d9ffbf2`](https://github.com/FinalEditing/hardware_dolby/commit/d9ffbf2976a1f7070b8fea3aa5be6493b35a9e89) | AbdoElbanaa | dolby: Guard duplicate SEPolicy and VINTF declarations in dolby.mk |
| 2 | [`7d3632c`](https://github.com/FinalEditing/hardware_dolby/commit/7d3632c10e443382de2b5b46782b34af22e06288) | AbdoElbanaa | dolby: Add 32-bit vendor libs for hybrid 32+64-bit audio HAL support |

---

### [`FinalEditing/android_hardware_lineage_interfaces`](https://github.com/FinalEditing/android_hardware_lineage_interfaces/tree/lineage-24.0) — `hardware/lineage/interfaces` (`lineage-24.0`)

| # | Commit | Author | Subject |
| :-: | :--- | :--- | :--- |
| 1 | [`094419f`](https://github.com/FinalEditing/android_hardware_lineage_interfaces/commit/094419f633aaea8caac816575dc092aa7672162a) | AbdoElbanaa | biometrics: fingerprint: Support configurable max_enrollments_per_user (default 25) |

---

### [`FinalEditing/android_hardware_xiaomi`](https://github.com/FinalEditing/android_hardware_xiaomi/tree/lineage-24.0) — `hardware/xiaomi` (`lineage-24.0`)

| # | Commit | Author | Subject |
| :-: | :--- | :--- | :--- |
| 1 | [`cd66f9e`](https://github.com/FinalEditing/android_hardware_xiaomi/commit/cd66f9e887f98585690f910fad4b12683c57175d) | AbdoElbanaa | aidl: fingerprint: Support configurable max_enrollments_per_user (default 25) |

---

### [`FinalEditing/android_device_xiaomi_miuicamera-miatoll`](https://github.com/FinalEditing/android_device_xiaomi_miuicamera-miatoll/tree/17) — `device/xiaomi/miuicamera-miatoll` (`17`)

| # | Commit | Author | Subject |
| :-: | :--- | :--- | :--- |
| 1 | [`e3b5412`](https://github.com/FinalEditing/android_device_xiaomi_miuicamera-miatoll/commit/e3b54128fb1ae27ee162737ba46536db021055aa) | AbdoElbanaa | miuicamera-miatoll: Update proprietary-files for 38 isolated MiuiCamera libs and MIUI apps |
| 2 | [`ea4494e`](https://github.com/FinalEditing/android_device_xiaomi_miuicamera-miatoll/commit/ea4494edd8ef867abe7a1a68cee17386986415f6) | AbdoElbanaa | miuicamera-miatoll: Add permissions, sysconfig, and allowlist for MIUI camera & gallery suite |
| 3 | [`16f50f4`](https://github.com/FinalEditing/android_device_xiaomi_miuicamera-miatoll/commit/16f50f4ea5bc4b3b9ae025a65909dd4b254243a3) | AbdoElbanaa | miuicamera-miatoll: Fix platform_app sepolicy neverallow and allow camera data map |

---

### [`FinalEditing/android_vendor_xiaomi_miuicamera-miatoll`](https://github.com/FinalEditing/android_vendor_xiaomi_miuicamera-miatoll/tree/17) — `vendor/xiaomi/miuicamera-miatoll` (`17`)

| # | Commit | Author | Subject |
| :-: | :--- | :--- | :--- |
| 1 | [`7dc0fa2`](https://github.com/FinalEditing/android_vendor_xiaomi_miuicamera-miatoll/commit/7dc0fa2fc0731136c6c381aa84850caf123255d6) | AbdoElbanaa | miuicamera-miatoll: Update MiuiCamera/ExtraPhoto blobs and isolate 38 native libs with SNPE DSP |
| 2 | [`1409ee1`](https://github.com/FinalEditing/android_vendor_xiaomi_miuicamera-miatoll/commit/1409ee108b452d53396a352d35f53346cd300c3e) | AbdoElbanaa | miuicamera-miatoll: Add MIUIGallery, MIUIGalleryEditor, and MiuiScanner with Git LFS |

---

### [`FinalEditing/android_bootable_deprecated-ota`](https://github.com/FinalEditing/android_bootable_deprecated-ota/tree/lineage-24.0) — `bootable/deprecated-ota` (`lineage-24.0`)

| # | Commit | Author | Subject |
| :-: | :--- | :--- | :--- |
| 1 | [`eb3741d`](https://github.com/FinalEditing/android_bootable_deprecated-ota/commit/eb3741dd8856a373b590156f70cdb440fe914c8e) | AbdoElbanaa | updater: Drop LP_PARTITION_ATTR_READONLY for RW dynamic partitions |

---

### [`FinalEditing/android_build`](https://github.com/FinalEditing/android_build/tree/seventeen) — `build/make` (`seventeen`)

| # | Commit | Author | Subject |
| :-: | :--- | :--- | :--- |
| 1 | [`751b902`](https://github.com/FinalEditing/android_build/commit/751b90232f85c388747c71975957bd0e7d3d224b) | AbdoElbanaa | releasetools: Drop readonly attribute when building super image for RW partitions |

---

### [`FinalEditing/android_system_fs_fs_mgr`](https://github.com/FinalEditing/android_system_fs_fs_mgr/tree/cnb) — `system/fs/fs_mgr` (`cnb`)

| # | Commit | Author | Subject |
| :-: | :--- | :--- | :--- |
| 1 | [`9375607`](https://github.com/FinalEditing/android_system_fs_fs_mgr/commit/9375607f6603d9124e51a46b9972f79d1708f25d) | AbdoElbanaa | fs_mgr: Force dynamic logical partitions writable in dm-linear |
