# Known Issues, Limitations & Anti-Patterns

This document catalogs verified bugs, platform limitations, risky areas, and previously attempted approaches that must NOT be repeated.

---

## 1. Deployment & Environment Traps (HIGH RISK)

### 1.1 `docker compose restart hmdm` Does NOT Reload `.env` (Causes Silent Config Reversion)
* **What Happened:** After editing `hmdm-docker/.env` and `volumes/hmdm-config/ROOT.xml` for a new LAN IP, running `docker compose restart hmdm` kept the container's **old** environment variables (`FORCE_RECONFIGURE=true` and old `BASE_DOMAIN`), causing `docker-entrypoint.sh` to overwrite `ROOT.xml` back to the old IP and breaking QR code URLs.
* **Rule:** Always run `docker compose up -d` (not `restart`) whenever `.env` changes so Docker recreates the container with fresh environment variables. Keep `FORCE_RECONFIGURE=` empty after initial setup.

### 1.2 Live Docker Container Runs Prebuilt WAR (`5.41.1`) vs Source Tree (`5.41.4`)
* **Risk:** Editing files in `hmdm-server-5.41.4/` does **NOT** automatically update the running Docker container (`headwindmdm/hmdm:0.1.9` expands `hmdm-5.41.1-os.war` into `hmdm-docker/volumes/webapps/ROOT/`).
* **Mitigation:**
  * For frontend-only edits (`*.html`, `*.js`), copy modified files to `hmdm-docker/volumes/webapps/ROOT/...` **and** update `plugins.javascriptmodulefile` with a cache-busting query param (`?v=N`) if editing plugin JS loaded by `$ocLazyLoad`.
  * For Java backend edits, rebuild `launcher.war` with `mvn install` and replace `ROOT.war` (or update `Dockerfile`/`HMDM_URL`).
  * Warning: If Tomcat detects a newer WAR timestamp on restart, `ExpandWar` deletes and re-expands `volumes/webapps/ROOT/`, which would overwrite manual frontend hotfixes unless re-copied or baked into the WAR.

### 1.3 LAN IP Change Incomplete DB Update (`urlarm64` / `urlarmeabi`)
* **What Happened:** Updating only `applicationversions.url` left `urlarmeabi` on `DeskIn` pointing to an old IP (`192.168.1.134` while the host was `192.168.1.152`).
* **Rule:** Any host/IP migration SQL MUST update all three URL columns: `url`, `urlarm64`, and `urlarmeabi`.

### 1.4 Browser Cross-Origin Login Loop on QR Code Button
* **Cause:** `devices.controller.js:408` navigates `$window.open(device.configuration.baseUrl + "/#/qr/...", "_self")`. If admin logs in via `http://localhost` while `base.url` is `http://<LAN_IP>`, clicking QR code redirects to a different origin without session cookies and prompts login again.
* **Workaround:** Access the dashboard using the same host/IP configured in `ROOT.xml` `base.url`.

### 1.5 Browser Caching of `$ocLazyLoad` Plugin JS
* **Cause:** Tomcat serves static plugin JS with `ETag`/`Last-Modified`. After hot-patching `deviceinfo.module.js`, browsers served stale JS while loading fresh `info.html`, causing new buttons (`Check Hardware`) to do nothing on click.
* **Workaround:** Bump `?v=N` in PostgreSQL `plugins.javascriptmodulefile` (currently `?v=6` for `deviceinfo`).

---

## 2. Android Signage Hardware & OS Limitations

### 2.1 SELinux Blocks Shell Commands in Non-Root App Context
* **Observed Failures:**
  * `media volume --stream 3 --set 10` on `s2001` -> `sh: media: inaccessible or not found`.
  * `wm size` on `s4000` -> `cmd: Can't find service: window`.
  * `cat /sys/class/graphics/fb0/virtual_size` on `s4000` -> blocked/empty.
  * `cat /sys/class/thermal/thermal_zone0/temp` on `s4000` -> `Permission denied`.
* **Rule:** Do **NOT** assume granting all Android runtime permission popups grants shell/ADB/root access. Use Android Java APIs inside `hmdm-android` (e.g., `AudioManager`, `WindowManager`/`DisplayMetrics`) whenever shell commands hit SELinux walls.

### 2.2 `GPS` Policy Causes Infinite Settings Popup Loop on Signage
* **Cause:** Signage hardware lacks GPS chips and GMS Location Services. Toggling Location ON in Android snaps back to OFF. If `Configurations -> Common settings -> GPS` is set to `Enabled` or `Disabled`, `StatusControlService` triggers `ACTION_LOCATION_SOURCE_SETTINGS` every 10 seconds indefinitely.
* **Rule:** Always keep `GPS = Any` (`null`) for signage configurations.

### 2.3 Split APK Upload Blocks Compatible `arm64-v8a` Devices
* **Observed on `s2001`:** Uploading `DeskIn_3.3.5.2_v7a.xapk` with `Native code = armeabi-v7a` (`split = true`) left `urlarm64 = NULL`, causing `s2001` (`arm64-v8a`) to receive no URL and skip installation.
* **Rule:** Upload single-binary APKs/XAPKs as **`None (universal APK)`** (`split = false`) unless providing separate binaries for both `armeabi-v7a` and `arm64-v8a`.

### 2.4 XAPK Installer Does Not Copy `.obb` Assets
* **Cause:** `XapkUtils.extract()` (`hmdm-android/app/src/main/java/com/hmdm/launcher/util/XapkUtils.java:64`) only extracts `*.apk` entries. 3D/Unity apps missing `.obb` assets launch with black textures/scenes.
* **Workaround:** Push `.obb` files separately via the **Files** tab to `Android/obb/<package_id>/<filename>.obb`.

### 2.5 Official YouTube APK Incompatible Without GMS
* **Do Not Repeat:** Uploading `com.google.android.youtube` from APKPure fails with `INCOMPATIBLE` on non-GMS signage due to missing GMS/shared libraries. Use **SmartTube Universal (`org.smarttube.stable`)** or Web-page shortcuts instead.

### 2.6 Device `s4000` Auto-Shutdown / Power Behavior (NEEDS VERIFICATION)
* **Observed:** `s4000` (`com.mk.ifpd.digitalsignage`, Android 9, `armeabi-v7a`) reported intermittent auto-shutdowns and `batteryLevel: 42`, with `kioskscreenon` unset in `Signage Kit`. Contains vendor settings package `com.mk.ifpd.settings`.
* **Status:** `NEEDS VERIFICATION` whether disabling ECO/Power timers in `com.mk.ifpd.settings`, enabling `Screen always on`, or checking AC power resolved the issue permanently.

### 2.7 3D Golf Simulation Black Grass Texture (NEEDS VERIFICATION)
* **Observed:** A 3D golf simulation app failed to render grass (rendered black) on signage hardware. Likely caused by missing `.obb`, outdated Android 9 WebView (if WebGL), or signage GPU lacking OpenGL ES 3.1+/Vulkan/ASTC.
* **Status:** Root cause on the specific device/app is `UNKNOWN / NEEDS VERIFICATION` (no GPU `SurfaceFlinger` output or app logcat was captured in this session).

### 2.8 Bluetooth Peripheral Auto-Connect on Android 9 Signage (NEEDS VERIFICATION)
* **Observed:** Bluetooth settings screen can be opened via Push `intent` (`android.settings.BLUETOOTH_SETTINGS`), and Bluetooth is active, yet a touch-device app did not auto-connect. On Android 9, BLE/BT discovery by third-party apps requires both OS Location ON and app `ACCESS_FINE_LOCATION` permission, plus BLE hardware support (`android.hardware.bluetooth_le`) or prior manual pairing.
* **Status:** Final resolution on the signage unit is `NEEDS VERIFICATION`.

---

## 3. Open-Source Edition Limitations & Codebase Debt

* **Stubbed Pro Features (`hmdm-android/app/src/main/java/com/hmdm/launcher/pro/`):** `ProUtils.java` and `DetailedInfoWorker.java` are empty stubs in the open-source build. True COSU Kiosk locking, status-bar overlay blocking, usage-stats app blocking, and automatic periodic `DetailedInfo` telemetry are inactive unless implemented custom or licensed from Headwind MDM.
* **200-Character Shell Output Truncation:** `PushNotificationProcessor.runCommand()` (`PushNotificationProcessor.java:355-358`) truncates command stdout/stderr to 200 characters before logging to `RemoteLogger`. Long `pm list` or `dumpsys` outputs will be cut off.
* **Reset Button Hidden After Initial Config Load:** `MainActivity.java:1543-1544` hides the Network Error dialog's Reset button once `settingsHelper.getConfig() != null`. Do not instruct operators to use Network Error -> Reset on already-enrolled devices; use the right-edge Key icon -> Admin Panel -> `Change Server URL`.
* **No Automated Test Coverage for Customizations:** `ExampleInstrumentedTest.java` is an empty placeholder; there are no automated tests covering `Check Hardware` UI or the `DisplayMetrics` fallback.
* **`hmdm-android/app/build.gradle` Default `BASE_URL`:** Still contains `http://192.168.1.103` (the initial dev LAN IP) -- should be updated to the production VPS IP/domain before building release APKs for fleet rollout.
