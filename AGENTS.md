# AI Agent Instructions (`AGENTS.md`)

This repository (**Android Control / Signage Control**, customized from Apache 2.0 **Headwind MDM**) is maintained across multiple AI coding agents (Claude Code, Codex, Gemini, etc.). All agents MUST follow these instructions.

---

## 1. Mandatory Context Loading

Before making significant code, schema, deployment, or documentation changes, read the relevant files in `docs/ai-context/`:

* `docs/ai-context/ARCHITECTURE.md` -> System structure, modules (`hmdm-android/`, `hmdm-server-5.41.4/`, `hmdm-docker/`), communication, and live Docker vs source-tree deployment topology.
* `docs/ai-context/DOMAIN_LOGIC.md` -> Non-GMS signage constraints, app/file lifecycles, privilege tiers, `GPS=Any` rule, and Check Hardware workflow.
* `docs/ai-context/DATABASE.md` -> PostgreSQL schema, `ON DELETE RESTRICT` constraints, Liquibase conventions, and multi-column URL rules (`url`, `urlarm64`, `urlarmeabi`).
* `docs/ai-context/API_CONTRACTS.md` -> REST/MQTT/AIDL endpoints, auth filters, and plugin contracts.
* `docs/ai-context/DECISIONS.md` -> Past architectural decisions and rejected alternatives (do not re-introduce rejected approaches).
* `docs/ai-context/KNOWN_ISSUES.md` -> Verified traps (SELinux blocks, `docker compose restart` vs `up -d`, browser cache busting, split APK gotchas).
* `docs/ai-context/CURRENT_STATUS.md` -> Active fleet state, completed work, and pending milestones.

For end-user operational guides in Vietnamese, see `README.md`, `HOW_TO_USE.md`, and `IMPORTANT_README.txt`.

---

## 2. Engineering Rules & Guardrails

1. **Inspect Before Proposing:** Read the actual existing implementation (HTML, JS, Java, Gradle, SQL) before proposing changes or citing UI labels/behavior. Never guess menu names, API fields, or column names.
2. **Understand Domain Rules First:** Respect signage constraints (no GMS/Play Services, no GPS hardware, strict SELinux blocking shell binaries in non-root apps, restricted vendor Settings UI).
3. **Follow Existing Architecture & Conventions:**
   * Backend (`hmdm-server-5.41.4/`): Java 8/11, Guice DI, Jersey JAX-RS, MyBatis, Liquibase, AngularJS 1.x. Do not introduce Spring Boot or Hibernate.
   * Android (`hmdm-android/`): Pure Java (zero `.so` native libs), `minSdkVersion 26` (do NOT downgrade unless explicitly requested), Gradle 8.13.
   * Documentation formatting: Use plain ASCII arrows `->` (never LaTeX `$\rightarrow$`).
4. **Minimal & Scoped Changes:**
   * Avoid unnecessary refactoring.
   * Avoid introducing new dependencies without clear justification and explicit approval.
   * Avoid modifying unrelated files or upstream Apache 2.0 license/copyright headers.
   * Preserve backward compatibility with enrolled Android devices (`v6.40`/`v6.41`) unless explicitly instructed otherwise.
5. **Check Cross-Module & Deployment Impact:**
   * Remember that `hmdm-docker/` currently runs a prebuilt upstream WAR (`hmdm-5.41.1-os.war`) expanded in `hmdm-docker/volumes/webapps/ROOT/`. Changes in `hmdm-server-5.41.4/` do NOT take effect in Docker unless synced (frontend hot-copy + `?v=N` cache-bust in `plugins.javascriptmodulefile`, or full WAR rebuild).
   * Check PostgreSQL & Liquibase implications: never alter already-executed Liquibase changesets; append new ones. Check FK constraints (`ON DELETE RESTRICT`) and all URL columns (`url`, `urlarm64`, `urlarmeabi`).
   * Never expose secrets, passwords, JWT keys, shared secrets, or private credentials in code, commits, or documentation.
6. **Verify Before Declaring Done:**
   * Android changes: run `./gradlew assembleOpensourceDebug` in `hmdm-android/`.
   * Frontend JS changes: run `node --check <file.js>` and verify live serving if deployed to Docker.
   * Backend Java changes: run Maven build/tests (`mvn test` / `mvn install`) in `hmdm-server-5.41.4/`.
   * Docker config changes: use `docker compose up -d` (not `restart`) when `.env` changes.
7. **Ask, Do Not Invent:** When a business rule, deployment target, or requirement is ambiguous, ask the user for clarification rather than fabricating assumptions.

---

## 3. Project Knowledge Maintenance

When implementing significant changes:
1. Identify which documents under `docs/ai-context/` are affected.
2. Update only the relevant context documents to reflect verified, implemented changes.
3. Record significant architectural/technical decisions and rejected alternatives in `docs/ai-context/DECISIONS.md`.
4. Update `docs/ai-context/CURRENT_STATUS.md` when milestones, enrolled devices, versions, or blockers change.
5. Update `HOW_TO_USE.md` / `IMPORTANT_README.txt` when operator workflows change.
6. Never document assumptions as confirmed facts; mark unverified details as `UNKNOWN` or `NEEDS VERIFICATION`.
7. Do not rewrite unrelated documentation.
8. Before declaring a task complete, verify that updated docs match the actual source code and runtime behavior.
