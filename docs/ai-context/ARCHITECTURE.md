# System Architecture

## 1. System Overview

**Android Control (Signage Control)** is a customized deployment and extension of the open-source **[Headwind MDM](https://h-mdm.com)** platform (Apache License 2.0). Its primary purpose is centralized remote management, hardware diagnostics, application deployment, file distribution, and system control for non-GMS (no Google Play Services) Android Digital Signage, Interactive Flat Panel Displays (IFPD), Kiosk, and TV Box hardware over LAN or VPS.

The repository is a monorepo combining three upstream Headwind MDM components plus project-specific customizations and documentation:

```text
signage_control/ (GitHub: chalf/android-control)
├── hmdm-android/          # Android Client / MDM Agent & Launcher (Pure Java, Gradle 8.13)
├── hmdm-server-5.41.4/    # Backend Server & AngularJS Web Panel (Java 8/11, Maven, Tomcat 9)
├── hmdm-docker/           # Docker Compose deployment stack (Tomcat 9 + PostgreSQL 12)
├── docs/ai-context/       # Persistent AI agent knowledge base
├── AGENTS.md              # Shared AI agent instructions (referenced by CLAUDE.md & GEMINI.md)
├── README.md              # Project attribution, modifications, quick start
├── HOW_TO_USE.md          # Vietnamese operational manual (dashboard tabs, Push, Docker, APK)
├── IMPORTANT_README.txt   # Step-by-step LAN IP migration checklist
├── LICENSE / NOTICE       # Apache 2.0 license and upstream copyright notices
└── backup_vps/            # Git-ignored local DB/file backups for VPS migration
```

---

## 2. Component Responsibilities

### 2.1 Backend & Web Control Panel (`hmdm-server-5.41.4/`)
A lightweight Java EE / Servlet web application packaged as a WAR (`launcher.war` / `ROOT.war`) running on **Apache Tomcat 9** (JDK 11 in Docker; targets Java 8 bytecode in `pom.xml`).

* **Dependency Injection:** Google Guice 4.2.2 (`guice-servlet`, `guice-multibindings`, `guice-bridge`) -- *does not use Spring Boot*.
* **REST Layer:** GlassFish Jersey 2.25.1 (JAX-RS 2.0), configured via `PublicRestModule` and `PrivateRestModule`.
* **Persistence:** MyBatis 3.5.3 + `mybatis-guice` with PostgreSQL JDBC driver (`42.3.3`) -- *does not use Hibernate/JPA*.
* **Schema Migration:** Liquibase 3.6.3 (`LiquibaseModule`), executed automatically on startup.
* **APK Inspection:** `net.dongliu:apk-parser` (2.6.10) + system `aapt` binary to extract package ID, version, and metadata when APKs/XAPKs are uploaded.
* **Real-Time Push Broker:** Embedded **Apache ActiveMQ 5.18.6** (`notification` module, `NotificationMqttTaskModule`) exposing an MQTT broker on TCP port `31000`.
* **Frontend (Web Dashboard):** **AngularJS 1.x** Single Page Application served directly from `server/src/main/webapp/` (`index.html`, `app/app.js`, Bootstrap UI, Chart.js, `$ocLazyLoad` for dynamic plugin UI modules). Includes built-in localization (`en_US.js`, `vi_VN.js`, etc.).

**Maven Modules (`hmdm-server-5.41.4/pom.xml`):**
* `common`: Shared domain models, DAOs, MyBatis mappers, security context, and `DeviceStatusService`.
* `jwt`: JWT authentication filter (`JWTFilter`) and token resource (`JWTAuthResource`).
* `notification`: Embedded ActiveMQ MQTT broker and long-polling push delivery (`NotificationResource`).
* `plugins`: Microkernel plugin subsystem (`platform`, `deviceinfo`, `devicelog`, `messaging`, `push`, `audit`, `xtra`).
* `swagger/ui`: Embedded Swagger UI assets.
* `server`: Main WAR assembly, core REST resources, Guice wiring, and AngularJS dashboard.

### 2.2 Android Client / MDM Agent (`hmdm-android/`)
A **100% pure-Java** Android application (`applicationId "com.hmdm.launcher"`, displayed as `MDM Agent` on devices via `app/src/main/res/values/strings.xml`, and named `Headwind MDM` on the server dashboard).

* **Zero native `.so` libraries:** Verified by inspecting built APK (`app-opensource-debug.apk`). Runs identically on `armeabi-v7a`, `arm64-v8a`, `x86`, and `x86_64` (32-bit and 64-bit).
* **Modules (`settings.gradle`):**
  * `app`: Main MDM Launcher/Agent APK (Retrofit 3.0, Jackson 2.21.1, Eclipse Paho MQTT 1.2.0, AndroidX WorkManager 2.9.1, ZXing QR scanner).
  * `lib`: AIDL client SDK (`IMdmApi.aidl`, `IMdmApiCallback.aidl`, `HeadwindMDM.java`) allowing third-party corporate apps on the device to integrate with MDM Agent.
* **Key Internal Components (`hmdm-android/app/src/main/java/com/hmdm/launcher/`):**
  * `ui/MainActivity.java` & `ui/BaseActivity.java` & `ui/AdminActivity.java`: Launcher desktop UI, setup dialogs (Server URL, Device ID, Network Error), hidden right-edge admin key icon, and local admin settings panel.
  * `helper/ConfigUpdater.java`: Synchronizes configuration from server, applies policies, handles server migration (`MigrationHelper`), downloads and installs APKs/XAPKs and files.
  * `util/DeviceInfoProvider.java`: Collects static/periodic device metadata (model, CPU ABI, MAC, serial, battery, Android version, configured app installation status).
  * `worker/PushNotificationProcessor.java`: Executes incoming MQTT/polling push commands (`runApp`, `runCommand`, `intent`, `reboot`, `uninstallApp`, `clearAppData`, `deleteFile`, `adminPanel`, etc.). Includes custom Java `DisplayMetrics` screen-size fallback for SELinux-restricted devices.
  * `util/PushNotificationMqttWrapper.java` & `service/PushLongPollingService.java`: Persistent MQTT push connection (port `31000`) and HTTP long-polling fallback.
  * `service/StatusControlService.java`: Background loop (every 10 seconds) enforcing Bluetooth, Wi-Fi, GPS, and Mobile Data policies.
  * `util/InstallUtils.java` & `util/XapkUtils.java`: APK/XAPK download, Split APK extraction, and `PackageInstaller` session commits.
  * `util/SystemUtils.java` & `util/Utils.java`: Shell execution, `AudioManager` volume control, Device Owner checks, and system-privilege helpers.
  * `pro/`: Open-source stubs (`ProUtils.java`, `DetailedInfoWorker.java`) where Enterprise-only features (COSU Kiosk, periodic `DetailedInfo` telemetry, overlay blocking) are stubbed out.

### 2.3 Docker Deployment Stack (`hmdm-docker/`)
Currently used to run the server locally on an Apple Silicon macOS host (and planned for VPS migration).

* **Services (`hmdm-docker/docker-compose.yaml`):**
  * `postgresql`: `postgres:12-alpine` (host port `5433` -> container `5432`, volume `./volumes/db`).
  * `hmdm`: Prebuilt upstream image `headwindmdm/hmdm:0.1.9` (`platform: linux/amd64`, Tomcat 9 + JDK 11 Temurin Jammy). Runs downloaded `hmdm-5.41.1-os.war` expanded into `./volumes/webapps/ROOT`.
  * `certbot`: Commented out for plain-HTTP LAN operation.
* **Port Mappings (`hmdm-docker/docker-compose.yaml`):**
  * Host `80` -> Container `8080` (Primary HTTP Web Dashboard & REST API).
  * Host `8088` -> Container `8080` (Secondary HTTP port; host `8080` was occupied by local `nginx`).
  * Host `31000` -> Container `31000` (MQTT Push Broker).
  * Host `5433` -> Container `5432` (PostgreSQL; host `5432` was already in use).
* **Important Deployment Drift Note:** The live Docker container runs the prebuilt `hmdm-5.41.1-os.war` (not compiled from `hmdm-server-5.41.4/`). Frontend customizations (`info.html`, `deviceinfo.module.js`) have been maintained in `hmdm-server-5.41.4/` **and** copied manually into `hmdm-docker/volumes/webapps/ROOT/app/components/plugins/deviceinfo/`.

---

## 3. Communication & Data Flow

```text
+----------------------------------+          HTTP (Port 80)          +-----------------------------------+
|  Admin Browser (Web Dashboard)   | <------------------------------> |  hmdm Container (Tomcat 9)        |
|  AngularJS SPA                   |   REST /rest/private/*           |  - Jersey JAX-RS + Guice          |
+----------------------------------+   REST /rest/plugins/*           |  - MyBatis -> PostgreSQL (:5432)  |
                                                                      |  - /files/* (DownloadFilesServlet)|
                                                                      |  - ActiveMQ MQTT Broker (:31000)  |
                                                                      +----------------+------------------+
                                                                                       |
                                        +----------------------------------------------+----------------------------------+
                                        | HTTP REST (Port 80)                          | Persistent TCP/MQTT (Port 31000) |
                                        | - GET/POST /rest/public/sync/configuration   | - Instant Push Commands          |
                                        | - POST /rest/public/sync/info                |   (configUpdated, runCommand,    |
                                        | - POST /rest/plugins/devicelog/log/list      |    runApp, intent, adminPanel)   |
                                        | - GET /files/*.apk, *.xapk, media            |                                  |
                                        v                                              v
                              +-------------------------------------------------------------------+
                              |  Android Signage / IFPD Devices (Non-GMS, ARMv7a / ARM64-v8a)     |
                              |  com.hmdm.launcher (MDM Agent v6.41)                              |
                              +-------------------------------------------------------------------+
```

### Key Runtime Data Flows
1. **Device Enrollment & Config Sync:** Device connects via `BASE_URL` -> calls `POST /rest/public/sync/configuration/{number}` (with `X-CPU-Arch` and optional `X-Request-Signature`) -> receives `ServerConfig` JSON (policies, app list with download URLs, file list) -> downloads/installs APKs/XAPKs and files -> posts status back via `POST /rest/public/sync/info`.
2. **Real-Time Remote Command:** Admin sends Push message from Dashboard (`POST /rest/plugins/push/private/send`) -> Server persists to `plugin_push_messages` and publishes over ActiveMQ MQTT `:31000` -> Android `PushNotificationMqttWrapper` receives message -> `PushNotificationProcessor.process()` executes action -> logs outcome via `RemoteLogger` -> uploads to `POST /rest/plugins/devicelog/log/list/{number}`.
3. **Custom "Check Hardware" Dashboard Flow:** On `Detailed Information` (`info.html`), clicking **Check Hardware** (`deviceinfo.module.js`) snapshots existing log IDs (`POST /rest/plugins/devicelog/log/private/search`), dispatches 4 `runCommand` pushes (`CPU`, `Screen`, `RAM`, `Storage`), and polls `devicelog` every 1.5s (up to 8 retries) to parse and render results inline (including GB conversion for RAM).
