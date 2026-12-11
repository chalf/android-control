# API Contracts & Integrations

All REST APIs are mounted under `/rest/` on the Tomcat context root (`http://<HOST>/rest/...`), while uploaded binary downloads are served directly under `/files/*` via `DownloadFilesServlet` (`PublicRestModule.java:37`).

---

## 1. Authentication & Authorization

Configured in `PrivateRestModule.java` and `PublicRestModule.java`:

1. **Web Dashboard / Private APIs (`/rest/private/*` and `/rest/plugins/*/private/*`):**
   * Protected by `JWTFilter` (Bearer JWT token via `POST /rest/public/jwt/login`), `AuthFilter` (HTTP session auth via `POST /rest/public/auth/login`), and `PrivateIPFilter` (optional IP allowlist via `ui.allowed.address` in `ROOT.xml`).
   * Fine-grained RBAC checks (`SecurityContext.get().hasPermission(...)`) enforce role permissions (`edit_devices`, `applications`, `configurations`, `files`, `plugin_push_send`, `plugin_devicelog_access`, `plugin_deviceinfo_access`, etc.).
2. **Device Public APIs (`/rest/public/*`, `/rest/plugins/*/public/*`, `/rest/notifications/*`):**
   * Protected by `PublicIPFilter` (optional `device.allowed.address`).
   * Optional HMAC/SHA-256 request signing via header `X-Request-Signature` (`secure.enrollment` and `hash.secret` in `ROOT.xml`, matched with `REQUEST_SIGNATURE` in `hmdm-android/app/build.gradle`). Currently `secure.enrollment=0` in `hmdm-docker/templates/conf/context_template.xml`.
   * Device CPU architecture is sent via header `X-CPU-Arch` (`ServerService.java:48`).
3. **MQTT Broker (Port `31000`):**
   * `mqtt.auth=1` in `ROOT.xml` enables authentication using `hash.secret` / `REQUEST_SIGNATURE` (must match between Docker `.env` `SHARED_SECRET` and Android `build.gradle` `REQUEST_SIGNATURE`).

---

## 2. Standard Response Convention

Most JSON REST endpoints return a standard envelope (`com.hmdm.rest.json.Response`):
```json
{
  "status": "OK",
  "message": null,
  "data": { ... }
}
```
Error responses return `"status": "ERROR"` (or specific error codes like `PERMISSION_DENIED`, `DEVICE_EXISTS`) with a localization key in `message`.

---

## 3. Core Android Client <-> Server Contracts

Defined in `hmdm-android/app/src/main/java/com/hmdm/launcher/server/ServerService.java` and served by `SyncResource.java`, `NotificationResource.java`, `DeviceLogResource.java`, and `DeviceInfoResource.java`:

| Method | Endpoint | Purpose & Key Details |
| :--- | :--- | :--- |
| `POST` | `/rest/public/sync/configuration/{number}` | Enrolls device (or creates on demand if enabled) and fetches full `ServerConfigResponse`. Headers: `X-Request-Signature`, `X-CPU-Arch`. Body: `DeviceEnrollOptions`. |
| `GET` | `/rest/public/sync/configuration/{number}` | Fetches latest `ServerConfigResponse` for an enrolled device. |
| `POST` | `/rest/public/sync/info` | Uploads `DeviceInfo` JSON (model, Android version, CPU ABI, MAC, serial, battery, permissions array, installed configured apps, file checksums). |
| `GET` | `/rest/notifications/device/{number}` | Polls pending push notifications (non-MQTT mode). |
| `GET` | `/rest/notification/polling/{number}` | HTTP Long-Polling endpoint (`PushLongPollingService.java`). |
| `GET` | `/rest/plugins/devicelog/log/rules/{number}` | Fetches active remote log rules for device. |
| `POST` | `/rest/plugins/devicelog/log/list/{number}` | Uploads batch of `RemoteLogItem` records (`message`, `severity`, `timestamp`, `packageId`). |
| `PUT` | `/rest/plugins/deviceinfo/deviceinfo/public/{number}` | Receives periodic `DetailedInfo` telemetry array (server supports it; open-source Android client stubs `DetailedInfoWorker`). |
| `GET` | `/files/{filePath}` | Downloads uploaded APKs, XAPKs, and synced media files (`DownloadFilesServlet`). |
| `GET` | `/rest/public/qr/{id}` & `/rest/public/qr/json/{id}` | Generates Android Enterprise provisioning QR image / JSON using `base.url` from `ROOT.xml`. |

---

## 4. Core Web Dashboard <-> Backend Contracts

| Resource Class | Base Path | Key Operations |
| :--- | :--- | :--- |
| `AuthResource` / `JWTAuthResource` | `/rest/public/auth`, `/rest/public/jwt` | Login, logout, JWT token issuance. |
| `DeviceResource` | `/rest/private/devices` | `POST /search`, `GET /number/{number}`, `POST /autocomplete`, `PUT` (create/update), `DELETE /{id}`, `POST /deleteBulk`, `POST /groupBulk`, `GET/PUT /{id}/applicationSettings`. |
| `ConfigurationResource` | `/rest/private/configurations` | CRUD, copy configuration, manage linked apps/files/policies. |
| `ApplicationResource` | `/rest/private/applications` | CRUD apps, manage `applicationversions`, upload APKs/XAPKs, inspect split ABI. |
| `FilesResource` | `/rest/private/web-ui-files` | Search, upload, update, remove files in server storage. |
| `SettingsResource` | `/rest/private/settings` | Default design, common settings, language (`vi_VN`, `en_US`), role display settings. |
| `SummaryResource` | `/rest/private/summary` | Dashboard overview device statistics. |
| `GroupResource` / `UserResource` / `UserRoleResource` | `/rest/private/{groups,users,roles}` | Group management and RBAC administration. |

---

## 5. Plugin API Contracts Used by Custom Features

### 5.1 Push Plugin (`plugins/push`, `PushResource.java`)
* **Send Push Message:** `POST /rest/plugins/push/private/send`
  * Request body:
    ```json
    {
      "scope": "device",
      "deviceNumber": "<device_number>",
      "groupId": "",
      "configurationId": "",
      "messageType": "runCommand",
      "customMessageType": "",
      "payload": "{\"command\": \"df -h /data\"}"
    }
    ```
  * Supported `messageType` values (verified in `PushNotificationProcessor.java` and `push.module.js`):
    `configUpdated`, `runApp`, `uninstallApp`, `deleteFile`, `deleteDir`, `purgeDir`, `permissiveMode`, `intent`, `runCommand`, `reboot`, `exitKiosk`, `adminPanel`, `clearDownloadHistory`, `grantPermissions`, `clearAppData`, `broadcast`, plus custom plugin types.

### 5.2 Device Log Plugin (`plugins/devicelog`, `DeviceLogResource.java`)
* **Search Device Logs:** `POST /rest/plugins/devicelog/log/private/search`
  * Request body:
    ```json
    {
      "pageNum": 1,
      "pageSize": 30,
      "deviceFilter": "<device_number>",
      "messageFilter": "Executed a command:",
      "applicationFilter": null,
      "severity": -1,
      "dateFrom": null,
      "dateTo": null,
      "sortValue": "createTime"
    }
    ```
  * Response `data.items`: Array of log objects sorted newest-first containing `id`, `createTime`, `severity`, `message`, `ipAddress`.
* **Export Logs:** `POST /rest/plugins/devicelog/log/private/search/export` (returns `text/plain` blob).

### 5.3 Device Info Plugin (`plugins/deviceinfo`, `DeviceInfoResource.java`)
* `GET /rest/plugins/deviceinfo/deviceinfo/private/{deviceNumber}`: Static device info + latest dynamic telemetry snapshot.
* `POST /rest/plugins/deviceinfo/deviceinfo/private/search/dynamic`: Historical dynamic telemetry search.
* **Custom Dashboard Coupling (`deviceinfo.module.js`):** The **Check Hardware** feature in `PluginDeviceInfoController` directly calls `POST /rest/plugins/push/private/send` and `POST /rest/plugins/devicelog/log/private/search` via Angular `$http` (avoiding hard Angular module coupling while relying on both plugins being enabled and the user having `plugin_push_send` and `plugin_devicelog_access` permissions).

---

## 6. Internal Android IPC Contract (`lib/` AIDL)

* `hmdm-android/lib/src/main/aidl/com/hmdm/IMdmApi.aidl` & `IMdmApiCallback.aidl`, served by `PluginApiService` (action `com.hmdm.action.Connect`).
* Allows companion Android apps on the same signage device to query MDM configuration, device ID, custom fields, and receive forwarded push notifications. (Usage in custom signage apps: `NEEDS VERIFICATION` -- no custom companion app source code is in this repo).
