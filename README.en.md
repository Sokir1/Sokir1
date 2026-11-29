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

I work with **Java / Spring Boot**, **SQL** and **Node.js**, and I also build **Android** applications. The three backend projects are part of the v3.0.0 release, with continuous integration and documented architecture decisions; the Android inventory app stays outside that release in its `master` state, with its own SQLite schema and instrumented tests. They are not mockups: every section links to the code and the evidence so you can inspect it.

**I'm looking for a backend, full-stack or mobile role where I can own systems that handle real data.** If you have an opportunity, email me at **[leanderleander19@gmail.com](mailto:leanderleander19@gmail.com)**.

## Projects

### 01 · Emporio — sales and lot-level inventory

**Spring Boot 3.5 · Java 21 · MariaDB 11.4 · Flyway · Thymeleaf · WebView2 (C#)**

A sales, warehouse and expiry-control system for Emporio Frutos Secos y Quesos (Ovalle). The web UI is server-rendered with Thymeleaf, and a Windows desktop shell built with WebView2 wraps the same backend, so there is no second UI to maintain.

- **Real FEFO, not insertion-order FIFO.** Eligible lots are ordered by earliest expiry first — lots without an expiry date go last — then by received date and id. A lot expiring today is still sellable; held and expired lots are reported separately. A sale split across lots is rounded once per product.
- **Deadlock-free locking.** Every stock write locks the product row with `SELECT ... FOR UPDATE`. A sale spanning several products acquires those locks in ascending product-id order through a `TreeMap`; cancellation re-locks the products in sorted order before restoring each line to its original lot.
- **Reads and schema under control.** SQL pagination, an order whitelist, a two-phase movement query, and indexes created in `V2` for FEFO, listings and detail views. Flyway owns the schema; Hibernate only validates it (`ddl-auto=validate`).
- **Operations and security.** `ADMIN`/`VENTAS` roles, CSRF, `changeSessionId`, a limit of five failed login attempts per 15 minutes, a security audit log, hardened headers and a reflection-based test that enumerates every route and fails if one has no declared role. Actuator exposes `health`, `metrics` and `prometheus`; the last two require ADMIN and accept HTTP Basic for the scraper.
- **Verifiable quality.** 157 domain and web tests in the fast suite, real MariaDB 11.4 integration through Testcontainers, JaCoCo, CI on Java 21 and 25, and CodeQL; SpotBugs analyses the backend in `mvn verify`.

[Repository](https://github.com/Sokir1/emporio-mvp) · [InventoryService](https://github.com/Sokir1/emporio-mvp/blob/main/Backend/src/main/java/cl/emporio/service/InventoryService.java) · [lockById](https://github.com/Sokir1/emporio-mvp/blob/main/Backend/src/main/java/cl/emporio/repository/ProductRepository.java) · [FEFO tests](https://github.com/Sokir1/emporio-mvp/blob/main/verification/src/test/java/cl/emporio/FefoAllocationTest.java) · [Concurrency tests](https://github.com/Sokir1/emporio-mvp/blob/main/verification/src/test/java/cl/emporio/ConcurrencyTest.java) · [Locking ADR](https://github.com/Sokir1/emporio-mvp/blob/main/docs/adr/0002-jpa-con-bloqueo-pesimista.md) · [Architecture](https://github.com/Sokir1/emporio-mvp/blob/main/docs/ARCHITECTURE.md) · [Engineering case study](https://github.com/Sokir1/emporio-mvp/blob/main/docs/CASE-STUDY.md)

[![Emporio CI](https://github.com/Sokir1/emporio-mvp/actions/workflows/ci.yml/badge.svg)](https://github.com/Sokir1/emporio-mvp/actions/workflows/ci.yml)

### 02 · Librería Magna — a full-stack personal library

**Node.js 22 · Express 4 · PostgreSQL 16 · Vanilla HTML/CSS/JS**

A web application to catalogue books, track reading progress, rate them and administer users. The frontend has no build step and no CDN; the backend is Express with raw SQL and an explicit dependency rule: `routes → controllers → services → db`.

- **Hand-written SQL with clear boundaries.** Parameterized queries (`$1`, `$2`…), whitelisted sorting, escaped `ILIKE` and bounded pagination. Ownership is resolved in the same `WHERE` that fetches the row: someone else's book returns 404, not 403, so its existence is not exposed.
- **Security as a request pipeline.** Helmet with a CSP, double-submit CSRF (`lm.csrf` + `x-csrf-token`), bcrypt, per-endpoint Zod validation, PostgreSQL-backed sessions, an `httpOnly`/`SameSite=Lax` cookie, per-route rate limits, and a central error handler that leaks neither stack traces nor internal messages.
- **An executable API contract.** OpenAPI 3.1 with 22 operations across 19 paths, Swagger UI at `/api/docs` and `/api/docs.json`. Startup rejects a document that is not 3.1, and the UI attaches the CSRF token to mutating requests.
- **95 unit, 5 HTTP and 26 integration tests.** The runner reports 129 because it also counts three support files; c8 coverage, ESLint and Prettier, CI on Node 22/24 with PostgreSQL 16 and a Docker build, plus weekly CodeQL.
- **A frontend of its own.** Nine pages, light/dark themes and a CSS design system, with no framework, no bundler and no runtime CDN dependencies.

[Repository](https://github.com/Sokir1/libreria-magna) · [CSRF](https://github.com/Sokir1/libreria-magna/blob/main/backend/middleware/csrf.js) · [OpenAPI](https://github.com/Sokir1/libreria-magna/blob/main/docs/openapi.yaml) · [Service tests](https://github.com/Sokir1/libreria-magna/blob/main/backend/test/unit/bookService.test.js) · [PostgreSQL integration](https://github.com/Sokir1/libreria-magna/blob/main/backend/test/integration/books.test.js) · [Testing ADR](https://github.com/Sokir1/libreria-magna/blob/main/docs/adr/0006-estrategia-de-pruebas.md) · [Architecture](https://github.com/Sokir1/libreria-magna/blob/main/docs/ARCHITECTURE.md) · [Engineering case study](https://github.com/Sokir1/libreria-magna/blob/main/docs/CASE-STUDY.md)

[![Librería Magna CI](https://github.com/Sokir1/libreria-magna/actions/workflows/ci.yml/badge.svg)](https://github.com/Sokir1/libreria-magna/actions/workflows/ci.yml)
[![Librería Magna CodeQL](https://github.com/Sokir1/libreria-magna/actions/workflows/codeql.yml/badge.svg)](https://github.com/Sokir1/libreria-magna/actions/workflows/codeql.yml)

### 03 · Química Andina — employee attendance

**Java 21 · Swing + FlatLaf 3.8 · JDBC + HikariCP · MariaDB 11.4 · Flyway**

A desktop application for an attendance case study with fictional data: employees clock in and out, and HR reviews lateness, early departures and absences. No ORM: explicit DAO interfaces and JDBC implementations, with business rules in the service layer.

- **Rules V1–V6 with exact boundaries.** Duplicate clock-ins, clock-outs without a clock-in, duplicate clock-outs and weekends are rejected; a clock-in after 09:30:00 is `ATRASADA` and a clock-out before 17:30:00 is `ANTICIPADA`. At exactly 09:30:00 the clock-in is on time; at exactly 17:30:00 the clock-out is normal. The thresholds are fixed by the case definition, and the `turno` table is used for assignment and reports, not to replace them yet.
- **Layers you can follow.** UI → services → DAO interfaces → JDBC. Read-only reports come from the `vw_reporte_atrasos`, `vw_reporte_salidas_anticipadas` and `vw_resumen_asistencia` views, plus an absence query, through `RegistroDao`, with CSV export.
- **Passwords migrated without breaking access.** PBKDF2-HMAC-SHA256 with 600,000 iterations and a 16-byte salt; legacy SHA-256 hashes still verify and are replaced with PBKDF2 on the next successful login.
- **A UI that does not freeze.** Login and clock-ins run in a `SwingWorker`, and errors are translated into dialogs on the UI thread.
- **50 cases and static analysis.** 41 unit tests and 9 DAO tests with JUnit 5 + Mockito, JaCoCo, SpotBugs and an H2-in-MySQL-mode integration profile; CI on Java 21/25 and CodeQL.

[Repository](https://github.com/Sokir1/quimica-andina) · [ServicioAsistencia](https://github.com/Sokir1/quimica-andina/blob/main/src/main/java/cl/quimicaandina/asistencia/servicio/ServicioAsistencia.java) · [PasswordUtil](https://github.com/Sokir1/quimica-andina/blob/main/src/main/java/cl/quimicaandina/asistencia/util/PasswordUtil.java) · [Rule tests](https://github.com/Sokir1/quimica-andina/blob/main/src/test/java/cl/quimicaandina/asistencia/servicio/ServicioAsistenciaTest.java) · [PBKDF2 ADR](https://github.com/Sokir1/quimica-andina/blob/main/docs/adr/0004-pbkdf2-para-contrasenas.md) · [Architecture](https://github.com/Sokir1/quimica-andina/blob/main/docs/ARCHITECTURE.md) · [Engineering case study](https://github.com/Sokir1/quimica-andina/blob/main/docs/CASE-STUDY.md)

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
| **Concurrency and data integrity** | Pessimistic locking in a total order, transactions that write stock and audit together, `UNIQUE`/`CHECK` constraints and versioned migrations. | [lockById](https://github.com/Sokir1/emporio-mvp/blob/main/Backend/src/main/java/cl/emporio/repository/ProductRepository.java) · [Android transaction](https://github.com/Sokir1/comercializadora-angel-inventario-sqlite/blob/master/app/src/main/java/com/example/sqlite/DBHelper.java) · [conditional UPDATE](https://github.com/Sokir1/quimica-andina/blob/main/src/main/java/cl/quimicaandina/asistencia/dao/RegistroDaoJdbc.java) |
| **Security posture** | CSRF, secure session cookies, salted password hashing, role- and ownership-based authorization, attempt limits and CodeQL analysis. | [Threat model](https://github.com/Sokir1/emporio-mvp/blob/main/docs/SEGURIDAD.md) · [Double-submit CSRF](https://github.com/Sokir1/libreria-magna/blob/main/backend/middleware/csrf.js) · [PBKDF2](https://github.com/Sokir1/quimica-andina/blob/main/src/main/java/cl/quimicaandina/asistencia/util/PasswordUtil.java) |
| **Testing and CI** | A fast suite with no infrastructure, integration against the real database where it matters, published coverage and a version matrix. | [Emporio verification](https://github.com/Sokir1/emporio-mvp/blob/main/verification/pom.xml) · [Magna scripts](https://github.com/Sokir1/libreria-magna/blob/main/backend/package.json) · [Química Andina pom](https://github.com/Sokir1/quimica-andina/blob/main/pom.xml) |
| **Observability and operations** | Health checks, business metrics, `requestId` logs, graceful shutdown and container healthchecks. | [Actuator/Prometheus](https://github.com/Sokir1/emporio-mvp/blob/main/Backend/src/main/resources/application.properties) · [inventory metrics](https://github.com/Sokir1/emporio-mvp/blob/main/Backend/src/main/java/cl/emporio/service/metricas/MetricasInventario.java) · [Magna logs](https://github.com/Sokir1/libreria-magna/blob/main/backend/lib/logger.js) |

## Verification

Each project can be run and checked on its own. These are the commands I use:

| Project | Command | What it covers |
| --- | --- | --- |
| Emporio | `./mvnw -f verification/pom.xml verify` | 157 tests on H2 and a JaCoCo report; MariaDB 11.4 integration runs separately with Testcontainers |
| Librería Magna | `cd backend && npm ci && npm test` | 129 tests: 103 run without a database and 26 activate when `TEST_DATABASE_URL` points to PostgreSQL 16 |
| Química Andina | `./mvnw verify` and `./mvnw verify -Pintegration` | 41 unit tests, JaCoCo and SpotBugs; the `integration` profile adds 9 DAO tests on H2 (50 total) |
| Android inventory | `./gradlew connectedDebugAndroidTest` | 8 instrumented tests that need an emulator or device; the repository has no CI configured |

## Scope

These are portfolio projects, not production systems. I would rather state the boundaries up front than have you discover them in an interview:

- **Emporio** records internal sales; it does not issue Chilean SII tax documents, integrate scales or barcode scanners, or support partial returns. The desktop shell is Windows-only.
- **Química Andina** implements the case rules with fixed thresholds; holidays, night shifts, overtime and payroll are out of scope.
- **Librería Magna** has no email-based password recovery and no file uploads; covers are referenced by URL.
- **Android inventory** is device-only, with no synchronisation, and keeps demo credentials that must be replaced before using real data.

The details behind each boundary and the decisions that support it are in [docs/PROJECTS.md](docs/PROJECTS.md) (Spanish).

## Stack

- **Backend:** Java 21, Spring Boot 3.5, Spring Security, JPA, JDBC, Maven, Node.js 22, Express 4.
- **Data:** MariaDB 11.4, PostgreSQL 16, SQLite, Flyway, SQL with pagination, locks and indexes.
- **Interface:** Thymeleaf, vanilla HTML/CSS/JavaScript, Swing + FlatLaf, Android SDK + Material Components.
- **Quality:** JUnit 5, Mockito, Testcontainers, `node:test`, Playwright, JaCoCo, c8, SpotBugs, ESLint, Prettier, CodeQL, GitHub Actions, Docker.

## Let's talk

Do you have a backend, full-stack or mobile opportunity? Email me at **[leanderleander19@gmail.com](mailto:leanderleander19@gmail.com)** and let's talk about the role and what I can contribute.

<sub><a href="docs/PROJECTS.md">Technical cases (ES)</a> · <a href="docs/PORTFOLIO.md">How I maintain this portfolio</a> · <a href="docs/PROJECT_README_TEMPLATE.md">Project template</a> · <a href="README.md">Versión en español</a> · Updated November 2026</sub>
