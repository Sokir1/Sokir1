<p align="center">
  <img src="assets/header.svg" alt="Sokir1 — Software engineer. Java, Spring Boot, SQL, Node.js and Android." width="100%">
</p>

<p align="center">
  <a href="#projects">Projects</a> ·
  <a href="#how-i-work">How I work</a> ·
  <a href="#verification">Verification</a> ·
  <a href="docs/PROJECTS.md">Technical cases (ES)</a> ·
  <a href="README.md">Español</a> ·
  <a href="mailto:leanderleander19@gmail.com">Contact</a>
</p>

## Hi, I'm Sokir1

I'm a software developer based in **Ovalle, Chile**. I care about the point where a product gets hard: when two people sell the last lot at the same time, when a warehouse movement must never leave negative stock, when an attendance rule has to be exact to the second.

I work with **Java / Spring Boot**, **SQL** and **Node.js**, and I also build **Android** applications. The three backend projects have published the v3.0.0 release, with continuous integration and documented architecture decisions; the Android inventory app stays outside that release in its `master` state, with its own SQLite schema and instrumented tests. They are not mockups: every section links to the code and the evidence so you can inspect it.

**I'm looking for a backend, full-stack or mobile role where I can own systems that handle real data.** If you have an opportunity, email me at **[leanderleander19@gmail.com](mailto:leanderleander19@gmail.com)**.

## Projects

### 01 · Emporio — sales and lot-level inventory

**Java 21 · Spring Boot 3.5 · MariaDB 11.4 · Flyway · Thymeleaf · WebView2 (C#) · REST API `/api/v1`**

A sales, warehouse and expiry-control system for Emporio Frutos Secos y Quesos (Ovalle). The web UI is server-rendered with Thymeleaf, and a Windows desktop shell built with WebView2 wraps the same backend, so there is no second UI to maintain. Version 3.0.0 adds a versioned REST API, an optional observability stack and a build that enforces architecture, static analysis and coverage.

- **Real FEFO, not insertion-order FIFO.** Eligible lots are ordered by earliest expiry first — lots without an expiry date go last — then by received date and id. A lot expiring today is still sellable; held and expired lots are reported separately. A sale split across lots is rounded once per product.
- **Deadlock-free locking.** Every stock write locks the product row with `SELECT ... FOR UPDATE`. A sale spanning several products acquires those locks in ascending product-id order through a `TreeMap`; cancellation re-locks the products in sorted order before restoring each line to its original lot. `StressConcurrencyTest` exercises this with 14–20 threads.
- **Reads and schema under control.** SQL pagination, an order whitelist, a two-phase movement query, and indexes created in `V2`; `V3` adds the missing `CHECK` constraints and indexes. Flyway owns the schema (`V1`–`V3`); Hibernate only validates it (`ddl-auto=validate`).
- **Versioned REST API.** `/api/v1` exposes the catalogue, alerts, sales, movements and a reconciliation check `sum(movements) == lot.quantity` (ADMIN only) over the same services the web UI uses. Errors are `ProblemDetail` (RFC 7807), the OpenAPI contract is published at `/v3/api-docs`, and writes use immutable `record` commands.
- **Operations and security.** `ADMIN`/`VENTAS` roles, CSRF, `changeSessionId`, a limit of five failed login attempts per 15 minutes, a security audit log, hardened headers and a reflection-based test that enumerates every route and fails if one has no declared role. Actuator exposes `health`, `metrics` and `prometheus`; the last two require ADMIN, and the `observability` profile starts Prometheus + Grafana with a versioned dashboard.
- **Verifiable quality.** 232 fast tests on H2, 5 integration tests against real MariaDB 11.4 through Testcontainers, ArchUnit architecture rules, OWASP and accessibility suites, SpotBugs at zero, JaCoCo 89.4% lines and 86.5% instructions, CI on Java 21/25 and CodeQL. The release adds ADR 0007–0010, `docs/RUNBOOK-INCIDENTES.md`, `README.en.md` and `docs/CASE-STUDY.md`.

[Repository](https://github.com/Sokir1/emporio-mvp) · [InventoryService](https://github.com/Sokir1/emporio-mvp/blob/main/Backend/src/main/java/cl/emporio/service/InventoryService.java) · [lockById](https://github.com/Sokir1/emporio-mvp/blob/main/Backend/src/main/java/cl/emporio/repository/ProductRepository.java) · [FEFO tests](https://github.com/Sokir1/emporio-mvp/blob/main/verification/src/test/java/cl/emporio/FefoAllocationTest.java) · [Concurrency stress](https://github.com/Sokir1/emporio-mvp/blob/main/verification/src/test/java/cl/emporio/StressConcurrencyTest.java) · [REST API](https://github.com/Sokir1/emporio-mvp/blob/main/Backend/src/main/java/cl/emporio/api/ApiInventoryController.java) · [V3 migration](https://github.com/Sokir1/emporio-mvp/blob/main/Backend/src/main/resources/db/migration/V3__constraints_y_indices.sql) · [ADRs](https://github.com/Sokir1/emporio-mvp/tree/main/docs/adr) · [Incident runbook](https://github.com/Sokir1/emporio-mvp/blob/main/docs/RUNBOOK-INCIDENTES.md) · [Architecture](https://github.com/Sokir1/emporio-mvp/blob/main/docs/ARCHITECTURE.md) · [Engineering case study](https://github.com/Sokir1/emporio-mvp/blob/main/docs/CASE-STUDY.md) · [v3.0.0 release](https://github.com/Sokir1/emporio-mvp/releases/tag/v3.0.0)

[![Emporio CI](https://github.com/Sokir1/emporio-mvp/actions/workflows/ci.yml/badge.svg)](https://github.com/Sokir1/emporio-mvp/actions/workflows/ci.yml)

### 02 · Librería Magna — a full-stack personal library

**Node.js 22/24 · Express 4 · PostgreSQL 16 · Vanilla HTML/CSS/JS**

A web application to catalogue books, track reading progress, rate them and administer users. The frontend has no build step and no CDN; the backend is Express with raw SQL and an explicit dependency rule: `routes → controllers → services → db`.

- **Hand-written SQL with clear boundaries.** Parameterized queries (`$1`, `$2`…), whitelisted sorting, escaped `ILIKE` and bounded pagination. Ownership is resolved in the same `WHERE` that fetches the row: someone else's book returns 404, not 403, so its existence is not exposed.
- **Security as a request pipeline.** Helmet with a strict CSP (`'self'`, no CDN), double-submit CSRF (`lm.csrf` + `x-csrf-token`), bcrypt, per-endpoint Zod validation, PostgreSQL-backed sessions, session-id regeneration on login/registration/Google callback, role and account revalidated against PostgreSQL on every protected request, and an `audit_logs` trail for logins, role changes and account deletions.
- **Admin, export and import.** The admin panel uses SQL pagination (`scope=all` for ADMIN), statistics at `/api/books/stats`, CSV/JSON export with formula-neutralised cells, and transactional bulk import.
- **An executable contract and observability.** OpenAPI 3.1 with 26 operations at `/api/docs` plus contract tests; `/api/ready` checks the database and `/api/metrics` exposes Prometheus counters and histograms.
- **Verifiable quality.** 219 tests (174 database-free and 45 PostgreSQL 16 integration), 4/4 browser E2E tests with Edge, 93.39% line and 87.77% branch coverage in the database-free CI run, 0 ESLint errors and 100/100 links verified. CI on Node 22/24 with PostgreSQL 16, a Docker build and weekly CodeQL; ADR 0007–0010, `docs/RUNBOOK-OPERACION.md` and `docs/E2E.md`.
- **A frontend of its own.** Nine pages, light/dark themes and a CSS design system, with no framework, no bundler and no runtime CDN dependencies.

[Repository](https://github.com/Sokir1/libreria-magna) · [CSRF](https://github.com/Sokir1/libreria-magna/blob/main/backend/middleware/csrf.js) · [OpenAPI](https://github.com/Sokir1/libreria-magna/blob/main/docs/openapi.yaml) · [Service tests](https://github.com/Sokir1/libreria-magna/blob/main/backend/test/unit/bookService.test.js) · [PostgreSQL integration](https://github.com/Sokir1/libreria-magna/blob/main/backend/test/integration/books.test.js) · [E2E](https://github.com/Sokir1/libreria-magna/blob/main/docs/E2E.md) · [ADR 0009](https://github.com/Sokir1/libreria-magna/blob/main/docs/adr/0009-paginacion-admin-export-import-transaccional.md) · [Runbook](https://github.com/Sokir1/libreria-magna/blob/main/docs/RUNBOOK-OPERACION.md) · [Architecture](https://github.com/Sokir1/libreria-magna/blob/main/docs/ARCHITECTURE.md) · [Engineering case study](https://github.com/Sokir1/libreria-magna/blob/main/docs/CASE-STUDY.md) · [v3.0.0 release](https://github.com/Sokir1/libreria-magna/releases/tag/v3.0.0)

[![Librería Magna CI](https://github.com/Sokir1/libreria-magna/actions/workflows/ci.yml/badge.svg)](https://github.com/Sokir1/libreria-magna/actions/workflows/ci.yml)
[![Librería Magna CodeQL](https://github.com/Sokir1/libreria-magna/actions/workflows/codeql.yml/badge.svg)](https://github.com/Sokir1/libreria-magna/actions/workflows/codeql.yml)

### 03 · Química Andina — employee attendance

**Java 21 · Swing + FlatLaf 3.8 · JDBC + HikariCP · MariaDB 11.4 · Flyway**

A desktop application for an attendance case study with fictional data: employees clock in and out, and HR reviews lateness, early departures and absences. No ORM: explicit DAO interfaces and JDBC implementations, with business rules in the service layer.

- **Rules V1–V6 with shifts and holidays.** Duplicate clock-ins, clock-outs without a clock-in, duplicate clock-outs, weekends and holidays (`V5__feriados.sql`) are rejected. V5/V6 compare against the assigned shift's start and end times (`turno`), falling back to 09:30:00 and 17:30:00: exactly at the limit the mark is on time/normal, one second late becomes `ATRASADA` and one second early becomes `ANTICIPADA`.
- **Layers you can follow.** UI → services → DAO interfaces → JDBC. Read-only reports come from the `vw_reporte_atrasos`, `vw_reporte_salidas_anticipadas` and `vw_resumen_asistencia` views, plus an absence query, through typed `ServicioReportes` methods with CSV export.
- **Audit and sign-in lockout.** `ServicioAuditoria` records logins and employee create/update/delete operations in `auditoria_evento` (`V6__auditoria_eventos.sql`); `ControlIntentosLogin` blocks the email for 15 minutes after five failed attempts.
- **Passwords migrated without breaking access.** PBKDF2-HMAC-SHA256 with 600,000 iterations and a 16-byte salt; legacy SHA-256 hashes still verify and are replaced with PBKDF2 on the next successful login.
- **A UI that does not freeze.** Login and clock-ins run in a `SwingWorker` through `TareasUI`, and errors are translated into dialogs on the UI thread. Panels and the asynchronous contract are tested in headless mode.
- **Verifiable quality.** 145 fast tests with `./mvnw clean verify`; the `-Pintegration` profile adds 21 H2 DAO tests and 7/7 `MariaDbAsistenciaIT` tests against real MariaDB 11.4 with Testcontainers, applying `V1`–`V6` (173 total). `ArchitectureRulesTest` fixes the layer dependencies, `PasswordSecurityTest` the PBKDF2 contract, and the build runs JaCoCo and SpotBugs. CI on Java 21/25, CodeQL, ADR 0006–0009 and `docs/RUNBOOK-OPERACION.md`.

[Repository](https://github.com/Sokir1/quimica-andina) · [ServicioAsistencia](https://github.com/Sokir1/quimica-andina/blob/main/src/main/java/cl/quimicaandina/asistencia/servicio/ServicioAsistencia.java) · [ServicioReportes](https://github.com/Sokir1/quimica-andina/blob/main/src/main/java/cl/quimicaandina/asistencia/servicio/ServicioReportes.java) · [ServicioAuditoria](https://github.com/Sokir1/quimica-andina/blob/main/src/main/java/cl/quimicaandina/asistencia/servicio/ServicioAuditoria.java) · [ControlIntentosLogin](https://github.com/Sokir1/quimica-andina/blob/main/src/main/java/cl/quimicaandina/asistencia/servicio/ControlIntentosLogin.java) · [PasswordUtil](https://github.com/Sokir1/quimica-andina/blob/main/src/main/java/cl/quimicaandina/asistencia/util/PasswordUtil.java) · [Rule tests](https://github.com/Sokir1/quimica-andina/blob/main/src/test/java/cl/quimicaandina/asistencia/servicio/ServicioAsistenciaTest.java) · [ADRs](https://github.com/Sokir1/quimica-andina/tree/main/docs/adr) · [Runbook](https://github.com/Sokir1/quimica-andina/blob/main/docs/RUNBOOK-OPERACION.md) · [Architecture](https://github.com/Sokir1/quimica-andina/blob/main/docs/ARCHITECTURE.md) · [Engineering case study](https://github.com/Sokir1/quimica-andina/blob/main/docs/CASE-STUDY.md) · [v3.0.0 release](https://github.com/Sokir1/quimica-andina/releases/tag/v3.0.0)

[![Química Andina CI](https://github.com/Sokir1/quimica-andina/actions/workflows/ci.yml/badge.svg)](https://github.com/Sokir1/quimica-andina/actions/workflows/ci.yml)

### 04 · Comercializadora Ángel — offline Android inventory

**Java 11 · Android SDK 37 · SQLite · Material Components 1.14**

An Android application for the warehouse: products, categories, suppliers, users and stock movements. Everything lives in a local SQLite database, with no backend and no synchronisation.

- **One-gram precision.** Stock is persisted as integer grams; the UI captures kilograms with up to three decimals, and the v6 migration converts legacy balances with `CAST(round(stock * 1000) AS INTEGER)`. The schema enforces the invariant with `CHECK (typeof(stock_actual) = 'integer' AND stock_actual >= 0)`.
- **Case-insensitive unique SKU.** `sku_codigo TEXT NOT NULL COLLATE NOCASE UNIQUE CHECK(length(trim(sku_codigo)) > 0)`: `abc` and `ABC` are the same SKU, and empty codes are rejected.
- **Stock and movement in one transaction.** `DBHelper.registrarMovimiento` updates the balance and then inserts the movement; if a validation, a reference or the stock range fails, the whole transaction rolls back. Suppliers are only allowed on entries, and deletes are logical so history survives.
- **Tests against the real database.** Eight instrumented tests create their own databases and verify precision, SKU uniqueness, atomic movements, logical deletes and the v5 → v6 migration. The repository stays in its `master` state and is not part of the v3 release: it has no CI workflow configured, and the tests require an emulator or device.

[Repository](https://github.com/Sokir1/comercializadora-angel-inventario-sqlite) · [DBHelper](https://github.com/Sokir1/comercializadora-angel-inventario-sqlite/blob/master/app/src/main/java/com/example/sqlite/DBHelper.java) · [Schema](https://github.com/Sokir1/comercializadora-angel-inventario-sqlite/blob/master/docs/esquema.sql) · [Instrumented tests](https://github.com/Sokir1/comercializadora-angel-inventario-sqlite/blob/master/app/src/androidTest/java/com/example/sqlite/InventarioDatabaseTest.java)

## How I work

| Practice | What it looks like in the code | Evidence |
| --- | --- | --- |
| **Architecture and ADRs** | Layers with an explicit dependency rule and decisions recorded in MADR format; exceptions are documented instead of hidden. | [Emporio](https://github.com/Sokir1/emporio-mvp/tree/main/docs/adr) · [Magna](https://github.com/Sokir1/libreria-magna/tree/main/docs/adr) · [Química Andina](https://github.com/Sokir1/quimica-andina/tree/main/docs/adr) |
| **Concurrency and data integrity** | Pessimistic locking in a total order, transactions that write stock and audit together, `UNIQUE`/`CHECK` constraints and versioned migrations. | [lockById](https://github.com/Sokir1/emporio-mvp/blob/main/Backend/src/main/java/cl/emporio/repository/ProductRepository.java) · [stress test](https://github.com/Sokir1/emporio-mvp/blob/main/verification/src/test/java/cl/emporio/StressConcurrencyTest.java) · [conditional UPDATE](https://github.com/Sokir1/quimica-andina/blob/main/src/main/java/cl/quimicaandina/asistencia/dao/RegistroDaoJdbc.java) |
| **Security posture** | CSRF, secure session cookies with regeneration, salted password hashing, role- and ownership-based authorization, attempt limits, audit logs and CodeQL analysis. | [Threat model](https://github.com/Sokir1/emporio-mvp/blob/main/docs/SEGURIDAD.md) · [Double-submit CSRF](https://github.com/Sokir1/libreria-magna/blob/main/backend/middleware/csrf.js) · [audit trail](https://github.com/Sokir1/libreria-magna/blob/main/backend/services/auditService.js) · [OWASP suite](https://github.com/Sokir1/emporio-mvp/blob/main/verification/src/test/java/cl/emporio/web/SecurityHardeningTest.java) · [PBKDF2](https://github.com/Sokir1/quimica-andina/blob/main/src/main/java/cl/quimicaandina/asistencia/util/PasswordUtil.java) |
| **Testing and CI** | A fast suite with no infrastructure, integration against the real database where it matters, browser E2E, published coverage and a version matrix. | [Emporio verification](https://github.com/Sokir1/emporio-mvp/blob/main/verification/pom.xml) · [Magna scripts](https://github.com/Sokir1/libreria-magna/blob/main/backend/package.json) · [Magna E2E](https://github.com/Sokir1/libreria-magna/blob/main/backend/test/e2e/app.e2e.test.js) · [Química Andina pom](https://github.com/Sokir1/quimica-andina/blob/main/pom.xml) |
| **Observability and operations** | Health checks, business metrics, `requestId` logs, graceful shutdown, container healthchecks and incident runbooks. | [Actuator/Prometheus](https://github.com/Sokir1/emporio-mvp/blob/main/Backend/src/main/resources/application.properties) · [Grafana dashboard](https://github.com/Sokir1/emporio-mvp/blob/main/docker/observability/grafana/dashboards/emporio-inventario.json) · [Magna metrics](https://github.com/Sokir1/libreria-magna/blob/main/backend/routes/opsRoutes.js) · [Química Andina runbook](https://github.com/Sokir1/quimica-andina/blob/main/docs/RUNBOOK-OPERACION.md) |

## Verification

Each project can be run and checked on its own. These are the commands I use:

| Project | Command | What it covers |
| --- | --- | --- |
| Emporio | `./mvnw -f verification/pom.xml verify` | 232 fast tests on H2 and a JaCoCo report; the 5 MariaDB 11.4 integration tests run separately with Testcontainers |
| Librería Magna | `cd backend && npm ci && npm test` | 219 tests: 174 run without a database and 45 activate when `TEST_DATABASE_URL` points to PostgreSQL 16; `npm run test:e2e` adds 4/4 with Edge |
| Química Andina | `./mvnw clean verify` and `./mvnw clean verify -Pintegration` | 145 fast tests, JaCoCo and SpotBugs; the `integration` profile adds 21 H2 DAO tests and 7/7 MariaDB 11.4 tests (173 total) |
| Android inventory | `./gradlew connectedDebugAndroidTest` | 8 instrumented tests that need an emulator or device; the repository has no CI configured |

## Scope

These are portfolio projects, not production systems. I would rather state the boundaries up front than have you discover them in an interview:

- **Emporio** records internal sales; it does not issue Chilean SII tax documents, integrate scales or barcode scanners, or support partial returns. The `/api/v1` API covers reads, sales and reconciliation, while management stays in the web UI. Observability is optional and alerts are on-screen only, with no external notifications. The desktop shell is Windows-only.
- **Química Andina** implements the case rules with shifts and holidays; vacations, justified absences, night shifts, overtime and payroll are out of scope.
- **Librería Magna** has no email-based password recovery and no file uploads; covers are referenced by URL. Audit events are best-effort, and metrics and rate limits live in process memory.
- **Android inventory** is device-only, with no synchronisation, and keeps demo credentials that must be replaced before using real data.

The details behind each boundary and the decisions that support it are in [docs/PROJECTS.md](docs/PROJECTS.md) (Spanish).

## Stack

- **Backend:** Java 21, Spring Boot 3.5, Spring Security, JPA, JDBC, Maven, Node.js 22/24, Express 4.
- **Data:** MariaDB 11.4, PostgreSQL 16, SQLite, Flyway, SQL with pagination, locks and indexes.
- **Interface:** Thymeleaf, vanilla HTML/CSS/JavaScript, Swing + FlatLaf, Android SDK + Material Components.
- **Quality:** JUnit 5, Mockito, Testcontainers, `node:test`, Playwright, JaCoCo, c8, SpotBugs, ArchUnit, ESLint, Prettier, CodeQL, GitHub Actions, Docker.
- **Operations:** Actuator + Micrometer, Prometheus, Grafana, business metrics, health/readiness and runbooks.

## Let's talk

Do you have a backend, full-stack or mobile opportunity? Email me at **[leanderleander19@gmail.com](mailto:leanderleander19@gmail.com)** and let's talk about the role and what I can contribute.

<sub><a href="docs/PROJECTS.md">Technical cases (ES)</a> · <a href="docs/PORTFOLIO.md">How I maintain this portfolio</a> · <a href="docs/PROJECT_README_TEMPLATE.md">Project template</a> · <a href="README.md">Versión en español</a> · Updated November 2026</sub>
