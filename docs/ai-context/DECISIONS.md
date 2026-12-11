# Architectural & Technical Decisions

This document records significant technical and product decisions made during the customization and deployment of **Android Control** (based on Headwind MDM), including rationale, alternatives considered/rejected, and trade-offs.

---

## DEC-001: Keep Android `minSdkVersion 26` (Android 8.0+) Instead of Downgrading to API 16

* **Context:** Initial goal mentioned supporting Android 4 or 6+ signage devices. `hmdm-android` v6.40+ sets `minSdkVersion 26` because `com.fasterxml.jackson` 2.21.1 requires API 26+.
* **Decision:** Keep `minSdkVersion 26` and all upstream library versions intact in `hmdm-android/app/build.gradle` (lines 42, 179-181).
* **Alternative Rejected:** Downgrading `minSdkVersion` to `16` and downgrading Jackson to `2.13.5` (explicitly rejected by project owner to avoid dependency/runtime compatibility regressions; all tested signage units run Android 9+).
* **Consequences / Trade-offs:** Clean, stable Gradle 8.13 builds with modern Retrofit 3 / Jackson 2.21 / WorkManager 2.9. Devices below Android 8.0 are unsupported unless Jackson is intentionally downgraded in the future.

---

## DEC-002: Deploy Server Locally via Docker Compose (`hmdm-docker`) in Plain HTTP Mode on Apple Silicon

* **Context:** The upstream `hmdm-server-5.41.4/hmdm_install.sh` targets Ubuntu Linux (`apt`, `tomcat9`, `iptables`, `certbot`). The development/staging host is an Apple Silicon (`arm64`) macOS machine with port `8080` occupied by `nginx` and port `5432` in use.
* **Decision:**
  * Use `hmdm-docker/` with `certbot` commented out and `PROTOCOL=http` for local LAN testing.
  * Pin `platform: linux/amd64` on `hmdm` (`headwindmdm/hmdm:0.1.9`) to run via Rosetta emulation on Apple Silicon.
  * Map ports `80:8080`, `8088:8080`, `31000:31000` (MQTT), and PostgreSQL `5433:5432`.
* **Consequences / Trade-offs:** Fast, reproducible local setup without modifying host Ubuntu scripts. However, Docker runs prebuilt `hmdm-5.41.1-os.war` rather than compiling `hmdm-server-5.41.4/` from source (creating a sync responsibility whenever server frontend/backend files are edited).

---

## DEC-003: Runtime-Editable Server URL Strategy Instead of Hardcoding Static IP Only

* **Context:** Local development router dynamically reassigns the Mac's LAN IP via DHCP (observed changing `.103` -> `.134` -> `.152`). Rebuilding and reinstalling APKs on every IP change is unacceptable.
* **Decision:** Keep `REQUEST_SERVER_URL = true` in `hmdm-android/app/build.gradle` (line 96) so `BASE_URL` acts only as an initial default. Rely on runtime URL switching via:
  1. On-device Admin Panel (right-edge Key icon -> `Change Server URL`).
  2. Remote migration (`Configurations -> MDM Settings -> New server URL` or Push `adminPanel` / `clearAppData`).
  3. Planned VPS migration with a fixed IP/domain to eliminate LAN DHCP churn permanently.
* **Consequences / Trade-offs:** No APK rebuild needed when IP changes, but changing the server IP still requires updating `.env`, `volumes/hmdm-config/ROOT.xml`, PostgreSQL `applicationversions` (`url`, `urlarm64`, `urlarmeabi`), and recreating the container via `docker compose up -d`.

---

## DEC-004: Implement "Check Hardware" Feature as Dashboard Frontend Orchestration + Android `DisplayMetrics` Fallback

* **Context:** The open-source Android client stubs out `DetailedInfoWorker.java` (Pro-only), so RAM, storage, CPU core count, and screen resolution do not appear in **Detailed Information**.
* **Decision:**
  * Implement a one-click **Check Hardware** button directly in `plugins/deviceinfo` AngularJS frontend (`info.html` + `deviceinfo.module.js`) that dispatches 4 `runCommand` pushes via existing Push API (`POST /rest/plugins/push/private/send`) and polls existing Device Log API (`POST /rest/plugins/devicelog/log/private/search`).
  * For screen resolution on SELinux-strict devices (like `s4000`, where `wm size` fails with `cmd: Can't find service: window` and `/sys/class/graphics/fb0/virtual_size` is inaccessible), add a Java `WindowManager.getDefaultDisplay().getRealMetrics()` fallback inside `PushNotificationProcessor.runCommand()` (`hmdm-android`, bumped to v6.41 / `versionCode 15401`).
  * Keep backend Java/DB schema untouched (only bumped `plugins.javascriptmodulefile` to `?v=6` for browser cache busting).
* **Alternative Rejected:**
  * **Diagonal inch calculation from resolution/DPI:** Initially added (`sqrt(W^2 + H^2) / DPI`) and then explicitly **removed** by the project owner because signage/TV vendor ROMs often hardcode synthetic DPI (`160` or `240`) rather than true physical panel PPI, making calculated inches misleading.
  * **Modifying `deviceInfo.cpu` field:** Rejected because the server uses `cpu` / `X-CPU-Arch` to match ABI for Split APKs.
* **Consequences / Trade-offs:** Zero Java backend recompilation or DB migration required; works immediately in Docker. Depends on `push` and `devicelog` plugins being active and the `com.hmdm.launcher` `VERBOSE`/`DEBUG` log rule being enabled.

---

## DEC-005: Fix Server URL Dialog Cursor UX & Legacy AndroidTest Build Failure

* **Context:**
  1. Building `hmdm-android` under Android Studio / Gradle 8.13 failed in `ExampleInstrumentedTest.java` because of deprecated `android.support.test.*` imports while the app uses AndroidX.
  2. On signage devices (mouse/remote input), the `Enter Server URL` dialog placed the cursor at index `0` instead of the end of the pre-filled URL due to asynchronous DataBinding.
* **Decision:**
  1. Cleaned up `hmdm-android/app/src/androidTest/java/com/hmdm/launcher/ExampleInstrumentedTest.java` to remove legacy support-test imports.
  2. Updated `BaseActivity.createAndShowServerDialog()` (`hmdm-android/app/src/main/java/com/hmdm/launcher/ui/BaseActivity.java`, lines 338-345) to call `executePendingBindings()`, `requestFocus()`, and `setSelection(text.length())`.
* **Consequences / Trade-offs:** Clean Gradle builds and significantly improved on-device URL editing UX.

---

## DEC-006: Use Non-GMS Alternatives for YouTube & Avoid Shell-Based Volume Commands

* **Context:**
  1. Official YouTube APK (`com.google.android.youtube`) fails installation (`INCOMPATIBLE` / missing GMS shared libraries) on non-GMS Android 9 signage.
  2. Shell `media volume --stream 3 --set X` fails on non-root devices (`s2001`) with `sh: media: inaccessible or not found` due to SELinux.
* **Decision:**
  1. Deploy **SmartTube Universal (Stable)** (`org.smarttube.stable`) instead of official YouTube APK.
  2. Use built-in Dashboard **Configurations -> Common settings -> `Manage volume` / `Volume`** (which calls Java `AudioManager.setStreamVolume()` in `Utils.java`, requiring no root/ADB) instead of shell `runCommand`.
* **Consequences / Trade-offs:** Reliable operation across non-GMS, non-rooted signage devices.

---

## DEC-007: Rename Client Folder to `hmdm-android` & Preserve Apache 2.0 Compliance

* **Context:** Repository was published publicly on GitHub (`chalf/android-control`) and `hmdm-android-6.40` was renamed to `hmdm-android` after bumping the client version to `6.41`.
* **Decision:** Maintain root-level `LICENSE` (Apache 2.0), `NOTICE` (crediting Headwind Solutions LLC and Vsevolod A. Mayorov), intact source copyright headers, and `.gitignore` excluding `hmdm-docker/volumes/`, `hmdm-docker/.env`, `backup_vps/`, `*.apk`, `*.sql`, and `*.tar.gz`.
