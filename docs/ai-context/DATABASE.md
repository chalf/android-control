# Database Architecture & Schema

## 1. Engine & Access Stack

* **DBMS:** PostgreSQL 12 (`postgres:12-alpine` in `hmdm-docker/docker-compose.yaml`).
* **Database / User:** `hmdm` / `hmdm` (password stored in `hmdm-docker/.env` and `hmdm-docker/volumes/hmdm-config/ROOT.xml` -- never commit real credentials).
* **Host Port Mapping:** `5433:5432` in `hmdm-docker/docker-compose.yaml` (to avoid conflict with local port `5432`).
* **ORM / Query Layer:** MyBatis 3.5.3 (`hmdm-server-5.41.4/common/` and plugin persistence modules).
* **Schema Migration Tool:** Liquibase 3.6.3 (`databasechangelog` and `databasechangeloglock` tables).
* **Total Tables (Verified in running DB):** 51 tables in schema `public`.

---

## 2. Core Entities & Relationships

### 2.1 Tenant, Users & RBAC
* `customers`: Multi-tenant root entity (this deployment uses `usage.scenario=private`, single customer `id = 1`).
* `users`: Admin/operator accounts.
  * Unique constraints: `login_key` and `users_login_unique` on `login`.
  * FK: `customerid -> customers(id) ON DELETE CASCADE`, `userroleid -> userroles(id) ON DELETE RESTRICT`.
  * Columns include `password` (MD5/hash, `varchar(40)`), `twofactorsecret`, `alldevicesavailable`, `allconfigavailable`.
* `userroles`, `permissions`, `userrolepermissions`, `userrolesettings`: Role-based access control (`1=Super-Admin`, `2=Admin`, `3=User`, `100=Observer`).
* `userconfigurationaccess`, `userdevicegroupsaccess`: Scoped access restrictions per user.

### 2.2 Devices & Groups
* `devices`: Registered Android endpoints.
  * PK: `id` (`devices_id_seq`).
  * Unique constraint: `devices_number_unique` on `number` (`varchar(100)` -- the Device ID entered on devices).
  * Indexes: `devices_configurationid_idx`, `devices_customerid_idx`, `devices_fastsearch_idx`, `devices_number_idx`.
  * Key columns: `number`, `description`, `lastupdate` (epoch ms), `configurationid`, `oldconfigurationid`, `info` (JSON text snapshot of `DeviceInfo`), `infojson` (`jsonb`), `imei`, `phone`, `custom1`/`custom2`/`custom3`, `oldnumber`, `enrolltime`, `publicip`.
  * FK: `customerid -> customers(id) ON DELETE CASCADE`.
  * Referenced by (`ON DELETE CASCADE`): `devicegroups`, `devicestatuses`, `deviceapplicationsettings`, `pushmessages`, `plugin_deviceinfo_deviceparams`, `plugin_devicelog_log`, `plugin_devicelog_setting_rule_devices`, `plugin_messaging_messages`, `plugin_push_messages`.
* `groups`, `devicegroups`: Logical device grouping.
* `devicestatuses`: Computed status indicators (configuration/app/file/permission sync state).

### 2.3 Configurations
* `configurations`: Policy profiles assigned to devices (e.g., `Common - Minimal`, `Signage Kit`).
  * PK: `id`.
  * Unique constraint: `qrcodekey_uniq` on `qrcodekey`.
  * Key policy columns: `gps`, `bluetooth`, `wifi`, `mobiledata`, `managevolume`, `volume`, `lockvolume`, `orientation`, `kioskmode`, `kioskscreenon`, `kioskexit`, `kioskhome`, `kioskrecents`, `kiosklockbuttons`, `newserverurl`, `restrictions`, `apppermissions` (default `'GRANTALL'`), `defaultfilepath` (default `'/'`), `pushoptions`, `keepalivetime`.
  * FKs: `mainappid -> applicationversions(id) ON DELETE RESTRICT`, `contentappid -> applicationversions(id) ON DELETE RESTRICT`, `customerid -> customers(id) ON DELETE CASCADE`.
  * **Invariant:** Configuration `id = 1` cannot be deleted via UI (`ng-disabled="configuration.id === 1"` in `configurations.html`).

### 2.4 Applications & Versions
* `applications`: App catalog (both System Apps and uploaded APKs/XAPKs/Web-pages).
  * Indexes: `applications_customerid_idx`, `applications_pkg_idx`.
  * Key columns: `pkg`, `name`, `showicon`, `system`, `latestversion` (FK -> `applicationversions(id) ON DELETE SET NULL`), `runafterinstall`, `runatboot`, `type` (`'app'`, `'web'`, `'intent'`), `usekiosk`, `intent`.
* `applicationversions`: Concrete downloadable versions per app.
  * Unique constraint: `applicationversions_app_version_key` on `(applicationid, version)`.
  * Key columns: `version`, `versioncode`, `url` (Universal APK URL), `split` (boolean), `urlarmeabi` (ARMv7a URL), `urlarm64` (ARM64-v8a URL), `apkhash`.
  * **Critical Foreign-Key Constraint (`ON DELETE RESTRICT`):**
    * `configurationapplications.applicationversionid -> applicationversions(id) ON DELETE RESTRICT`
    * `configurations.mainappid / contentappid -> applicationversions(id) ON DELETE RESTRICT`
    * This enforces why apps/versions cannot be deleted while referenced by any configuration.
* `configurationapplications`: Join table linking Configurations to Applications.
  * Columns: `configurationid`, `applicationid`, `applicationversionid`, `action` (`0` = Do not install/Block, `1` = Install/Allow, `2` = Delete), `remove` (boolean), `showicon`, `screenorder`, `keycode`, `bottom`, `longtap`.
* `configurationapplicationsettings`, `deviceapplicationsettings`, `configurationapplicationparameters`: Managed app Key-Value settings.

### 2.5 Files & Icons
* `uploadedfiles`: File repository metadata (`filepath`, `uploadtime`, `description`, `devicepath`, `external`, `externalurl`, `replacevariables`).
* `configurationfiles`: Links `uploadedfiles` to `configurations` (`configurationid`, `fileid`, `devicepath`, `checksum`, `remove`, `lastupdate`, `replacevariables`).
* `icons`: Custom launcher icons referencing `uploadedfiles(id)`.

### 2.6 Plugins, Logs & Push
* `plugins`: Registered plugin metadata (`id`, `identifier`, `disabled`, `javascriptmodulefile`, `functionsviewtemplate`, `settingsviewtemplate`, `enabledfordevice`, permission names).
  * **Live Customization Note:** `javascriptmodulefile` for `identifier = 'deviceinfo'` has been updated in PostgreSQL to include cache-busting query string `?v=6` (`app/components/plugins/deviceinfo/deviceinfo.module.js?v=6`) so browsers reload the customized Check Hardware JS.
* `pluginsdisabled`: Per-customer disabled plugins.
* `plugin_devicelog_log`: Remote logs uploaded by Android devices (`createtime`, `deviceid`, `applicationid`, `ipaddress`, `severity`, `severityorder`, `message`).
* `plugin_devicelog_settings`, `plugin_devicelog_settings_rules`, `plugin_devicelog_setting_rule_devices`: Remote logging rules (seeded with active `VERBOSE` rule for `applicationid = 46` / `com.hmdm.launcher`).
* `plugin_push_messages`, `plugin_push_schedule`, `pushmessages`, `pendingpushes`: Push command history, cron schedules, and queued messages.
* `plugin_deviceinfo_*`: Tables for dynamic telemetry (`deviceparams`, `_device`, `_wifi`, `_gps`, `_mobile`, `_mobile2`, `_settings`). Unused by open-source client unless `DetailedInfoWorker` is implemented.
* `plugin_messaging_messages`, `plugin_audit_log`: Messaging and admin audit logs.

---

## 3. Migration Conventions

* **Core changelog:** `hmdm-server-5.41.4/server/src/main/resources/liquibase/db.changelog.xml`.
* **Module & plugin changelogs:**
  * `notification/src/main/resources/liquibase/notification.changelog.xml`
  * `plugins/platform/src/main/resources/liquibase/plugin.changelog.xml`
  * `plugins/{deviceinfo,push,audit,messaging,xtra}/src/main/resources/liquibase/<plugin>.changelog.xml`
  * `plugins/devicelog/{core,postgres}/src/main/resources/liquibase/devicelog*.changelog.xml`
* **Initial Seed Data:** `hmdm-docker/templates/sql/hmdm_init.en.sql` (and `hmdm-server-5.41.4/install/sql/hmdm_init.en.sql`) runs only on initial empty DB setup via `sql.init.script.path` in `ROOT.xml`.
* **Rules for Schema Changes:**
  * Never modify previously executed Liquibase changesets (checksum validation in `databasechangelog` will fail startup). Always append new changesets with unique `id` and `author`.
  * Note that the running Docker image uses a prebuilt WAR; any Java/Liquibase changes in `hmdm-server-5.41.4/` require rebuilding the WAR (`mvn install`) and deploying it to Tomcat.

---

## 4. Data Integrity & Operational Considerations

1. **IP / Domain Migration Across URL Columns:**
   * Absolute URLs are persisted in `applicationversions` across **three** columns: `url`, `urlarm64`, and `urlarmeabi` (and potentially `uploadedfiles.externalurl` or `configurationfiles.externalurl` if self-referenced).
   * Updating only `applicationversions.url` misses Split APKs (as happened with DeskIn in `urlarmeabi`). Always update all three columns when changing server host/IP or protocol (`http` -> `https`).
2. **Backup & Restore:**
   * Logical backups are generated via:
     `docker exec hmdm-docker-postgresql-1 pg_dump -U hmdm -d hmdm --clean --if-exists > backup_vps/hmdm_db.sql`
   * Restoring `hmdm_db.sql` drops and recreates tables cleanly; remember to also migrate `hmdm-docker/volumes/work/files/` so database URLs resolve to actual files on disk.
3. **Android Local SQLite Database:**
   * The Android client maintains its own local SQLite DB (`hmdm-android/app/src/main/java/com/hmdm/launcher/db/DatabaseHelper.java`) with tables `DownloadTable`, `RemoteFileTable`, `LogTable`, `LogConfigTable`, `InfoHistoryTable`, and `LocationTable`.
