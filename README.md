# PixelOS 17 Unofficial — Samsung Galaxy Tab S8+ 5G (`SM-X806B` / `gts8p`)

Unofficial PixelOS (Android 17 / Baklava, `CP2A.260605.016`) build for **Samsung Galaxy Tab S8+ 5G (`SM-X806B` / `gts8p`, Snapdragon 8 Gen 1 `SM8450`)**.

---

## Release Info (`v1.0`)
- **ROM Name**: PixelOS 17 Unofficial (`lineage_gts8p-trunk_staging-userdebug`)
- **Version**: `v1.0` (`CUSTOM_VERSION=gts8p-17.0-20261217-0643`)
- **Build ID**: `CP2A.260605.016`
- **Maintainer**: `honhan0904`
- **Merged ZIP SHA256**: `33d5d28b30bcd6e2c1783aeac0c771de8c1aa42e15f1663ef0a224ac9e83fa9b`

---

## Key Features & Fixes in v1.0
1. **Mobile Data, 4G LTE_CA & 5G NR_NSA (`SM-X806B`)**
   - Included stock `SM-X806B` RIL data XMLs (`pdpcnt-conf.xml`, `mtu-conf.xml`, `data/netmgr_config.xml`, `data/dsi_config.xml`) in `vendor/samsung/gts8p` to bring up `rmnet_data0`.
   - Added `sehradiomanager` (`hardware/samsung/ril/sehradiomanager`) with null/retry guard on `ISehRadio::getService` to send `FW_READY=1` via `ISehRadio@2.2`.
   - Disabled `Smart5gService` (`frameworks/base/services/core/java/com/android/server/Smart5gService.java`) so `ALLOWED_NETWORK_TYPES_REASON_POWER` never strips `NR`/`LTE_CA` (which previously triggered `libsec-ril.so` `ConvertRadioAccessFamilyToNetworkType` fallback to `HSPA+`).
2. **VoLTE (LineageOS 24.0 Generic IMS)**
   - Integrated [`LineageOS/android_hardware_lineage_generic-ims`](https://github.com/LineageOS/android_hardware_lineage_generic-ims) (`ImsStack`, `Iwlan`, `QualifiedNetworksService`, `ImsMedia`, `CarrierSettings`, SEPolicy).
   - Added `config_optionalIpSecAlgorithms` (`xcbc(aes)`, `rfc3686(ctr(aes))`) in `device/samsung/gts8p/overlay/frameworks/base/core/res/res/values/config.xml`.
   - Added `CarrierSettingsOverlayGts8p` disabling IMS QoS preconditions (`ims.support_sdp_precondition_bool=false`, `imsvoice.voice_on_default_bearer_supported_bool=true`).
3. **SystemUI, Taskbar & Launcher**
   - Restored `Launcher3QuickStep` as the sole default system launcher (removed Lawnchair).
   - Fixed SceneContainer Quick Settings brightness slider bottom toggle (`persist.sys.qs.brightness_bottom`).
   - Zeroed `navigationBars` inset in `TaskbarInsetsController.kt` when `persist.sys.nav_pill_hide` is enabled while preserving `mandatorySystemGestures` swipe navigation.
   - Bundled **HNStuff v2.3** (2-pane Tablet Settings UI for QS layout, brightness position, nav pill hide, and vibrator tuning; fixed boot script without `pkill`).

---

## Flashing Instructions
1. Download `PixelOS-17-Unofficial-SM-X806B-v1.0.zip.001`, `PixelOS-17-Unofficial-SM-X806B-v1.0.zip.002`, and `PixelOS-17-Unofficial-SM-X806B-v1.0.zip.sha256` from the **Releases** page.
2. Merge the two parts:
   - **Windows (CMD)**:
     ```cmd
     copy /b PixelOS-17-Unofficial-SM-X806B-v1.0.zip.001 + PixelOS-17-Unofficial-SM-X806B-v1.0.zip.002 PixelOS-17-Unofficial-SM-X806B-v1.0.zip
     ```
   - **Linux / macOS**:
     ```bash
     cat PixelOS-17-Unofficial-SM-X806B-v1.0.zip.001 PixelOS-17-Unofficial-SM-X806B-v1.0.zip.002 > PixelOS-17-Unofficial-SM-X806B-v1.0.zip
     sha256sum -c PixelOS-17-Unofficial-SM-X806B-v1.0.zip.sha256
     ```
3. Reboot into Recovery (Lineage/PixelOS Recovery or TWRP) and `adb sideload PixelOS-17-Unofficial-SM-X806B-v1.0.zip` (format data if coming from stock/another ROM).

---

## Build Instructions

### 1. Sync Base ROM Source (PixelOS / LineageOS 17 / Android 17)
```bash
mkdir -p pixelos-gts8p && cd pixelos-gts8p
repo init -u <pixelos-manifest-url> -b <branch> --git-lfs
repo sync -c -j$(nproc) --force-sync --no-clone-bundle --no-tags
```

### 2. Clone Device, Kernel, Vendor & Generic IMS
- Device tree: `device/samsung/gts8p`
- Vendor blobs: `vendor/samsung/gts8p` (plus stock `SM-X806B` `pdpcnt-conf.xml`, `mtu-conf.xml`, `data/netmgr_config.xml`, `data/dsi_config.xml` in `proprietary/vendor/etc/`)
- Kernel: `kernel/samsung/sm8450` & `kernel/samsung/sm8450-modules`
- Generic IMS:
  ```bash
  git clone https://github.com/LineageOS/android_hardware_lineage_generic-ims hardware/lineage/generic-ims
  ```

### 3. Apply Patches (Included in `patches/`)
```bash
git -C device/samsung/gts8p apply /path/to/patches/device_samsung_gts8p.patch
git -C frameworks/base apply /path/to/patches/frameworks_base.patch
git -C packages/apps/Launcher3 apply /path/to/patches/packages_apps_Launcher3.patch
git -C hardware/samsung/ril/sehradiomanager apply /path/to/patches/hardware_samsung_ril_sehradiomanager.patch
```

### 4. Build
```bash
source build/envsetup.sh
lunch lineage_gts8p-trunk_staging-userdebug
m bacon
```
Output OTA package will be generated at `out/target/product/gts8p/lineage_gts8p-ota.zip`.
