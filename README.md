# PixelOS 17 Unofficial — Samsung Galaxy Tab S8+ 5G (`SM-X806B` / `gts8p`)

Unofficial **PixelOS 17** (Android 17 / Baklava, `CP2A.260605.016`) ROM for **Samsung Galaxy Tab S8+ 5G (`SM-X806B` / `gts8p`, Qualcomm Snapdragon 8 Gen 1 `SM8450`)**.

---

## Release Info (`v1.0`)
- **ROM**: PixelOS 17 Unofficial (`lineage_gts8p-trunk_staging-userdebug`)
- **Version**: `v1.0` (`CUSTOM_VERSION=gts8p-17.0-20261217-0643`)
- **Build ID**: `CP2A.260605.016`
- **Kernel**: `5.10.226` (KernelSU-Next + SUSFS + LZ4 + 8GB ZRAM)
- **Maintainer**: `honhan0904`
- **Merged ZIP SHA256**: `33d5d28b30bcd6e2c1783aeac0c771de8c1aa42e15f1663ef0a224ac9e83fa9b`

---

## ROM Features

### Kernel & Performance
- **KernelSU-Next** built-in with **SUSFS** at kernel level.
- **LZ4** compression with **8 GB ZRAM** enabled by default.
- **Thermal throttle disabled** for sustained gaming/workloads.
- Built-in Play Integrity Fix removed from ROM so users can manage modules cleanly.

### Connectivity, 4G/5G & VoLTE (`SM-X806B`)
- **Mobile Data (`rmnet_data0`)**: Stock `SM-X806B` RIL data XMLs (`pdpcnt-conf.xml`, `mtu-conf.xml`, `data/netmgr_config.xml`, `data/dsi_config.xml`).
- **4G `LTE_CA` + 5G `NR_NSA`**: `sehradiomanager` (`FW_READY=1` via `ISehRadio@2.2` with null/retry guard) + `Smart5gService` disabled so `libsec-ril.so` never falls back to 3G/H+.
- **VoLTE**: Integrated LineageOS 24.0 **Generic IMS** (`ImsStack`, `Iwlan`, `QualifiedNetworksService`, `ImsMedia`, `CarrierSettings`, optional IPsec algorithms, and `CarrierSettingsOverlayGts8p`).

### Tablet UI, SystemUI & Customization
- **HNStuff v2.3** (2-pane Material Tablet Settings app included):
  - Custom Quick Settings **rows & columns** layout.
  - **Brightness Slider position** toggle (Top / Bottom in SceneContainer Quick Settings).
  - **Hide Navigation Pill** (`persist.sys.nav_pill_hide`) — also zeros `navigationBars` inset in `TaskbarInsetsController` so WebAPKs/edge-to-edge apps render full-screen with no bottom colored bar while keeping gesture swipe navigation intact.
  - **Vibrator tuning** (`click_duration`, `tick_duration`, `texture_tick_duration`).
- **Launcher**: `Launcher3QuickStep` as the default system launcher.

### Hardware & Peripherals
- **S-Pen** support.
- **Samsung Book Cover** (Hall sensor) auto screen wake/sleep.
- **Audio & Assistant**: Microphone recording gain fixed; Circle to Search & Voice Match / Hey Google support.

---

## Flashing Instructions
Because GitHub Releases has a 2 GiB per-file limit, `PixelOS-17-Unofficial-SM-X806B-v1.0.zip` (`2.58 GiB`) is split into two parts:
1. Download `PixelOS-17-Unofficial-SM-X806B-v1.0.zip.001`, `PixelOS-17-Unofficial-SM-X806B-v1.0.zip.002`, and `PixelOS-17-Unofficial-SM-X806B-v1.0.zip.sha256` from the **Releases** page.
2. Merge & verify:
   - **Windows (CMD)**:
     ```cmd
     copy /b PixelOS-17-Unofficial-SM-X806B-v1.0.zip.001 + PixelOS-17-Unofficial-SM-X806B-v1.0.zip.002 PixelOS-17-Unofficial-SM-X806B-v1.0.zip
     ```
   - **Linux / macOS**:
     ```bash
     cat PixelOS-17-Unofficial-SM-X806B-v1.0.zip.001 PixelOS-17-Unofficial-SM-X806B-v1.0.zip.002 > PixelOS-17-Unofficial-SM-X806B-v1.0.zip
     sha256sum -c PixelOS-17-Unofficial-SM-X806B-v1.0.zip.sha256
     ```
3. Reboot into Recovery and run `adb sideload PixelOS-17-Unofficial-SM-X806B-v1.0.zip` (format data if coming from stock/another ROM).

---

## Build Instructions

### 1. Sync Base ROM Source (PixelOS / LineageOS 17 / Android 17)
```bash
mkdir -p pixelos-gts8p && cd pixelos-gts8p
repo init -u <pixelos-manifest-url> -b <branch> --git-lfs
repo sync -c -j$(nproc) --force-sync --no-clone-bundle --no-tags
```

### 2. Clone Device, Kernel, Vendor & Generic IMS
- **Device tree (`device/samsung/gts8p`)**:
  ```bash
  git clone https://github.com/gts8wifi-lineageos-dev/android_device_samsung_gts8wifi.git device/samsung/gts8p
  ```
- **Kernel (`kernel/samsung/sm8450`)**:
  ```bash
  git clone https://github.com/honhan0904/Samsung_Kernel_sm8450_common_gts8x kernel/samsung/sm8450
  ```
- **Kernel modules (`kernel/samsung/sm8450-modules`)**:
  ```bash
  git clone https://github.com/gts8wifi-lineageos-dev/android_kernel_samsung_sm8450-modules kernel/samsung/sm8450-modules
  ```
- **Vendor blobs (`vendor/samsung/gts8p`)**: Extract from stock `SM-X806B` firmware (with stock `pdpcnt-conf.xml`, `mtu-conf.xml`, `data/netmgr_config.xml`, `data/dsi_config.xml` in `proprietary/vendor/etc/`)
- **Generic IMS (`hardware/lineage/generic-ims`)**:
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
Output OTA package: `out/target/product/gts8p/lineage_gts8p-ota.zip`.
