# Complete Commit Reference — FinalEditing (Unified Android 17)

This canonical branch (`seventeen`) indexes all **179 custom/ported atomic commits** across **30 modified manifest repositories**, **5 Material 3 `DolbyDaxUI` sync commits** in [`FinalEditing/vendor_dolby`](https://github.com/FinalEditing/vendor_dolby/tree/v1.3), and the clean [`android_hardware_sony_timekeep`](https://github.com/FinalEditing/android_hardware_sony_timekeep/tree/lineage-24.0) upstream mirror (**32 repositories total** in [`miatoll.xml`](./miatoll.xml)) hosted under [`FinalEditing`](https://github.com/FinalEditing) on each repository's single canonical branch, alongside the standalone [`FinalEditing/ObsidianStudio`](https://github.com/FinalEditing/ObsidianStudio/tree/main) companion app (7 commits) and synchronized kernel mirrors.

## Index by Repository

| Repository | Local Path | Branch | Commits | HEAD |
| :--- | :--- | :---: | :---: | :--- |
| [`device_xiaomi_miatoll`](https://github.com/FinalEditing/device_xiaomi_miatoll/tree/17) | `device/xiaomi/miatoll` | `17` | 21 | [`fd4c41e50a`](https://github.com/FinalEditing/device_xiaomi_miatoll/commit/fd4c41e50ad1b5361381f7477e06e90129bd4524) |
| [`vendor_xiaomi_miatoll`](https://github.com/FinalEditing/vendor_xiaomi_miatoll/tree/17) | `vendor/xiaomi/miatoll` | `17` | 3 | [`71b9e03078`](https://github.com/FinalEditing/vendor_xiaomi_miatoll/commit/71b9e03078e6f3a44419eef3d0a4ed327d4c56fc) |
| [`kernel_xiaomi_sm6250`](https://github.com/FinalEditing/kernel_xiaomi_sm6250/tree/kazesu) | `kernel/xiaomi/sm6250` | `kazesu` | 29 | [`ff29e71d2b`](https://github.com/FinalEditing/kernel_xiaomi_sm6250/commit/ff29e71d2bb95362af6b3a1d61e701e88f42db3f) |
| [`KazeSU`](https://github.com/FinalEditing/KazeSU/tree/main) | `kernel/xiaomi/sm6250/KernelSU` | `main` | 10 | [`d69b560f03`](https://github.com/FinalEditing/KazeSU/commit/d69b560f0392eef666760868cea94ee298aab0b9) |
| [`KazeZygisk`](https://github.com/FinalEditing/KazeZygisk/tree/main) | `kernel/xiaomi/sm6250/KernelSU/external/BuiltZygisk` | `main` | 1 | [`650566559e`](https://github.com/FinalEditing/KazeZygisk/commit/650566559e8d6c02f9a1e628a82ebbc1f9544bf8) |
| [`android_frameworks_base`](https://github.com/FinalEditing/android_frameworks_base/tree/seventeen) | `frameworks/base` | `seventeen` | 33 | [`1d7d5d4a55`](https://github.com/FinalEditing/android_frameworks_base/commit/1d7d5d4a55f534eea21f210d1004d98bd1cb4f46) |
| [`android_lineage-sdk`](https://github.com/FinalEditing/android_lineage-sdk/tree/seventeen) | `lineage-sdk` | `seventeen` | 3 | [`c6e7990968`](https://github.com/FinalEditing/android_lineage-sdk/commit/c6e7990968bff0063e52e780173dcd8fe917d585) |
| [`android_packages_apps_LockStyles`](https://github.com/FinalEditing/android_packages_apps_LockStyles/tree/seventeen) | `packages/apps/LockStyles` | `seventeen` | 19 | [`8f1af92565`](https://github.com/FinalEditing/android_packages_apps_LockStyles/commit/8f1af92565e32ce463d832ab9f7c395aefd9f272) |
| [`android_packages_apps_Launcher3`](https://github.com/FinalEditing/android_packages_apps_Launcher3/tree/seventeen) | `packages/apps/Launcher3` | `seventeen` | 3 | [`a40b5f30fd`](https://github.com/FinalEditing/android_packages_apps_Launcher3/commit/a40b5f30fd83b38f01b4e829ce1d44688ede5d08) |
| [`android_packages_apps_Settings`](https://github.com/FinalEditing/android_packages_apps_Settings/tree/seventeen) | `packages/apps/Settings` | `seventeen` | 10 | [`5a8c34e2c2`](https://github.com/FinalEditing/android_packages_apps_Settings/commit/5a8c34e2c2a0df7b79fc52733f72ddc47b400ba1) |
| [`android_packages_apps_Personalizations`](https://github.com/FinalEditing/android_packages_apps_Personalizations/tree/seventeen) | `packages/apps/Personalizations` | `seventeen` | 6 | [`e38cdfd498`](https://github.com/FinalEditing/android_packages_apps_Personalizations/commit/e38cdfd49800d594e47a5433859ba1307c95ea7b) |
| [`android_packages_apps_VendorSupport`](https://github.com/FinalEditing/android_packages_apps_VendorSupport/tree/seventeen) | `packages/apps/VendorSupport` | `seventeen` | 4 | [`c793532474`](https://github.com/FinalEditing/android_packages_apps_VendorSupport/commit/c793532474e42732bd1f4888c68d8873d7438757) |
| [`packages_apps_SystemUIClocks`](https://github.com/FinalEditing/packages_apps_SystemUIClocks/tree/cnb) | `packages/apps/SystemUIClocks` | `cnb` | 1 | [`4b2aece2b5`](https://github.com/FinalEditing/packages_apps_SystemUIClocks/commit/4b2aece2b54c857b56bb268d0520c522ab5b6ec6) |
| [`android_packages_apps_LineageParts`](https://github.com/FinalEditing/android_packages_apps_LineageParts/tree/seventeen) | `packages/apps/LineageParts` | `seventeen` | 1 | [`5e35f34fb6`](https://github.com/FinalEditing/android_packages_apps_LineageParts/commit/5e35f34fb627354d0c5cc8edbb572ce74e2c7f1d) |
| [`android_packages_apps_Dialer`](https://github.com/FinalEditing/android_packages_apps_Dialer/tree/17) | `packages/apps/Dialer` | `17` | 3 | [`6c735d0195`](https://github.com/FinalEditing/android_packages_apps_Dialer/commit/6c735d019538f9541c7b1cad1903bfb371c4d276) |
| [`android_packages_apps_FaceUnlock`](https://github.com/FinalEditing/android_packages_apps_FaceUnlock/tree/seventeen) | `packages/apps/FaceUnlock` | `seventeen` | 1 | [`c9270bfc0b`](https://github.com/FinalEditing/android_packages_apps_FaceUnlock/commit/c9270bfc0b3103fe336f266a7223dfd33ed9c6a2) |
| [`android_packages_apps_GameSpace`](https://github.com/FinalEditing/android_packages_apps_GameSpace/tree/seventeen) | `packages/apps/GameSpace` | `seventeen` | 10 | [`5e9e0a6f26`](https://github.com/FinalEditing/android_packages_apps_GameSpace/commit/5e9e0a6f26b96e4558b83fd0972d4178677612f8) |
| [`android_packages_apps_LMOFreeform`](https://github.com/FinalEditing/android_packages_apps_LMOFreeform/tree/seventeen) | `packages/apps/LMOFreeform` | `seventeen` | 4 | [`812ef92012`](https://github.com/FinalEditing/android_packages_apps_LMOFreeform/commit/812ef92012160d8ac8fe5080a7926480df851339) |
| [`android_packages_apps_Sandbox`](https://github.com/FinalEditing/android_packages_apps_Sandbox/tree/seventeen) | `packages/apps/Sandbox` | `seventeen` | 2 | [`30f71ed9c8`](https://github.com/FinalEditing/android_packages_apps_Sandbox/commit/30f71ed9c89e5422e055680698081460ad7eac13) |
| [`android_vendor_gms`](https://github.com/FinalEditing/android_vendor_gms/tree/seventeen) | `vendor/gms` | `seventeen` | 4 | [`9ec6b2be57`](https://github.com/FinalEditing/android_vendor_gms/commit/9ec6b2be57137aeb90d5e12b0bf89b1f1ba2b2d8) |
| [`android_vendor_google_apps_SettingsGoogle`](https://github.com/FinalEditing/android_vendor_google_apps_SettingsGoogle/tree/seventeen) | `vendor/google/apps/SettingsGoogle` | `seventeen` | 1 | [`79ca47d628`](https://github.com/FinalEditing/android_vendor_google_apps_SettingsGoogle/commit/79ca47d628af829c7287aa0ad244dbeb51e655cd) |
| [`android_vendor_lineage`](https://github.com/FinalEditing/android_vendor_lineage/tree/seventeen) | `vendor/lineage` | `seventeen` | 1 | [`cf888430ec`](https://github.com/FinalEditing/android_vendor_lineage/commit/cf888430ec0e08092ec0e937d04fdaa723b7cc41) |
| [`android_vendor_pixel-style`](https://github.com/FinalEditing/android_vendor_pixel-style/tree/seventeen) | `vendor/pixel-style` | `seventeen` | 1 | [`a0704df0ac`](https://github.com/FinalEditing/android_vendor_pixel-style/commit/a0704df0ac4da8136bd53fa6cf6ab9ecaebb3abb) |
| [`android_vendor_rising`](https://github.com/FinalEditing/android_vendor_rising/tree/seventeen) | `vendor/rising` | `seventeen` | 1 | [`b384993bf0`](https://github.com/FinalEditing/android_vendor_rising/commit/b384993bf0981fe6dbebaddf48040228fa4b319b) |
| [`android_hardware_interfaces`](https://github.com/FinalEditing/android_hardware_interfaces/tree/seventeen) | `hardware/interfaces` | `seventeen` | 1 | [`4cbec081a3`](https://github.com/FinalEditing/android_hardware_interfaces/commit/4cbec081a349c8cf30bb11a154be1020cbce3495) |
| [`android_hardware_lineage_interfaces`](https://github.com/FinalEditing/android_hardware_lineage_interfaces/tree/lineage-24.0) | `hardware/lineage/interfaces` | `lineage-24.0` | 1 | [`fc4ec1ebe4`](https://github.com/FinalEditing/android_hardware_lineage_interfaces/commit/fc4ec1ebe408aa13a2d3644325bf36070f066908) |
| [`android_hardware_xiaomi`](https://github.com/FinalEditing/android_hardware_xiaomi/tree/lineage-24.0) | `hardware/xiaomi` | `lineage-24.0` | 2 | [`e594cf48eb`](https://github.com/FinalEditing/android_hardware_xiaomi/commit/e594cf48eba1ae5fe6c8dd51bad045ee6bfcb711) |
| [`android_bootable_deprecated-ota`](https://github.com/FinalEditing/android_bootable_deprecated-ota/tree/lineage-24.0) | `bootable/deprecated-ota` | `lineage-24.0` | 1 | [`3b76bb998f`](https://github.com/FinalEditing/android_bootable_deprecated-ota/commit/3b76bb998f84f47896d6da5a2b01b0c149456c7c) |
| [`android_build`](https://github.com/FinalEditing/android_build/tree/seventeen) | `build/make` | `seventeen` | 1 | [`272f6f10b4`](https://github.com/FinalEditing/android_build/commit/272f6f10b48f59ddda3be9ce034da1d450d9a182) |
| [`android_system_fs_fs_mgr`](https://github.com/FinalEditing/android_system_fs_fs_mgr/tree/cnb) | `system/fs/fs_mgr` | `cnb` | 1 | [`ac85f576d0`](https://github.com/FinalEditing/android_system_fs_fs_mgr/commit/ac85f576d084eb8b92554c7109357da17274bbe1) |
| [`vendor_dolby`](https://github.com/FinalEditing/vendor_dolby/tree/v1.3) | `vendor/dolby` | `v1.3` | 5 (Upstream M3) | [`4063df04b0`](https://github.com/FinalEditing/vendor_dolby/commit/4063df04b024d0f24ee6d7c716a86011b8428b8b) |
| [`android_hardware_sony_timekeep`](https://github.com/FinalEditing/android_hardware_sony_timekeep/tree/lineage-24.0) | `hardware/sony/timekeep` | `lineage-24.0` | 0 (Mirror) | [`f6b29148a0`](https://github.com/FinalEditing/android_hardware_sony_timekeep/commit/f6b29148a02ca400c65b9d32825ae75dc277462d) |

### Standalone Companion & Kernel Mirror Repositories (Outside Manifest)

| Repository | Purpose | Branch | Commits | HEAD |
| :--- | :--- | :---: | :---: | :--- |
| [`ObsidianStudio`](https://github.com/FinalEditing/ObsidianStudio/tree/main) | Standalone Root/AI Manager APK (`v1.0.0` – `v1.1.5-ObsidianAI`) | `main` | 7 | [`8b6145fdaa`](https://github.com/FinalEditing/ObsidianStudio/commit/8b6145fdaa08429689c180f255122aaa2341d05b) |
| [`Kernel23`](https://github.com/FinalEditing/Kernel23/tree/kazesu) | Obsidian Kernel Mirror (identical tree `c72c5e82b4f9`) | `kazesu` | 29 (Mirror) | [`ff29e71d2b`](https://github.com/FinalEditing/Kernel23/commit/ff29e71d2bb95362af6b3a1d61e701e88f42db3f) |
| [`kazesu-kernel`](https://github.com/FinalEditing/kazesu-kernel/tree/kazesu) | KazeSU CI Kernel Mirror (identical tree `c72c5e82b4f9`) | `kazesu` | 29 (Mirror) | [`c79e9f3e05`](https://github.com/FinalEditing/kazesu-kernel/commit/c79e9f3e05afb4f96f95a300070b5b223327adde) |

---

## Commit Details per Repository

### [`FinalEditing/device_xiaomi_miatoll`](https://github.com/FinalEditing/device_xiaomi_miatoll/tree/17) — `device/xiaomi/miatoll` (`17`)

| # | Commit | Author | Subject |
| :-: | :--- | :--- | :--- |
| 1 | [`8d40237`](https://github.com/FinalEditing/device_xiaomi_miatoll/commit/8d40237528b6a3e86e96397d6761ed443acbe128) | AbdoElbanaa | miatoll: Bringup device tree for RisingOS 9 / LineageOS 24 (Android 17) |
| 2 | [`8d49e05`](https://github.com/FinalEditing/device_xiaomi_miatoll/commit/8d49e05b3f89f1977aee6e191b073f8aa17e76ef) | AbdoElbanaa | miatoll: Switch dynamic partitions to RW-capable EXT4 and drop AVB flags |
| 3 | [`f593a80`](https://github.com/FinalEditing/device_xiaomi_miatoll/commit/f593a80568c39fff9c22ec33f34c6dc0adf54c68) | AbdoElbanaa | miatoll: Add CameraProviderExtension, fakelogprint shim, and FaceDetectpp fixups |
| 4 | [`a0e3e07`](https://github.com/FinalEditing/device_xiaomi_miatoll/commit/a0e3e071ce82d5ccf95c0e9bd03201290a73a77d) | AbdoElbanaa | miatoll: Update MiuiCamera suite (Gallery, GalleryEditor, Scanner), libs, and sepolicy |
| 5 | [`241b08e`](https://github.com/FinalEditing/device_xiaomi_miatoll/commit/241b08e009976a0e57ef02273e36d1aaa2a0edc7) | AbdoElbanaa | miatoll: Add XiaomiParts dynamic KCAL display color calibration app and sepolicy |
| 6 | [`cdd4681`](https://github.com/FinalEditing/device_xiaomi_miatoll/commit/cdd4681344d1c07da7c597efc75f07280906e684) | AbdoElbanaa | miatoll: Add hardware Bypass Charging, battery telemetry nodes, and Lineage Health HAL |
| 7 | [`6df73d7`](https://github.com/FinalEditing/device_xiaomi_miatoll/commit/6df73d7395ff21735bf97277192baac934fbd023) | AbdoElbanaa | miatoll: Configure notification LED, torch control nodes, and sepolicy |
| 8 | [`89de61d`](https://github.com/FinalEditing/device_xiaomi_miatoll/commit/89de61dff05fd80362fcf1dba9bfad2b92ac2767) | AbdoElbanaa | miatoll: Update overlays, display/blur/biometrics properties, and SystemUI FPS sepolicy |
| 9 | [`38cf38c`](https://github.com/FinalEditing/device_xiaomi_miatoll/commit/38cf38cc1bdd8d5310f97d3463c5c16fd2865572) | AbdoElbanaa | miatoll: drop prebuilt-kernel and wire source kernel/xiaomi/sm6250 with clang-r547379 & KazeSU pin |
| 10 | [`846a454`](https://github.com/FinalEditing/device_xiaomi_miatoll/commit/846a4544605aeb505caccbabc7edfb3312b9bd94) | AbdoElbanaa | miatoll: audio: Configure VoIP Rx route and compressed 48/96 kHz capture rates |
| 11 | [`4c23558`](https://github.com/FinalEditing/device_xiaomi_miatoll/commit/4c235587acfe87a687f16ee80107f3afead3a644) | AbdoElbanaa | miatoll: overlay: Set default LTE+ threshold bandwidth to 0 kHz |
| 12 | [`761e197`](https://github.com/FinalEditing/device_xiaomi_miatoll/commit/761e197b68f205cd72519cf33f89dbc24d153f69) | AbdoElbanaa | miatoll: configs: Relax thermal-engine setpoints for normal and camera profiles |
| 13 | [`d225194`](https://github.com/FinalEditing/device_xiaomi_miatoll/commit/d2251946fe104b77b632d2576ea8c4fbc3191a9d) | AbdoElbanaa | miatoll: prop: Enable SurfaceFlinger background blur support |
| 14 | [`cf84f5a`](https://github.com/FinalEditing/device_xiaomi_miatoll/commit/cf84f5a09291a19d8c898a8e9dff8ddd986953af) | AbdoElbanaa | miatoll: parts: Add Expressive Clear Speaker acoustic dust and water cleaner |
| 15 | [`4a19b0c`](https://github.com/FinalEditing/device_xiaomi_miatoll/commit/4a19b0cbceeabad09b09cad0a01b9b91a8c20504) | AbdoElbanaa | miatoll: parts: Add hardware-calibrated Anti-Flicker Mode and sepolicy |
| 16 | [`22205bb`](https://github.com/FinalEditing/device_xiaomi_miatoll/commit/22205bbe673167e544cd9446f868c641e8a0f256) | AbdoElbanaa | miatoll: parts: Add Vendor-probed Display Resolution switcher and QS tile |
| 17 | [`4515f23`](https://github.com/FinalEditing/device_xiaomi_miatoll/commit/4515f23d7fcadba0bd83cd0de54d0c9bbd389a08) | AbdoElbanaa | miatoll: Switch to 32-bit prebuilt audio HAL with 24-bit and mixer updates |
| 18 | [`5582711`](https://github.com/FinalEditing/device_xiaomi_miatoll/commit/558271141787c5ca086fb468c56cc577e13abb69) | AbdoElbanaa | miatoll: Enable WITH_GMS by default in lineage_miatoll.mk |
| 19 | [`0ac9bfe`](https://github.com/FinalEditing/device_xiaomi_miatoll/commit/0ac9bfeb674927fabb4820134675afb142d04807) | AbdoElbanaa | miatoll: overlay: Add product RRO packages for rounded UI corners |
| 20 | [`74b4767`](https://github.com/FinalEditing/device_xiaomi_miatoll/commit/74b4767454ee1e53daeb8285c37f1453405d9005) | AbdoElbanaa | miatoll: WifiOverlay: Disable non-DBS bridged SoftAP for WCN3990 |
| 21 | [`fd4c41e`](https://github.com/FinalEditing/device_xiaomi_miatoll/commit/fd4c41e50ad1b5361381f7477e06e90129bd4524) | AbdoElbanaa | miatoll: Enable VoLTE, VoWiFi (WFC), and QTI IWLAN concurrent mode |

### [`FinalEditing/vendor_xiaomi_miatoll`](https://github.com/FinalEditing/vendor_xiaomi_miatoll/tree/17) — `vendor/xiaomi/miatoll` (`17`)

| # | Commit | Author | Subject |
| :-: | :--- | :--- | :--- |
| 1 | [`1fefaf3`](https://github.com/FinalEditing/vendor_xiaomi_miatoll/commit/1fefaf355264c952d64a80d2f51644a53ec6186b) | AbdoElbanaa | miatoll: Switch camera face detection blobs to FaceDetectpp and fix CneApp symlink |
| 2 | [`20bb87f`](https://github.com/FinalEditing/vendor_xiaomi_miatoll/commit/20bb87f53ef01a4d2af6a80a16301e11bab9d66b) | AbdoElbanaa | miatoll: Update MiuiCamera and MiuiExtraPhoto blobs, JNI libs, and public.libraries.txt |
| 3 | [`71b9e03`](https://github.com/FinalEditing/vendor_xiaomi_miatoll/commit/71b9e03078e6f3a44419eef3d0a4ed327d4c56fc) | AbdoElbanaa | miatoll: Ship 32-bit prebuilt proprietary audio HAL and dependencies |

### [`FinalEditing/kernel_xiaomi_sm6250`](https://github.com/FinalEditing/kernel_xiaomi_sm6250/tree/kazesu) — `kernel/xiaomi/sm6250` (`kazesu`)

| # | Commit | Author | Subject |
| :-: | :--- | :--- | :--- |
| 1 | [`8b6db7c68843`](https://github.com/FinalEditing/kernel_xiaomi_sm6250/commit/8b6db7c688438c5ce0ec286844397df3cbb47907) | AbdoElbanaa | power: supply: qcom: Implement hardware Bypass Charging via BYPASS_VOTER |
| 2 | [`1beeb98aa765`](https://github.com/FinalEditing/kernel_xiaomi_sm6250/commit/1beeb98aa7654eece7abf05851cc2ea9b82cb778) | AbdoElbanaa | miatoll: upgrade KernelSU to KazeSU v1.0.1+ with full SUSFS v2.4.0 support |
| 3 | [`438027adc344`](https://github.com/FinalEditing/kernel_xiaomi_sm6250/commit/438027adc344535e91edca136ed4862662ddea6f) | NothingNormal | miatoll: backport filesystem and Binder fixes, harden NFC and bound reclaim |
| 4 | [`e542660ebee5`](https://github.com/FinalEditing/kernel_xiaomi_sm6250/commit/e542660ebee511f47d98e5fe5d300bd812ce6897) | NothingNormal | miatoll: adapt kcompressd v0.5 and implement SNxxx HAL read control and GPIO status |
| 5 | [`c3a3ae191af3`](https://github.com/FinalEditing/kernel_xiaomi_sm6250/commit/c3a3ae191af3e9825141af62416aabaa13a3048b) | NothingNormal | sched/fair: adapt Cambyses v0.7.2 for WALT; backport eight CIP fixes |
| 6 | [`e10bfd04810e`](https://github.com/FinalEditing/kernel_xiaomi_sm6250/commit/e10bfd04810e890bd3ed65662c384747e09bf240) | NothingNormal | zram: avoid an atomic read-modify-write on slot unlock |
| 7 | [`ecfb8afe7d61`](https://github.com/FinalEditing/kernel_xiaomi_sm6250/commit/ecfb8afe7d612f6cc8004d27ed92d86045a3bdf7) | AbdoElbanaa | kazesu: fix 4.14 arm64 pmd_sect/pud_sect page walk and manual-hook setuid flag |
| 8 | [`5e3f96a1023b`](https://github.com/FinalEditing/kernel_xiaomi_sm6250/commit/5e3f96a1023b4d4f43f65f7c260d84bcbcf4a443) | AbdoElbanaa | kernel: Add Hideapps SU stealth hooks for procfs, SUSFS, and SELinux |
| 9 | [`3c1414039bd3`](https://github.com/FinalEditing/kernel_xiaomi_sm6250/commit/3c1414039bd35c096a7ff5a685e02c5dcc4a58f2) | AbdoElbanaa | scripts: Update kazesu-4.14.patch with Hideapps SU kernel integration |
| 10 | [`b928a283b9af`](https://github.com/FinalEditing/kernel_xiaomi_sm6250/commit/b928a283b9afcc9d7a384b792d4240a6e740d586) | AbdoElbanaa | security/selinux: sanitize adbroot from stock state, fix ptrace_message & nomount |
| 11 | [`cee4e5281258`](https://github.com/FinalEditing/kernel_xiaomi_sm6250/commit/cee4e5281258d36bd37f1c356137b8806c9d26ca) | AbdoElbanaa | miatoll: enable Native 4.14 KPM runtime, hide KPM kallsyms, and update CI |
| 12 | [`e623c0245366`](https://github.com/FinalEditing/kernel_xiaomi_sm6250/commit/e623c0245366d9d691901ff53c6f2938206053bb) | AbdoElbanaa | patches: add portable all-in-one Linux 4.14 KazeSU/KPM/SUSFS/SELinux suite |
| 13 | [`1ff8717f59c5`](https://github.com/FinalEditing/kernel_xiaomi_sm6250/commit/1ff8717f59c5bf925b568fb65424ee02ac327979) | AbdoElbanaa | patches: track unified and modular .patch files in kazesu-4.14-complete suite |
| 14 | [`c6631a509c7f`](https://github.com/FinalEditing/kernel_xiaomi_sm6250/commit/c6631a509c7f2abd0faa40eb0db5780029a104cf) | AbdoElbanaa | kazesu: configure build.sh & CI workflow for KazeSU kernel branch |
| 15 | [`acaf7316d62a`](https://github.com/FinalEditing/kernel_xiaomi_sm6250/commit/acaf7316d62ad2f16166d6b29e930ceece803091) | AbdoElbanaa | drm/msm/sde: kcal: Defer neutral PA HSIC reset cleanly on disable |
| 16 | [`62756be558db`](https://github.com/FinalEditing/kernel_xiaomi_sm6250/commit/62756be558db60fa35318e5cf6a515195f3eda28) | AbdoElbanaa | drm/msm/sde: wled5: Add hardware-calibrated Anti-Flicker DC dimming and CABC lock |
| 17 | [`c0c133d6fd16`](https://github.com/FinalEditing/kernel_xiaomi_sm6250/commit/c0c133d6fd16bb914e4f248215efc17c2df96afe) | AbdoElbanaa | miatoll: fix BPF JIT/hashtab crashes, MGLRU reclaim stalls, and runtime lag |
| 18 | [`0124ac4a3f47`](https://github.com/FinalEditing/kernel_xiaomi_sm6250/commit/0124ac4a3f4794f92931e57f1497b4d42fec3ff8) | AbdoElbanaa | cpufreq: add custom governor suite and enable built-in governors for miatoll |
| 19 | [`f95f2a344e13`](https://github.com/FinalEditing/kernel_xiaomi_sm6250/commit/f95f2a344e1313c4bf02543b868e9ceb77c94d77) | AbdoElbanaa | rebrand: rename kernel from Sixfaced to Obsidian by AbdoElbanaa |
| 20 | [`525fa225fbc4`](https://github.com/FinalEditing/kernel_xiaomi_sm6250/commit/525fa225fbc40cac614c98197e4cc0382d1b8f1a) | AbdoElbanaa | sched/ai: add Obsidian AI real-time in-kernel workload classifier |
| 21 | [`449dcc99a12a`](https://github.com/FinalEditing/kernel_xiaomi_sm6250/commit/449dcc99a12acdf9e86cee9955300ca892d2aedc) | AbdoElbanaa | fix(obsidian_ai,audio,power): calibrate skin/GPU thermal probes and quiet benign dmesg spam |
| 22 | [`a5d1f3580e5e`](https://github.com/FinalEditing/kernel_xiaomi_sm6250/commit/a5d1f3580e5ea601bbfa621ae3840efc39246196) | AbdoElbanaa | fix(audio): quiet benign ADSP_EBADPARAM on AFE_PORT_CMD_SET_PARAM_V3 (0x100fa) |
| 23 | [`b7867a6ef120`](https://github.com/FinalEditing/kernel_xiaomi_sm6250/commit/b7867a6ef120ec8e85264eedd055a318adbcedc2) | AbdoElbanaa | fix(power,smb5): quiet debug ICL/DPDM logs and mark constant_charge_current_max writeable |
| 24 | [`68b1951673ab`](https://github.com/FinalEditing/kernel_xiaomi_sm6250/commit/68b1951673ab19c5295f5ccb27b7170db797632e) | AbdoElbanaa | fix(power,maxim,haptic): quiet ds28e16/six_pin/aw8624 transient dmesg spam and extend reset settle |
| 25 | [`80de817d782c`](https://github.com/FinalEditing/kernel_xiaomi_sm6250/commit/80de817d782c03b06a66cf636995b47e1848bed1) | AbdoElbanaa | kazesu: sync Obsidian KazeSU manager signature hash (0x33f) and pin v35068 |
| 26 | [`63e31fe3ef71`](https://github.com/FinalEditing/kernel_xiaomi_sm6250/commit/63e31fe3ef71b775632969631b77e0ea9e9608eb) | AbdoElbanaa | hideapps: upgrade kernel enforcement to ABI v3 and bump KazeSU to 35069 (c03e4211) |
| 27 | [`1e6884b17a4c`](https://github.com/FinalEditing/kernel_xiaomi_sm6250/commit/1e6884b17a4c07efdadf8966b5d158489303f87b) | AbdoElbanaa | hideapps,selinux,proc,docs: harden FUSE isolation, SELinux status sync, TracerPid mask, add README.md & bump KazeSU 35070 |
| 28 | [`f2304ce636cd`](https://github.com/FinalEditing/kernel_xiaomi_sm6250/commit/f2304ce636cda007d5ed65e8e8834dbb6b024172) | AbdoElbanaa | vfs,selinux,kpm,readme: normalize /data/local/tmp inode, expand stock SELinux type mask, add obsidian_stealth.kpm & bump KazeSU 35071 |
| 29 | [`ff29e71d2bb9`](https://github.com/FinalEditing/kernel_xiaomi_sm6250/commit/ff29e71d2bb95362af6b3a1d61e701e88f42db3f) | AbdoElbanaa | ci: guard kazesu-4.14.patch apply with --reverse --check and align Verify SUSFS assertions with 4.14 miatoll defconfig |

> **Kernel Mirrors:** [`FinalEditing/Kernel23`](https://github.com/FinalEditing/Kernel23/tree/kazesu) (`ff29e71d2bb9`) and [`FinalEditing/kazesu-kernel`](https://github.com/FinalEditing/kazesu-kernel/tree/kazesu) (`c79e9f3e05af`) mirror the identical `kazesu` kernel tree (`c72c5e82b4f9`).

### [`FinalEditing/KazeSU`](https://github.com/FinalEditing/KazeSU/tree/main) — `kernel/xiaomi/sm6250/KernelSU` (`main`)

| # | Commit | Author | Subject |
| :-: | :--- | :--- | :--- |
| 1 | [`44fac2e7`](https://github.com/FinalEditing/KazeSU/commit/44fac2e70236c8eeec3d955d7a75d5f93fc9e28a) | AbdoElbanaa | kernel: Add Linux 4.14 manual-hook and SUSFS v2.4.0 compatibility |
| 2 | [`26ba6105`](https://github.com/FinalEditing/KazeSU/commit/26ba6105f90ec11b9227a75d425533c63f0efab8) | AbdoElbanaa | kernel: Implement Hideapps SU per-UID stealth extension and SELinux/mount/proc hiding |
| 3 | [`7a623b12`](https://github.com/FinalEditing/KazeSU/commit/7a623b12dfb47155239e64163f28a6d1b2bbd05b) | AbdoElbanaa | ksud: Add Hideapps SU CLI commands and extension IPC support |
| 4 | [`c98604d6`](https://github.com/FinalEditing/KazeSU/commit/c98604d60b3f1746ab0d0e681f8d2286ff3487a1) | AbdoElbanaa | manager: Add Hideapps SU screen, JNI bindings, ViewModel, localization, and tests |
| 5 | [`ecdf6e92`](https://github.com/FinalEditing/KazeSU/commit/ecdf6e924d6dc98b1044bc6928d927b9577d9d8d) | AbdoElbanaa | kernel: Add Native 4.14 ARM64 KPM runtime, PAN/UAO fix, and SELinux stealth hooks |
| 6 | [`0c76e43e`](https://github.com/FinalEditing/KazeSU/commit/0c76e43eac719bb594eee1c232151e3e17e9f1d8) | AbdoElbanaa | ksud/manager: Fix KazeZygisk/KazeMount runtime, Hide SELinux persistence, and BuiltZygisk |
| 7 | [`da0960ae`](https://github.com/FinalEditing/KazeSU/commit/da0960ae091388cffe25222398e690542c0d2284) | AbdoElbanaa | obsidian: sync manager/kernel signature pin and real-version GKI detection |
| 8 | [`c03e4211`](https://github.com/FinalEditing/KazeSU/commit/c03e4211c1733fb72fbb8465c5ba787579991db4) | AbdoElbanaa | hideapps: upgrade to ABI v3 per-app profiles, 12 isolation layers, smart detector, and live audit |
| 9 | [`6053f2bf`](https://github.com/FinalEditing/KazeSU/commit/6053f2bf8b1d4e5af3d537dbee95bdba24b5ab80) | AbdoElbanaa | hideapps,selinux,ksud: harden FUSE isolation, SELinux status sync, TracerPid mask & resetprop |
| 10 | [`d69b560f`](https://github.com/FinalEditing/KazeSU/commit/d69b560f0392eef666760868cea94ee298aab0b9) | AbdoElbanaa | hideapps,resetprop,manager: raise cloak limit to 64, auto-reconcile companions & sanitize prop areas |

### [`FinalEditing/KazeZygisk`](https://github.com/FinalEditing/KazeZygisk/tree/main) — `kernel/xiaomi/sm6250/KernelSU/external/BuiltZygisk` (`main`)

| # | Commit | Author | Subject |
| :-: | :--- | :--- | :--- |
| 1 | [`6505665`](https://github.com/FinalEditing/KazeZygisk/commit/650566559e8d6c02f9a1e628a82ebbc1f9544bf8) | AbdoElbanaa | kazezygisk: use direct lsetxattr/chmod, ksu sepolicy rules, and kaze_mount unmount |

### [`FinalEditing/android_frameworks_base`](https://github.com/FinalEditing/android_frameworks_base/tree/seventeen) — `frameworks/base` (`seventeen`)

| # | Commit | Author | Subject |
| :-: | :--- | :--- | :--- |
| 1 | [`4e6b68193676`](https://github.com/FinalEditing/android_frameworks_base/commit/4e6b68193676848d5311021c47e997b00376971c) | AbdoElbanaa | SystemUI: Add BubbleLauncherService and expose Bubbles binder for LMOFreeform |
| 2 | [`9c55fe2ff317`](https://github.com/FinalEditing/android_frameworks_base/commit/9c55fe2ff317d0dbae13b1a9e6aede3dbe5db579) | AbdoElbanaa | PixelPropsUtils: Enable Mosey Pixel spoofing and guard DroidGuard process |
| 3 | [`1b030ce68f59`](https://github.com/FinalEditing/android_frameworks_base/commit/1b030ce68f5971b8f1a1593feda2101b615147ae) | AbdoElbanaa | DeviceConfigUtils: Fix property locking/filtering and add Pixel AI spoof targets |
| 4 | [`021de574fb3a`](https://github.com/FinalEditing/android_frameworks_base/commit/021de574fb3a471fd274169e1d0594659cb86267) | AbdoElbanaa | biometrics: Support up to 25 fingerprints and 20 face templates per user |
| 5 | [`b031cda04ca3`](https://github.com/FinalEditing/android_frameworks_base/commit/b031cda04ca34a7c5568041637bc60b2e632dc90) | AbdoElbanaa | wm: Preserve charging control state and respect manual bypass in GameStateDispatcher |
| 6 | [`886b075ba11d`](https://github.com/FinalEditing/android_frameworks_base/commit/886b075ba11d49247f1fa9dafdc80393d4be17b4) | AbdoElbanaa | SystemUI: Add Bypass Charging shield indicator, lockscreen status, and QS tile |
| 7 | [`a29e5e8af2fd`](https://github.com/FinalEditing/android_frameworks_base/commit/a29e5e8af2fd34cac58aa00b40d25a2479bc4a06) | AbdoElbanaa | accessibility: Add Flash Notification customization settings and controller logic |
| 8 | [`409aa28c1bc9`](https://github.com/FinalEditing/android_frameworks_base/commit/409aa28c1bc9b5360024778577f9d7f8253fb732) | AbdoElbanaa | OmniJawsClient: Add AQI, PM2.5, PM10 fields and null-safe cursor helpers |
| 9 | [`66479ad69729`](https://github.com/FinalEditing/android_frameworks_base/commit/66479ad69729a91da42724fab4151ce5a63ab993) | AbdoElbanaa | wm: Add Quick Tap gesture handling and ContextualSearch internal hook |
| 10 | [`36f1643e666d`](https://github.com/FinalEditing/android_frameworks_base/commit/36f1643e666dc187174ace70e8f4c30684729672) | AbdoElbanaa | fonts: Support atomic multi-face custom font families and weight resolution |
| 11 | [`e264f6fcb2b6`](https://github.com/FinalEditing/android_frameworks_base/commit/e264f6fcb2b634c572ea1e33fdfb04b11d5676c5) | AbdoElbanaa | SystemUI: Add Dynamic Island split secondary bubble and comprehensive customizations |
| 12 | [`51d26e3e156f`](https://github.com/FinalEditing/android_frameworks_base/commit/51d26e3e156f17f6185d308d0b9e11c718b1b4e3) | AbdoElbanaa | SystemUI: Add combined dual-SIM signal icon toggle and themed stacked rendering |
| 13 | [`544c43bbc8dd`](https://github.com/FinalEditing/android_frameworks_base/commit/544c43bbc8ddb98bfca3a5ae7331713ec6e895fb) | Ghosuto | SystemUI: Add InteractionBoost helper for LockStyles |
| 14 | [`04dbe0a7c1f3`](https://github.com/FinalEditing/android_frameworks_base/commit/04dbe0a7c1f36c6d9c08559b8eab4b13e551329a) | Ghosuto | wm: Add IWallpaperZoomListener interface for depth and clock zoom sync |
| 15 | [`aa736f8a0625`](https://github.com/FinalEditing/android_frameworks_base/commit/aa736f8a062550b4c9269a02befeaaaeac215e2a) | Ghosuto | SystemUI: Set default clock and info widget glass values |
| 16 | [`4fc3179166fe`](https://github.com/FinalEditing/android_frameworks_base/commit/4fc3179166fe0ad98ecbaa3fbe88c8a8dbde30ad) | Ghosuto | SystemUI: Add home screen clocks with layout controls [1/3] |
| 17 | [`b7708d3ae494`](https://github.com/FinalEditing/android_frameworks_base/commit/b7708d3ae4941fb24309310d6cb363272c87f373) | Ghosuto | SystemUI: Align previews with the applied layout in KnockLock |
| 18 | [`7317676e8eda`](https://github.com/FinalEditing/android_frameworks_base/commit/7317676e8eda59c11b0c10aa1878b473aaa894fb) | Ghosuto | SystemUI: ClockMaker: Add per-element AOD visibility control |
| 19 | [`b9df7b4bdeba`](https://github.com/FinalEditing/android_frameworks_base/commit/b9df7b4bdeba1de9487f74f59edfb3aaaecacd8f) | Ghosuto | SystemUI: ClockMaker: Add dedicated AOD editor [1/2] |
| 20 | [`ce111c94fbe0`](https://github.com/FinalEditing/android_frameworks_base/commit/ce111c94fbe05c6d227c0f4c2b6f1ef555daa7a5) | Ghosuto | SystemUI: Introduce dynamic lockscreen clock [1/2] |
| 21 | [`640293cb7083`](https://github.com/FinalEditing/android_frameworks_base/commit/640293cb7083a8de7cdfb8ea628a6d3717e50e3d) | Ghosuto | SystemUI: Add 3D parallax tilt for lockscreen clocks [1/2] |
| 22 | [`7bc0a05e8454`](https://github.com/FinalEditing/android_frameworks_base/commit/7bc0a05e84543817ebeca5c4f62aac248c0dffb4) | Ghosuto | SystemUI: Fluid dynamic clock transition |
| 23 | [`5ed3252c7059`](https://github.com/FinalEditing/android_frameworks_base/commit/5ed3252c70598ed8c343c65411a65a0f01baff21) | Ghosuto | SystemUI: Add configurable clock digit alignment [1/2] |
| 24 | [`e1ba83d44446`](https://github.com/FinalEditing/android_frameworks_base/commit/e1ba83d44446571f3aaf36711fd390001628a6a3) | Ghosuto | SystemUI: Optimize Glass Clock transitions |
| 25 | [`827b7017aec0`](https://github.com/FinalEditing/android_frameworks_base/commit/827b7017aec060b96d546c386f8877fe88d07e44) | Ghosuto | SystemUI: Introduce Spatial sence in depth wallpaper [1/2] |
| 26 | [`bd9dcdeffe62`](https://github.com/FinalEditing/android_frameworks_base/commit/bd9dcdeffe62141a64a9d703138403cefd81554a) | Ghosuto | SystemUI: ClockMaker: Introduce oneui like clock stretch support [1/2] |
| 27 | [`1264c61fef07`](https://github.com/FinalEditing/android_frameworks_base/commit/1264c61fef071faca6c4cbde3fd9ab8d54158e29) | Ghosuto | SystemUI: Hide stale AOD content when waking to unlock |
| 28 | [`2e124fb7ebb0`](https://github.com/FinalEditing/android_frameworks_base/commit/2e124fb7ebb0e516714ae353e2ae7196a341a8d2) | Ghosuto | SystemUI: Fix clock glass blur persistence |
| 29 | [`00555fcc9a62`](https://github.com/FinalEditing/android_frameworks_base/commit/00555fcc9a625fc28dded3456ab6747c37377a40) | AbdoElbanaa | SystemUI: Adapt LockStyles ClockMaker/ClockStyle for RisingOS and enable Direct Boot DE storage |
| 30 | [`1b1b66ac2c1d`](https://github.com/FinalEditing/android_frameworks_base/commit/1b1b66ac2c1d3576366e35e74fdc357ea191d884) | AbdoElbanaa | SystemUI: Implement Lunaris combined dual-SIM signal, themed loader, and classic status bar icons |
| 31 | [`ba3ec9b2285c`](https://github.com/FinalEditing/android_frameworks_base/commit/ba3ec9b2285c37d55c62b860bdbe3b2403092eff) | AbdoElbanaa | SystemUI: Hide legacy keyguard slice and smartspace date when custom clock is active |
| 32 | [`593c4c0d56b1`](https://github.com/FinalEditing/android_frameworks_base/commit/593c4c0d56b1ac9d512bd7c5a9c296488e7ffc39) | AbdoElbanaa | SystemUI: Add lockscreen notification icon bar alignment, style, and offset controls |
| 33 | [`1d7d5d4a55f5`](https://github.com/FinalEditing/android_frameworks_base/commit/1d7d5d4a55f534eea21f210d1004d98bd1cb4f46) | AbdoElbanaa | SystemUI: Allow any widget on Glanceable Hub and fix widget picker permissions |

### [`FinalEditing/android_lineage-sdk`](https://github.com/FinalEditing/android_lineage-sdk/tree/seventeen) — `lineage-sdk` (`seventeen`)

| # | Commit | Author | Subject |
| :-: | :--- | :--- | :--- |
| 1 | [`943b90ea`](https://github.com/FinalEditing/android_lineage-sdk/commit/943b90ea97ac8b74daf9a7ad4e526042854341c3) | AbdoElbanaa | lineage-sdk: Add manual Bypass Charging setting and HealthInterface API |
| 2 | [`f43ddc70`](https://github.com/FinalEditing/android_lineage-sdk/commit/f43ddc7087ae4954767fe391717cf0334e1ca0d9) | AbdoElbanaa | lineage-sdk: Publish active bypass charging state to Settings.Global |
| 3 | [`c6e79909`](https://github.com/FinalEditing/android_lineage-sdk/commit/c6e7990968bff0063e52e780173dcd8fe917d585) | AbdoElbanaa | lineage-sdk: Add Quick Tap gesture broadcast, settings keys, and actions |

### [`FinalEditing/android_packages_apps_LockStyles`](https://github.com/FinalEditing/android_packages_apps_LockStyles/tree/seventeen) — `packages/apps/LockStyles` (`seventeen`)

| # | Commit | Author | Subject |
| :-: | :--- | :--- | :--- |
| 1 | [`64a3846c1d`](https://github.com/FinalEditing/android_packages_apps_LockStyles/commit/64a3846c1d5b31980dff9ee63f0dc72a873fb391) | Ghosuto | Add home screen clocks with layout controls [3/3] |
| 2 | [`216759ed24`](https://github.com/FinalEditing/android_packages_apps_LockStyles/commit/216759ed24df1cce7790735dde2ba1b9cc90370e) | Ghosuto | Align previews with the applied layout |
| 3 | [`cc7f3563f7`](https://github.com/FinalEditing/android_packages_apps_LockStyles/commit/cc7f3563f7374359f00efd4fb6d0ae4d0ee8d46f) | Ghosuto | Keep the app visible in Recents |
| 4 | [`e8a823f1e8`](https://github.com/FinalEditing/android_packages_apps_LockStyles/commit/e8a823f1e846dfe37e2dfd9cf0887ed99cb6af93) | Ghosuto | Add per-element AOD visibility control |
| 5 | [`717cb32737`](https://github.com/FinalEditing/android_packages_apps_LockStyles/commit/717cb327372c6f080d150dfdbce36a1e7d666a23) | Ghosuto | Add +/- controls to all sliders |
| 6 | [`c0f6f50923`](https://github.com/FinalEditing/android_packages_apps_LockStyles/commit/c0f6f50923c878d576de4e302b5c37734a6c8b88) | Ghosuto | Fix clock font changes resetting LockStyles |
| 7 | [`638000dc78`](https://github.com/FinalEditing/android_packages_apps_LockStyles/commit/638000dc78565da11b1b537464d1b3a614f40fc3) | Ghosuto | Fix clock not following wallpaper zoom |
| 8 | [`ab9511ba76`](https://github.com/FinalEditing/android_packages_apps_LockStyles/commit/ab9511ba7663b4b4eed4bdd8a7c9eb1677691f4c) | Ghosuto | Add dedicated AOD editor [2/2] |
| 9 | [`d5b71f61df`](https://github.com/FinalEditing/android_packages_apps_LockStyles/commit/d5b71f61dfec12dcd175e7b2d5fb6476e7e451af) | Ghosuto | Introduce dynamic lockscreen clock [2/2] |
| 10 | [`e086a96d48`](https://github.com/FinalEditing/android_packages_apps_LockStyles/commit/e086a96d481dd3667d758b80c542b2261fcd5268) | Ghosuto | Add 3D parallax tilt for lockscreen clocks [2/2] |
| 11 | [`cba79f0195`](https://github.com/FinalEditing/android_packages_apps_LockStyles/commit/cba79f0195a670e8050cd03b53194dcdc08662c3) | Ghosuto | Add configurable clock digit alignment [2/2] |
| 12 | [`e7b8a6ef1c`](https://github.com/FinalEditing/android_packages_apps_LockStyles/commit/e7b8a6ef1c60260d13f96a35bfb673d8e06bc79c) | Ghosuto | Introduce spatial depth clock support [2/2] |
| 13 | [`d2936781c8`](https://github.com/FinalEditing/android_packages_apps_LockStyles/commit/d2936781c8e8ac4214355fd9c4064acc12cb1c61) | Ghosuto | Introduce oneui like clock stretch support [2/3] |
| 14 | [`a4e608302e`](https://github.com/FinalEditing/android_packages_apps_LockStyles/commit/a4e608302ea0b120e9a083e088a6f656c659b2a8) | Ghosuto | Refine Compose UI with Material 3 Expressive design |
| 15 | [`fa59751c4f`](https://github.com/FinalEditing/android_packages_apps_LockStyles/commit/fa59751c4f76714be7ad0e6d187814f6fa07cead) | Ghosuto | Manage shared depth models on demand |
| 16 | [`6877064845`](https://github.com/FinalEditing/android_packages_apps_LockStyles/commit/6877064845dedd105cf69840b482059e39f5d400) | AbdoElbanaa | LockStyles: Adapt Lunaris utils, WallpaperZoom, and Settings integration for RisingOS |
| 17 | [`04e543f2ae`](https://github.com/FinalEditing/android_packages_apps_LockStyles/commit/04e543f2aea1dc8a6b4b31ab9f38373fe1c73b41) | AbdoElbanaa | LockStyles: Enable Direct Boot awareness and DE storage fallback |
| 18 | [`81b6202bdb`](https://github.com/FinalEditing/android_packages_apps_LockStyles/commit/81b6202bdb6eb7dce89bb11fa9a7b32b70df394a) | AbdoElbanaa | LockStyles: Guard ContentObserver registrations and declare SystemUI provider queries |
| 19 | [`8f1af92565`](https://github.com/FinalEditing/android_packages_apps_LockStyles/commit/8f1af92565e32ce463d832ab9f7c395aefd9f272) | AbdoElbanaa | LockStyles: Fix Smartspace key and add lockscreen compact notification icon settings |

### [`FinalEditing/android_packages_apps_Launcher3`](https://github.com/FinalEditing/android_packages_apps_Launcher3/tree/seventeen) — `packages/apps/Launcher3` (`seventeen`)

| # | Commit | Author | Subject |
| :-: | :--- | :--- | :--- |
| 1 | [`d36d76d8f7`](https://github.com/FinalEditing/android_packages_apps_Launcher3/commit/d36d76d8f7031374a18e51a80be8bc3723c373cc) | Ghosuto | Launcher3: Add home screen clocks with layout controls [2/3] |
| 2 | [`114668be7f`](https://github.com/FinalEditing/android_packages_apps_Launcher3/commit/114668be7f7975dd215543d144cbe7700beb855e) | Ghosuto | Launcher3: Optimize Glass Clock home clock fades |
| 3 | [`a40b5f30fd`](https://github.com/FinalEditing/android_packages_apps_Launcher3/commit/a40b5f30fd83b38f01b4e829ce1d44688ede5d08) | Ghosuto | Launcher3: Add oneui like clock stretch animation [3/3] |

### [`FinalEditing/android_packages_apps_Settings`](https://github.com/FinalEditing/android_packages_apps_Settings/tree/seventeen) — `packages/apps/Settings` (`seventeen`)

| # | Commit | Author | Subject |
| :-: | :--- | :--- | :--- |
| 1 | [`e5589584386`](https://github.com/FinalEditing/android_packages_apps_Settings/commit/e5589584386fafb22234e3323c9f101284789231) | AbdoElbanaa | Settings: Support multi-face management (up to 20) and 25 fingerprint enrollments |
| 2 | [`e296feca3e0`](https://github.com/FinalEditing/android_packages_apps_Settings/commit/e296feca3e0b3b5b35162e67aa60986cbe513d7a) | AbdoElbanaa | Settings: Revamp Battery Information with live 1s hardware telemetry |
| 3 | [`7361841f57b`](https://github.com/FinalEditing/android_packages_apps_Settings/commit/7361841f57b11544bd6955bb78447083c87a36c4) | AbdoElbanaa | Settings: Add manual Bypass Charging toggle in Battery settings |
| 4 | [`36c86677ef9`](https://github.com/FinalEditing/android_packages_apps_Settings/commit/36c86677ef983d2f66294947eee9afb68313cc8f) | AbdoElbanaa | Settings: VolumeSliderPreference: Use local ACTION_MAX_CHANGED action string |
| 5 | [`f0f4903a72d`](https://github.com/FinalEditing/android_packages_apps_Settings/commit/f0f4903a72d9a3eb1309d5550d53734e5bc71426) | AbdoElbanaa | Settings: Expand live Battery Information telemetry and Bypass Charging shield UI |
| 6 | [`2e6d552e141`](https://github.com/FinalEditing/android_packages_apps_Settings/commit/2e6d552e1411f473aaff0d1aad6e8434d580f3fc) | AbdoElbanaa | Settings: Add Flash Notification customization screen, custom values dialog, and tests |
| 7 | [`cd048efff6b`](https://github.com/FinalEditing/android_packages_apps_Settings/commit/cd048efff6b01bd2c2ff6b6c3abccddbf781e0be) | EliteDarkKaiser | Settings: Identify Knock Code in screen lock summary |
| 8 | [`b86f7f99965`](https://github.com/FinalEditing/android_packages_apps_Settings/commit/b86f7f99965536162e8ce611e8b647bccdcc884d) | AbdoElbanaa | Settings: Link brotli-java in Settings-core for WOFF2 font decoding |
| 9 | [`28e72466ec5`](https://github.com/FinalEditing/android_packages_apps_Settings/commit/28e72466ec570e02c90906db339351131bc22695) | AbdoElbanaa | Settings: Provide Material/AppCompat color attributes in Expressive theme |
| 10 | [`5a8c34e2c2a`](https://github.com/FinalEditing/android_packages_apps_Settings/commit/5a8c34e2c2a0df7b79fc52733f72ddc47b400ba1) | AbdoElbanaa | Settings: Drop bundled depth assets and guard WallpaperSubjectExtractorService |

### [`FinalEditing/android_packages_apps_Personalizations`](https://github.com/FinalEditing/android_packages_apps_Personalizations/tree/seventeen) — `packages/apps/Personalizations` (`seventeen`)

| # | Commit | Author | Subject |
| :-: | :--- | :--- | :--- |
| 1 | [`98ead12d`](https://github.com/FinalEditing/android_packages_apps_Personalizations/commit/98ead12dfb9c0322a5684111d78c433213fb60d4) | AbdoElbanaa | Personalizations: Add multi-format & multi-weight custom font picker |
| 2 | [`6632e11e`](https://github.com/FinalEditing/android_packages_apps_Personalizations/commit/6632e11e56d861e1a007a25bb93d3c60845d572c) | AbdoElbanaa | Personalizations: Fix Material3 BottomSheet theme in FontCollectionPickerSheet |
| 3 | [`996fb132`](https://github.com/FinalEditing/android_packages_apps_Personalizations/commit/996fb13204e4b0dfc7a0d8069e398f47a099df73) | AbdoElbanaa | Personalizations: Add Split Secondary Bubble and full Dynamic Island settings |
| 4 | [`4535d59a`](https://github.com/FinalEditing/android_packages_apps_Personalizations/commit/4535d59a6786cd63b55432e54d6ef6d8ef611bd7) | AbdoElbanaa | Personalizations: Broadcast mobile icon reload on signal and icon pack changes |
| 5 | [`ffedb8d3`](https://github.com/FinalEditing/android_packages_apps_Personalizations/commit/ffedb8d38984784a11bcda58b940627721e43fdf) | AbdoElbanaa | Personalizations: Load shared depth models from LockStyles on demand |
| 6 | [`e38cdfd4`](https://github.com/FinalEditing/android_packages_apps_Personalizations/commit/e38cdfd49800d594e47a5433859ba1307c95ea7b) | AbdoElbanaa | Personalizations: Add lockscreen compact notification icon settings (EN/AR) |

### [`FinalEditing/android_packages_apps_VendorSupport`](https://github.com/FinalEditing/android_packages_apps_VendorSupport/tree/seventeen) — `packages/apps/VendorSupport` (`seventeen`)

| # | Commit | Author | Subject |
| :-: | :--- | :--- | :--- |
| 1 | [`af83637`](https://github.com/FinalEditing/android_packages_apps_VendorSupport/commit/af8363746977089c5ec5a7fd5dc5640f2f373b21) | AbdoElbanaa | VendorSupport: Fix hex ARGB color parsing and alpha preview in ColorPickerPreference |
| 2 | [`a248d57`](https://github.com/FinalEditing/android_packages_apps_VendorSupport/commit/a248d578ac8e8376062c3a16855c47532723add6) | AbdoElbanaa | VendorSupport: Add status_bar_combine_signal_icons to RisingSettingsConstants |
| 3 | [`4acae66`](https://github.com/FinalEditing/android_packages_apps_VendorSupport/commit/4acae66676aa31f80e26f4e6f491a0a7c41a1373) | AbdoElbanaa | VendorSupport: Stream shared depth models from LockStyles ContentProvider |
| 4 | [`c793532`](https://github.com/FinalEditing/android_packages_apps_VendorSupport/commit/c793532474e42732bd1f4888c68d8873d7438757) | AbdoElbanaa | VendorSupport: Add status_bar_combine_themed_stacked and status_bar_classic_icons keys |

### [`FinalEditing/packages_apps_SystemUIClocks`](https://github.com/FinalEditing/packages_apps_SystemUIClocks/tree/cnb) — `packages/apps/SystemUIClocks` (`cnb`)

| # | Commit | Author | Subject |
| :-: | :--- | :--- | :--- |
| 1 | [`4b2aece`](https://github.com/FinalEditing/packages_apps_SystemUIClocks/commit/4b2aece2b54c857b56bb268d0520c522ab5b6ec6) | AbdoElbanaa | clocks: Fix missing handwritten R import in LMOClockCatalog |

### [`FinalEditing/android_packages_apps_LineageParts`](https://github.com/FinalEditing/android_packages_apps_LineageParts/tree/seventeen) — `packages/apps/LineageParts` (`seventeen`)

| # | Commit | Author | Subject |
| :-: | :--- | :--- | :--- |
| 1 | [`5e35f34`](https://github.com/FinalEditing/android_packages_apps_LineageParts/commit/5e35f34fb627354d0c5cc8edbb572ce74e2c7f1d) | AbdoElbanaa | LineageParts: Clamp charging limit slider to valid range [70, 100] |

### [`FinalEditing/android_packages_apps_Dialer`](https://github.com/FinalEditing/android_packages_apps_Dialer/tree/17) — `packages/apps/Dialer` (`17`)

| # | Commit | Author | Subject |
| :-: | :--- | :--- | :--- |
| 1 | [`36a3ce486`](https://github.com/FinalEditing/android_packages_apps_Dialer/commit/36a3ce486b3aba0f7b34c98f46b818067eec9a58) | AbdoElbanaa | Dialer: Disambiguate ContentProvider authorities to coexist with GoogleDialer |
| 2 | [`0fee0c62d`](https://github.com/FinalEditing/android_packages_apps_Dialer/commit/0fee0c62d56b667257c0687a4fe80bd19c6102c4) | AbdoElbanaa | Dialer: Implement advanced Auto Redial engine and Material 3 Expressive UI |
| 3 | [`6c735d019`](https://github.com/FinalEditing/android_packages_apps_Dialer/commit/6c735d019538f9541c7b1cad1903bfb371c4d276) | AbdoElbanaa | Dialer: Integrate full SIP calling support with Linphone SDK 5.5.45 |

### [`FinalEditing/android_packages_apps_FaceUnlock`](https://github.com/FinalEditing/android_packages_apps_FaceUnlock/tree/seventeen) — `packages/apps/FaceUnlock` (`seventeen`)

| # | Commit | Author | Subject |
| :-: | :--- | :--- | :--- |
| 1 | [`c9270bf`](https://github.com/FinalEditing/android_packages_apps_FaceUnlock/commit/c9270bfc0b3103fe336f266a7223dfd33ed9c6a2) | AbdoElbanaa | FaceUnlock: Support multi-face enrollment and management (up to 20 templates) |

### [`FinalEditing/android_packages_apps_GameSpace`](https://github.com/FinalEditing/android_packages_apps_GameSpace/tree/seventeen) — `packages/apps/GameSpace` (`seventeen`)

| # | Commit | Author | Subject |
| :-: | :--- | :--- | :--- |
| 1 | [`53d2c34`](https://github.com/FinalEditing/android_packages_apps_GameSpace/commit/53d2c347e3f698e2d0ebdd5629541d5f7cd7f8a5) | Saikrishna1504 | GameSpace: Introduce Custom Crosshair Overlay |
| 2 | [`e2ef46b`](https://github.com/FinalEditing/android_packages_apps_GameSpace/commit/e2ef46b17685cca51f323cc1cc6a0b61156498c5) | Saikrishna1504 | GameSpace: Introduce Music Player Controller |
| 3 | [`bc8133a`](https://github.com/FinalEditing/android_packages_apps_GameSpace/commit/bc8133ae83682a89e3772ce2066636ea5192d01c) | Saikrishna1504 | GameSpace: Add sliding caller name HUD to CallOverlay |
| 4 | [`569bbbd`](https://github.com/FinalEditing/android_packages_apps_GameSpace/commit/569bbbdc6d5b168d04df0c1fe429e9b6ed7e7ca6) | Saikrishna1504 | GameSpace: Fix background FPS graph tracking when panel is minimized |
| 5 | [`3499ef2`](https://github.com/FinalEditing/android_packages_apps_GameSpace/commit/3499ef280e358a9685fc1bd36d5085a5bf5801fc) | Ghosuto | GameSpace: Redesign settings with Material 3 Expressive Compose UI |
| 6 | [`57dc834`](https://github.com/FinalEditing/android_packages_apps_GameSpace/commit/57dc83424729edd3273da6ecc1efeb309054e543) | Ghosuto | Disable in-game music controller by default |
| 7 | [`ea17b4f`](https://github.com/FinalEditing/android_packages_apps_GameSpace/commit/ea17b4fb19388acdf53e0ed32eb22956902fa00d) | Ghosuto | Use brighter card background |
| 8 | [`7c1ece1`](https://github.com/FinalEditing/android_packages_apps_GameSpace/commit/7c1ece13c0ca70181d5846d90cfa648a4e494dbe) | Ghosuto | Fix bottom sheet bounce on excessive dragging |
| 9 | [`bc3e644`](https://github.com/FinalEditing/android_packages_apps_GameSpace/commit/bc3e6449132a33e073e1bdecfd3811e4faea8d79) | ali-nasiri-80 | Gamespace: Disable in-game statusbar DT2S |
| 10 | [`5e9e0a6`](https://github.com/FinalEditing/android_packages_apps_GameSpace/commit/5e9e0a6f26b96e4558b83fd0972d4178677612f8) | Ghosuto | Add screen recording button to expanded game bar |

### [`FinalEditing/android_packages_apps_LMOFreeform`](https://github.com/FinalEditing/android_packages_apps_LMOFreeform/tree/seventeen) — `packages/apps/LMOFreeform` (`seventeen`)

| # | Commit | Author | Subject |
| :-: | :--- | :--- | :--- |
| 1 | [`07ed945`](https://github.com/FinalEditing/android_packages_apps_LMOFreeform/commit/07ed9456820766a2f561c053339de6aeadb11594) | AbdoElbanaa | LMOFreeform: Add native/LMO freeform launch mode switch (default LMO) |
| 2 | [`2b20613`](https://github.com/FinalEditing/android_packages_apps_LMOFreeform/commit/2b2061319afd4157bcf98915702d2bd2c0e5c9b1) | AbdoElbanaa | LMOFreeform: Adopt edge-to-edge fullscreen pill design and gesture/button controls |
| 3 | [`369d235`](https://github.com/FinalEditing/android_packages_apps_LMOFreeform/commit/369d235bd0f00c81ff3b39430f60c1fd972eabe5) | AbdoElbanaa | sidebar: Update for Android 17 with Bubble launch popup, Room v6, gaming observer, and auto-hide |
| 4 | [`812ef92`](https://github.com/FinalEditing/android_packages_apps_LMOFreeform/commit/812ef92012160d8ac8fe5080a7926480df851339) | AbdoElbanaa | LMOFreeform: Fix landscape IME window sizing and touch coordinate scaling |

### [`FinalEditing/android_packages_apps_Sandbox`](https://github.com/FinalEditing/android_packages_apps_Sandbox/tree/seventeen) — `packages/apps/Sandbox` (`seventeen`)

| # | Commit | Author | Subject |
| :-: | :--- | :--- | :--- |
| 1 | [`49627e3`](https://github.com/FinalEditing/android_packages_apps_Sandbox/commit/49627e3504c092a34944cef8461281c276a457e6) | Ghosuto | sandbox: Fix spoof toggle updates and backup restoration |
| 2 | [`30f71ed`](https://github.com/FinalEditing/android_packages_apps_Sandbox/commit/30f71ed9c89e5422e055680698081460ad7eac13) | Ghosuto | sandbox: Fix crash when app list partitions are empty |

### [`FinalEditing/android_vendor_gms`](https://github.com/FinalEditing/android_vendor_gms/tree/seventeen) — `vendor/gms` (`seventeen`)

| # | Commit | Author | Subject |
| :-: | :--- | :--- | :--- |
| 1 | [`2458f12`](https://github.com/FinalEditing/android_vendor_gms/commit/2458f126fbc9599731043501287348f765c2f2d4) | AbdoElbanaa | gms: Enable Pixel experience feature overlays by default for all devices |
| 2 | [`b55b64f`](https://github.com/FinalEditing/android_vendor_gms/commit/b55b64fa26da7c1359ec621c2c007b5dbae883fe) | AbdoElbanaa | gms: Enable full Google AI, Live Translate, and AiAi/Velvet permissions |
| 3 | [`7eb1a42`](https://github.com/FinalEditing/android_vendor_gms/commit/7eb1a4225bcc5aad57b9a1cc38415cee1f38ee95) | AbdoElbanaa | gms: Allow AOSP/Ghosuto Dialer to coexist with GoogleDialer |
| 4 | [`9ec6b2b`](https://github.com/FinalEditing/android_vendor_gms/commit/9ec6b2be57137aeb90d5e12b0bf89b1f1ba2b2d8) | AbdoElbanaa | gms: Deny ACCESS_CONTEXT_HUB for com.google.android.as to fix CHRE crashes |

### [`FinalEditing/android_vendor_google_apps_SettingsGoogle`](https://github.com/FinalEditing/android_vendor_google_apps_SettingsGoogle/tree/seventeen) — `vendor/google/apps/SettingsGoogle` (`seventeen`)

| # | Commit | Author | Subject |
| :-: | :--- | :--- | :--- |
| 1 | [`79ca47d628`](https://github.com/FinalEditing/android_vendor_google_apps_SettingsGoogle/commit/79ca47d628af829c7287aa0ad244dbeb51e655cd) | AbdoElbanaa | SettingsGoogle: Embed TensorFlow Lite JNI libraries for depth segmentation |

### [`FinalEditing/android_vendor_lineage`](https://github.com/FinalEditing/android_vendor_lineage/tree/seventeen) — `vendor/lineage` (`seventeen`)

| # | Commit | Author | Subject |
| :-: | :--- | :--- | :--- |
| 1 | [`cf888430`](https://github.com/FinalEditing/android_vendor_lineage/commit/cf888430ec0e08092ec0e937d04fdaa723b7cc41) | AbdoElbanaa | overlay: Enable Google AI, Live Translate, and Pixel DeviceConfig flags |

### [`FinalEditing/android_vendor_pixel-style`](https://github.com/FinalEditing/android_vendor_pixel-style/tree/seventeen) — `vendor/pixel-style` (`seventeen`)

| # | Commit | Author | Subject |
| :-: | :--- | :--- | :--- |
| 1 | [`a0704df`](https://github.com/FinalEditing/android_vendor_pixel-style/commit/a0704df0ac4da8136bd53fa6cf6ab9ecaebb3abb) | AbdoElbanaa | pixel-style: Enable Pixel AI, Live Translate, and smart features overlays |

### [`FinalEditing/android_vendor_rising`](https://github.com/FinalEditing/android_vendor_rising/tree/seventeen) — `vendor/rising` (`seventeen`)

| # | Commit | Author | Subject |
| :-: | :--- | :--- | :--- |
| 1 | [`b384993`](https://github.com/FinalEditing/android_vendor_rising/commit/b384993bf0981fe6dbebaddf48040228fa4b319b) | AbdoElbanaa | overlays: Sync Pixel AI and AiAi DeviceConfig flags |

### [`FinalEditing/android_hardware_interfaces`](https://github.com/FinalEditing/android_hardware_interfaces/tree/seventeen) — `hardware/interfaces` (`seventeen`)

| # | Commit | Author | Subject |
| :-: | :--- | :--- | :--- |
| 1 | [`4cbec081a3`](https://github.com/FinalEditing/android_hardware_interfaces/commit/4cbec081a349c8cf30bb11a154be1020cbce3495) | AbdoElbanaa | wifi: aidl: Fix bridged AP creation failure cleanup and add unit tests |

### [`FinalEditing/android_hardware_lineage_interfaces`](https://github.com/FinalEditing/android_hardware_lineage_interfaces/tree/lineage-24.0) — `hardware/lineage/interfaces` (`lineage-24.0`)

| # | Commit | Author | Subject |
| :-: | :--- | :--- | :--- |
| 1 | [`fc4ec1e`](https://github.com/FinalEditing/android_hardware_lineage_interfaces/commit/fc4ec1ebe408aa13a2d3644325bf36070f066908) | AbdoElbanaa | biometrics: fingerprint: Support configurable max_enrollments_per_user (default 25) |

### [`FinalEditing/android_hardware_xiaomi`](https://github.com/FinalEditing/android_hardware_xiaomi/tree/lineage-24.0) — `hardware/xiaomi` (`lineage-24.0`)

| # | Commit | Author | Subject |
| :-: | :--- | :--- | :--- |
| 1 | [`7e78589`](https://github.com/FinalEditing/android_hardware_xiaomi/commit/7e7858973102ee24b2e49bd8c9f7351d14a3fd93) | Alcatraz323 | Implement DSPVolumeSynchronizer |
| 2 | [`e594cf4`](https://github.com/FinalEditing/android_hardware_xiaomi/commit/e594cf48eba1ae5fe6c8dd51bad045ee6bfcb711) | AbdoElbanaa | aidl: fingerprint: Support configurable max_enrollments_per_user (default 25) |

### [`FinalEditing/android_bootable_deprecated-ota`](https://github.com/FinalEditing/android_bootable_deprecated-ota/tree/lineage-24.0) — `bootable/deprecated-ota` (`lineage-24.0`)

| # | Commit | Author | Subject |
| :-: | :--- | :--- | :--- |
| 1 | [`3b76bb9`](https://github.com/FinalEditing/android_bootable_deprecated-ota/commit/3b76bb998f84f47896d6da5a2b01b0c149456c7c) | AbdoElbanaa | updater: Drop LP_PARTITION_ATTR_READONLY for RW dynamic partitions |

### [`FinalEditing/android_build`](https://github.com/FinalEditing/android_build/tree/seventeen) — `build/make` (`seventeen`)

| # | Commit | Author | Subject |
| :-: | :--- | :--- | :--- |
| 1 | [`272f6f10b4`](https://github.com/FinalEditing/android_build/commit/272f6f10b48f59ddda3be9ce034da1d450d9a182) | AbdoElbanaa | releasetools: Drop readonly attribute when building super image for RW partitions |

### [`FinalEditing/android_system_fs_fs_mgr`](https://github.com/FinalEditing/android_system_fs_fs_mgr/tree/cnb) — `system/fs/fs_mgr` (`cnb`)

| # | Commit | Author | Subject |
| :-: | :--- | :--- | :--- |
| 1 | [`ac85f57`](https://github.com/FinalEditing/android_system_fs_fs_mgr/commit/ac85f576d084eb8b92554c7109357da17274bbe1) | AbdoElbanaa | fs_mgr: Force dynamic logical partitions writable in dm-linear |

### [`FinalEditing/vendor_dolby`](https://github.com/FinalEditing/vendor_dolby/tree/v1.3) — `vendor/dolby` (`v1.3`)

| # | Commit | Author | Subject |
| :-: | :--- | :--- | :--- |
| 1 | [`ddfe18e990`](https://github.com/FinalEditing/vendor_dolby/commit/ddfe18e990a73f4218ee7e8cdaf2b52efb63b121) | Arindam Bhattacharjee | dolby: DolbyDaxUI: Redesign DolbyDaxUI with Material 3 |
| 2 | [`cac71ca1ac`](https://github.com/FinalEditing/vendor_dolby/commit/cac71ca1acd66c9ccc190fbae91ca9b3e4ca25a7) | Arindam Bhattacharjee | Dolby: DolbyDaxUI: Improvement related to profile switching, while device audio route change |
| 3 | [`ad46ea47b5`](https://github.com/FinalEditing/vendor_dolby/commit/ad46ea47b521344039783389deb8030803e53d9b) | Arindam Bhattacharjee | dolby: DolbyDaxUI: Ensure reliable bidirectional Bluetooth Spatial Audio sync |
| 4 | [`896f47b72d`](https://github.com/FinalEditing/vendor_dolby/commit/896f47b72d4819734555dc8f9b8c6bf240d30e94) | Arindam Bhattacharjee | dolby: DolbyDaxUI: Add 3 selectable Graphic Equalizer styles and dB value toggle |
| 5 | [`4063df04b0`](https://github.com/FinalEditing/vendor_dolby/commit/4063df04b024d0f24ee6d7c716a86011b8428b8b) | Arindam Bhattacharjee | dolby: DolbyDaxUI: Switch Settings and profile configuration to borderless Material 3 cards |

### [`FinalEditing/android_hardware_sony_timekeep`](https://github.com/FinalEditing/android_hardware_sony_timekeep/tree/lineage-24.0) — `hardware/sony/timekeep` (`lineage-24.0` — Upstream Mirror)

- Mirrors upstream HEAD [`f6b29148a0`](https://github.com/FinalEditing/android_hardware_sony_timekeep/commit/f6b29148a02ca400c65b9d32825ae75dc277462d).

### [`FinalEditing/ObsidianStudio`](https://github.com/FinalEditing/ObsidianStudio/tree/main) — `ObsidianStudio (Standalone App)` (`main`)

| # | Commit | Author | Subject |
| :-: | :--- | :--- | :--- |
| 1 | [`f1e93d71e9`](https://github.com/FinalEditing/ObsidianStudio/commit/f1e93d71e904fe817f6e143409a2f5a55c614d13) | AbdoElbanaa | feat: initial release of Obsidian Studio v1.0.0-Obsidian |
| 2 | [`fd13e39310`](https://github.com/FinalEditing/ObsidianStudio/commit/fd13e39310a29a7f86c6dfa489d83b4d2624d014) | AbdoElbanaa | feat(ai): integrate Obsidian AI Engine v1.1.0 with kernel bridge & standalone settings |
| 3 | [`71045f84ab`](https://github.com/FinalEditing/ObsidianStudio/commit/71045f84ab3ea93e62365aea0719d771867c79d4) | AbdoElbanaa | fix(root): enforce verified uid=0 KazeSU root I/O and auto-reconnect on resume |
| 4 | [`945889ad3e`](https://github.com/FinalEditing/ObsidianStudio/commit/945889ad3e60b9a91790e177675b610c7c3a3509) | AbdoElbanaa | fix(sensors,ai,analytics): filter BCL zones, read GPU/SuSFS accurately, calibrate AI thermal guard, and auto-start session analytics (v1.1.2) |
| 5 | [`840e29a41b`](https://github.com/FinalEditing/ObsidianStudio/commit/840e29a41bbb2900b202d189782406d9fd7e7967) | AbdoElbanaa | perf(root,sysfs,ui): fix persistent su termination bug, batch sysfs I/O 30x faster, prefer hardware BYPASS_VOTER, and add optimistic UI (v1.1.3) |
| 6 | [`89b5fd9612`](https://github.com/FinalEditing/ObsidianStudio/commit/89b5fd9612f8c48f62de41b2e2d159f0c2888278) | AbdoElbanaa | fix(profiles,cpu): align util_margin to kernel percentage range (100-200%) and respect QTI cpuidle (v1.1.4) |
| 7 | [`8b6145fdaa`](https://github.com/FinalEditing/ObsidianStudio/commit/8b6145fdaa08429689c180f255122aaa2341d05b) | AbdoElbanaa | feat(display,vibration): split Display & Vibration studios, add AW8624 + system haptics customizations & persistent boot/drift restore (v1.1.5) |

---

## RisingOS-Revived `seventeen` Upstream Sync (`seventeen-sync-20261224`)

Staging branches synced onto `RisingOS-Revived` `seventeen` HEAD (up through 2026-12-19). Incomplete `seventeen-qpr2` branches (2026-12-21 – 2026-12-24) were intentionally excluded.

### Backups Created
- `backup/dynamic-island-20261224` on `android_frameworks_base`, `android_packages_apps_Personalizations`, `android_packages_apps_VendorSupport`, and `android_packages_apps_Launcher3` (preserving the pre-sync Dynamic Island + Split Secondary Bubble state).

### Key Decisions & Compatibility Notes
- **Lunaris Bar Migration:** Adopted upstream's new Lunaris Bar across `frameworks/base`, `Personalizations`, and `Launcher3` (replacing legacy Dynamic Island).
- **GameSpace Rebrand (`com.crdroid.gamespace`):** Synced `packages/apps/GameSpace` to upstream `seventeen` (strict superset including crosshair, music controls, caller HUD, screen record toggle, FPS graph, DT2S disable, Material 3 Expressive Compose UI, Glass/Tinted styles, carousel library, Telecom routing).
- **LockStyles & ClockMaker:** Preserved upstream's newer `ClockDesignView`/`ClockGlassController`/`ClockStyle`/`WallpaperDepthUtils` + DE storage support, re-applied RisingOS Direct Boot/provider guards/compact notification icon settings, and restored `ACTION_USER_UNLOCKED` refresh in `ClockGlassWallpaper.kt`.
- **OmniJawsClient:** Skipped legacy `com.android.internal.util.android.OmniJawsClient` AQI commit in `frameworks/base` because upstream removed it in favor of the `packages/services/OmniJaws` Kotlin `OmniJawsClient` library (zero remaining callers).
- **Quick Tap / Trust / Validators:** Reused upstream `lineage-sdk` `sHardwareKeyActionvalidator` (0–25) and `KEY_QUICK_TAP_ACTION*` + `PhoneWindowManager` handler; retained `AMBIENT_DISPLAY` screen-off support; skipped obsolete Trust onboarding commit.
- **Settings Battery Telemetry:** Kept live 1s `BatteryHardwareReader` telemetry while also honoring upstream's optional `ro.rising.battery_capacity` override.
- **FaceUnlock Restoration:** Restored `FaceUnlock` package/permission inclusion in `vendor/lineage/config/common.mk` (removed upstream in `1239c0fa3f`).
- **BatteryCare & SELinux (`device_xiaomi_miatoll` / `17-sync-20261224`):** Committed local BatteryCare calibration/diagnostics suite + `init.target.rc` + vendor SELinux rules; verified compatible with upstream `system/sepolicy` `1e394d5db9` (exempts `system_app` from `sysfs_batteryinfo` read `neverallow`).
- **Unchanged / Already Up-to-Date on `seventeen`:** `android_build`, `android_packages_apps_FaceUnlock`, `android_packages_apps_LMOFreeform`, `android_packages_apps_VendorSupport`, `android_packages_apps_Sandbox`, `android_vendor_gms`, `android_vendor_pixel-style`.
