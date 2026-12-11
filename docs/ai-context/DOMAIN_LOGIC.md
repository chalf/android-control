# Domain Logic & Business Rules

## 1. Target Domain & Environment Constraints

This system manages **Android Digital Signage and Interactive Flat Panel Displays (IFPD)** (such as Rockchip/Allwinner AOSP boards and `com.mk.ifpd.*` interactive panels):
* **No Google Play Services (Non-GMS):** Devices lack GMS, FCM, and Google Setup Wizard. Push notifications MUST rely on the built-in MQTT broker (port `31000`) or HTTP Long Polling, never FCM.
* **Restricted Vendor ROMs:** Many signage ROMs strip Android Settings menus (no Apps list, no Bluetooth menu, no USB Debugging toggle, no Clear Data UI) and enforce strict SELinux rules on `untrusted_app` processes.
* **No Camera / No Touchscreen / No GPS:** Provisioning via QR code or assuming touchscreen/GPS hardware is unreliable. Devices are often provisioned manually via USB mouse + APK sideloading.
* **Multi-Architecture Fleet:** Fleet includes both 32-bit `armeabi-v7a` (e.g., `s4000`, Android 9) and 64-bit `arm64-v8a` (e.g., `s2001`, Android 9) hardware.

---

## 2. Core Business Workflows

### 2.1 Application Lifecycle (`Applications` -> `Configurations` -> `Devices`)
1. **Upload vs Deployment Separation:** Uploading an APK/XAPK in the **Applications** tab only registers it in the server repository (`applications` + `applicationversions`). It is **NOT** deployed to devices until linked inside a **Configuration** (`configurationapplications`) with `action = 1` (`Install`).
2. **System Apps vs Downloadable Apps:**
   * Apps with `version = '0'` and `url = NULL` are **System Apps** pre-installed in the device ROM.
   * Per `hmdm-android/app/src/main/java/com/hmdm/launcher/util/InstallUtils.java` (lines 97-100), if `application.getUrl()` is null/empty and `!application.isRemove()`, the Android client skips installation. System Apps exist in Configurations strictly to **Allow (`action = 1`)** or **Block (`action = 0`)** and toggle launcher icon visibility.
3. **Configuration Application Action Semantics (`configurationapplications.action`):**
   * Verified in `ConfigurationDAO.java` (line 104), `ApplicationDAO.java` (lines 436-464), `DeviceStatusService.java` (lines 117-132), and `configuration.html` (lines 638-653):
   * `action = 1` (**Install** / **Allow**): Deploy and install APK (or allow system app).
   * `action = 0` (**Do not install** / **Block**): Remove link from configuration. **Does NOT uninstall** an already-installed app on the device; only ignores it and hides it from MDM launcher.
   * `action = 2` (**Delete**): Sets `remove = true` in sync payload. Actively instructs the Android client to **uninstall** the package from the device.
4. **Application Deletion Invariant (Dashboard Trash Button Disabled):**
   * Verified in `hmdm-server-5.41.4/server/src/main/webapp/app/components/main/view/applications.html` (lines 101-105): an app cannot be deleted from the **Applications** repository (`deletionProhibited = true`, error `error.application.config.reference.exists`) if **any** Configuration references it -- including when its action is `Delete` (`action = 2`).
   * **Rule:** To delete an app from the repository, all referencing Configurations must first set its action to **`Do not install`** (`action = 0`) and save.
5. **CPU Architecture & Split APK Matching:**
   * The Android client sends its CPU ABI in header `X-CPU-Arch` (`Build.CPU_ABI`).
   * When an `applicationversions` record has `split = true`, the server selects `urlarm64` for `arm64-v8a` devices and `urlarmeabi` for `armeabi-v7a` devices.
   * **Critical Gotcha (Observed on `s2001` with DeskIn):** If `split = true` and `urlarm64` is NULL while only `urlarmeabi` is populated, an `arm64-v8a` device receives **no download URL** and silently skips installation -- even though Android 9 `arm64-v8a` natively executes `armeabi-v7a` APKs. Unless separate per-ABI binaries are provided for both architectures, APKs/XAPKs should be uploaded as **`None (universal APK)`** (`split = false`).
6. **XAPK (Split APK) Installation:**
   * Supported natively on both server (`en_US.js`: `.apk or .xapk`) and Android client (`XapkUtils.java`).
   * `XapkUtils.extract()` unzips only entries ending in `.apk` and commits them in a single `PackageInstaller` session (Android 5.0+).
   * **Constraint:** `XapkUtils` does **NOT** copy `Android/obb/` directories. OBB assets must be pushed separately via the **Files** tab to `Android/obb/<package_id>/<file>.obb`.
7. **Self-Updating MDM Agent:**
   * The app displayed as `MDM Agent` on devices (`white_app_name` in `strings.xml`) and `Headwind MDM` on the dashboard share package ID `com.hmdm.launcher`.
   * Uploading a higher `versionCode`/`versionName` (e.g., `6.41`) to `Headwind MDM` -> `Versions` and clicking `Upgrade` in **Configurations -> Applications** triggers MQTT push downloads across devices. Silent install requires Device Owner or System privileges; regular-privilege devices auto-download and prompt once to confirm install.

### 2.2 File Distribution Workflow (`Files` -> `Configurations` -> `Devices`)
1. Uploading to the **Files** tab (`uploadedfiles`) stores the file on server disk (`volumes/work/files/`). Linking it in **Configurations -> Files** (`configurationfiles`) triggers device sync.
2. **Device Path Resolution (`InstallUtils.getFileByPath()`, lines 289-296):**
   * Standard path (e.g., `/Movies/ad.mp4` or `Android/obb/...`): resolved relative to `Environment.getExternalStorageDirectory()` (`/storage/emulated/0/`).
   * Double-slash prefix (`//path/to/file`): strips one leading slash and resolves relative to root `/` (requires root/system privileges).
3. **Template Variable Substitution (`MainActivity.createFileFromTemplate()`, lines 2914-2924):**
   * When `replaceVariables = true` on a text file, the client replaces `DEVICE_NUMBER`, `CUSTOM1`, `CUSTOM2`, and `CUSTOM3` before writing to disk.
4. **Remote File Deletion:** Checking **Remove** (`configurationfiles.remove = true`) instructs devices to delete the file from storage.

### 2.3 Device Privilege Tiers & Behavioral Rules
Android enforces strict separation across three privilege tiers (never assume clicking "Allow" on runtime dialogs grants shell/system access):
* **Tier 1 -- Standard App + Runtime Permissions + Device Admin:** Can sync configs/files, display launcher, adjust volume via `AudioManager.setStreamVolume()` (`Utils.setVolume()`), run non-restricted shell commands, and open Settings/System Intents. **Cannot** silently install/uninstall APKs, execute SELinux-blocked shell binaries (`/system/bin/media`, `cmd window` on strict ROMs), lock volume buttons, or force reboot.
* **Tier 2 -- Device Owner (`adb shell dpm set-device-owner com.hmdm.launcher/.AdminReceiver`):** Requires zero accounts on device. Enables silent APK/XAPK install & uninstall, `Lock volume`, `grantPermissions`, `reboot`, and Kiosk/user restrictions.
* **Tier 3 -- System App (`/system/priv-app` + platform key + `SYSTEM_PRIVILEGES = true` in `app/build.gradle`):** Enables protected manifest permissions (`REBOOT`, `WRITE_SETTINGS`, `MASTER_CLEAR`), `AppOpsManager` reflection auto-grants, and XML Device Owner self-provisioning (`SystemUtils.becomeDeviceOwnerByXmlFile()`).

### 2.4 Device Status & Installed App Reporting Invariant
* **`Installation status` in Detailed Information (`DeviceInfoProvider.java`, lines 74-105):** Intentionally reports **only** applications configured in the device's assigned `Configuration` (`config.getConfig().getApplications()`), NOT all 150-300 packages installed on Android. Do not mistake this for a bug.
* **`StatusControlService` Enforcement Loop (`StatusControlService.java`, lines 120-180):** Runs every 10 seconds to enforce `bluetooth`, `wifi`, `gps`, and `mobileData` settings from `ServerConfig`.
  * **Critical Signage Invariant:** In **Configurations -> Common settings**, **`GPS` MUST be set to `Any` (`null`)** on signage devices lacking GPS hardware. Setting `GPS` to `Enabled` or `Disabled` causes an infinite 10-second loop popping open `ACTION_LOCATION_SOURCE_SETTINGS` because `LocationManager.isProviderEnabled(GPS_PROVIDER)` stays `false`.

### 2.5 Server URL & LAN IP Change Workflows
* **On-Device Manual Change (Works even when offline, no Android Settings needed):**
  * Three semi-transparent management icons are rendered vertically centered on the **right edge** of `MainActivity` (`createManageButton`, lines 1398-1472): Key icon (`exitView`), Info icon (`infoView`), Update icon (`updateView`).
  * Long-pressing the **Key icon** (or tapping it **6 times within 3 seconds** when focused via D-pad) opens the admin password dialog (default password configured in `Common settings`, fallback `12345678` in `MainActivity.java:2664`) -> `AdminActivity` -> **Change Server URL**.
  * **Edge Case (`MainActivity.java`, lines 1541-1545):** The **Reset** button on the Network Error dialog is **hidden** once a device has loaded a configuration (`settingsHelper.getConfig() != null`). It only appears during first-time manual setup.
* **Remote Migration (Only while device is still online with old server):**
  * Set **Configurations -> MDM Settings -> `New server URL`** -> Save -> client executes `MigrationHelper` (`ConfigUpdater.java:250-279`).
  * Or send Push `adminPanel` (opens `AdminActivity` directly without password) or `clearAppData` (`{"pkg": "com.hmdm.launcher"}`).

### 2.6 Remote Hardware Diagnostics (`Check Hardware`)
* Because `DetailedInfoWorker.java` is a Pro-only stub in the open-source Android client, periodic telemetry (`deviceMemoryTotal`, `deviceMemoryAvailable`) is not sent automatically.
* Instead, the customized Dashboard **Check Hardware** button (`deviceinfo.module.js`) sends 4 `runCommand` pushes and polls `plugin_devicelog_log` for results:
  1. `CPU`: `echo "Cores: $(grep -c ^processor /proc/cpuinfo)" && getprop ro.product.cpu.abi`
  2. `Screen`: `OUT=$(wm size 2>&1); echo "$OUT" | grep -q "Physical" && (echo "$OUT" && wm density) || (cat /sys/class/graphics/fb0/virtual_size 2>/dev/null; echo "DPI: $(getprop ro.sf.lcd_density)")`
  3. `RAM`: `cat /proc/meminfo | head -n 3` (parsed client-side into GB)
  4. `Storage`: `df -h /data`
* **Android Client Fallback (`PushNotificationProcessor.java`, lines 345-378):** In v6.41+, if a `runCommand` containing `"wm size"` fails to return `"Physical size"` or `"x"` (e.g., `cmd: Can't find service: window` due to SELinux on `s4000`), the client transparently falls back to Java `WindowManager.getDefaultDisplay().getRealMetrics()`.
* **Truncation Invariant:** `PushNotificationProcessor.runCommand()` truncates shell command output to **200 characters** before logging (`RemoteLogger.log` at `DEBUG` severity). Remote logging relies on the default active `VERBOSE` rule for `com.hmdm.launcher` in `plugin_devicelog_settings_rules`.
