# Current Project Status

**Last Verified:** 2026-12-11
**Git HEAD:** `0a631be` (`main`, synced with `origin/main` -> `github.com/chalf/android-control`)

---

## 1. Current Runtime State

* **Server Stack (`hmdm-docker/`):** Running locally on Apple Silicon macOS via Docker Compose:
  * `hmdm-docker-hmdm-1` (Tomcat 9 + ActiveMQ MQTT `:31000`, HTTP `:80` / `:8088`).
  * `hmdm-docker-postgresql-1` (PostgreSQL 12, host port `:5433`).
  * Last observed host LAN IP in DB: `192.168.1.152`.
* **Enrolled Devices in PostgreSQL (7 total as of 2026-12-11):**
  * `tablet001`
  * `s4000` (*signage lầu 4*, Android 9, `armeabi-v7a`, `com.mk.ifpd.digitalsignage`, running MDM Agent `6.41`)
  * `s2001` (*signage lầu 2 trên bảng signage ở dưới cùng*, Android 9, `arm64-v8a`)
  * `s2002` (*signage màn rộng*, newly added on 2026-12-11)
  * `pax`
  * `emu_signage9arm`, `emu_signage_ver12_2GBRAM` (Android Emulators)
* **Deployed Applications in Server DB (verified):**
  * `Headwind MDM` (`com.hmdm.launcher` v6.40 & custom v6.41)
  * `Headwind MDM Pager Plugin` (`com.hmdm.pager` v1.02)
  * `KwayVina Signage Player` (`com.kwayvina.signageplayer` v1.2.1)
  * `SmartTube` (`org.smarttube.stable` v32.80 universal)
  * `DeskIn` (`com.zuler.deskin` v3.3.5.2 -- check if migrated from split `urlarmeabi` to universal `.152`; `NEEDS VERIFICATION` in live DB if user updated via UI after 2026-11-25)
* **Android Client (`hmdm-android/`):**
  * Renamed from `hmdm-android-6.40` to `hmdm-android`.
  * Current version in `hmdm-android/app/build.gradle`: `versionCode 15401`, `versionName "6.41"`.

---

## 2. Completed Work

* [x] Audited Headwind MDM server (`hmdm-server-5.41.4`) and Android client (`hmdm-android`) architecture, non-GMS MQTT communication, and privilege tiers.
* [x] Deployed local Docker stack (`hmdm-docker`) in plain-HTTP LAN mode on macOS Apple Silicon (`platform: linux/amd64`, custom port mappings).
* [x] Fixed `hmdm-android` Gradle 8.13 build failure (`ExampleInstrumentedTest.java`) and verified 100% pure-Java APK output (zero `.so` files).
* [x] Fixed Server URL input dialog cursor position UX (`BaseActivity.java`).
* [x] Built **Check Hardware** feature on Dashboard `Detailed Information` (`info.html`, `deviceinfo.module.js`) to run CPU/Screen/RAM/Storage diagnostics and display results inline from `devicelog`.
* [x] Added Java `DisplayMetrics` screen-resolution fallback in `PushNotificationProcessor.java` (v6.41) for SELinux-restricted devices (`s4000`).
* [x] Published repository publicly with Apache 2.0 `LICENSE`, `NOTICE`, `.gitignore`, `README.md`, `HOW_TO_USE.md`, and `IMPORTANT_README.txt`.
* [x] Created VPS migration backup in `backup_vps/`:
  * `backup_vps/hmdm_db.sql` (1.3 MB, freshly dumped on 2026-12-11 17:41 including `s2002`).
  * `backup_vps/hmdm_files_and_config.tar.gz` (164 MB, created 2026-12-11 17:14).
* [x] Created AI-agent-independent knowledge base (`docs/ai-context/*`, `AGENTS.md`, `CLAUDE.md`, `GEMINI.md`).

---

## 3. In-Progress / Pending Tasks

* [ ] **VPS Migration (Primary Next Milestone):**
  * Transfer `backup_vps/hmdm_db.sql` and `backup_vps/hmdm_files_and_config.tar.gz` to target VPS.
  * Configure `.env` and `ROOT.xml` with VPS static IP or domain (and enable HTTPS/Certbot if using a domain).
  * Restore PostgreSQL DB and update all `applicationversions` URLs (`url`, `urlarm64`, `urlarmeabi`) to VPS host.
  * Re-apply customized `info.html` and `deviceinfo.module.js` into `volumes/webapps/ROOT/app/components/plugins/deviceinfo/` (or bake into a custom built WAR from `hmdm-server-5.41.4/`).
  * Open VPS firewall ports TCP `80`/`443` and TCP `31000`.
  * Migrate existing signage devices (`s4000`, `s2001`, `s2002`, `tablet001`, `pax`) to VPS URL via `Configurations -> MDM Settings -> New server URL` (while online) or on-device Admin Panel.
* [ ] **Update `BASE_URL` in `hmdm-android/app/build.gradle`:** Change from stale `http://192.168.1.103` to the production VPS URL and build a signed release APK (`v6.42` or similar) for future device rollouts.
* [ ] **Verify Hardware/Field Issues (`NEEDS VERIFICATION`):**
  * Confirm whether `s4000` auto-shutdown is resolved after checking `com.mk.ifpd.settings` and enabling `Screen always on`.
  * Confirm whether `DeskIn` on `s2001` installed successfully after switching to universal/updated IP.
  * Confirm root cause of 3D golf black grass texture and Bluetooth touch-device auto-connect if still active.
* [ ] **Optional Future Enhancement:** Bake frontend customizations into a custom-built WAR (`mvn install` in `hmdm-server-5.41.4`) and update `hmdm-docker/Dockerfile` so container rebuilds never lose `Check Hardware` UI patches.

---

## 4. Known Blockers

* **Local LAN DHCP Instability:** Running the server on a developer Mac without a static IP or VPS causes periodic IP shifts that break device connectivity and stored APK URLs. Moving to a VPS with a static IP/domain will eliminate this blocker.
* **Non-Device-Owner Fleet:** Currently devices (`s4000`, `s2001`) run with `Device owner: false` (observed in logs), meaning remote APK updates require manual confirmation on screen, and `Lock volume` / silent uninstall / remote `reboot` are restricted. Provisioning Device Owner via ADB (`adb shell dpm set-device-owner com.hmdm.launcher/.AdminReceiver`) requires factory-clean/account-free devices and ADB access.
