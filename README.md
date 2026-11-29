<p align="center">
  <img src="assets/header.svg" alt="Sokir1 — Ingeniero de software. Java, Spring Boot, SQL, Node.js y Android." width="100%">
</p>

<p align="center">
  <a href="#proyectos">Proyectos</a> ·
  <a href="#cómo-trabajo">Cómo trabajo</a> ·
  <a href="#verificación">Verificación</a> ·
  <a href="docs/PROJECTS.md">Casos técnicos</a> ·
  <a href="README.en.md">English</a> ·
  <a href="mailto:leanderleander19@gmail.com">Contacto</a>
</p>

## Hola, soy Sokir1

Desarrollador de software en **Ovalle, Chile**. Me interesa el punto donde el producto se vuelve difícil: cuando dos personas venden el último lote al mismo tiempo, cuando una salida de bodega no puede dejar stock negativo, cuando una regla de asistencia tiene que ser exacta al segundo.

Trabajo con **Java / Spring Boot**, **SQL** y **Node.js**, y también construyo aplicaciones **Android**. Los tres proyectos backend tienen publicada la release v3.0.0, con integración continua y decisiones de arquitectura documentadas; el inventario Android queda fuera de esa release y conserva su estado de `master`, con su propio esquema SQLite y pruebas instrumentadas. No son maquetas: cada sección enlaza al código y a la evidencia para que puedas revisarla.

**Busco un rol backend, full-stack o mobile donde pueda hacerme cargo de sistemas con datos reales.** Si tienes una oportunidad, escríbeme a **[leanderleander19@gmail.com](mailto:leanderleander19@gmail.com)**.

## Proyectos

### 01 · Emporio — ventas e inventario por lote

**Java 21 · Spring Boot 3.5 · MariaDB 11.4 · Flyway · Thymeleaf · WebView2 (C#) · API REST `/api/v1`**

Sistema de ventas, bodega y vencimientos para el Emporio Frutos Secos y Quesos (Ovalle). La web se renderiza en el servidor con Thymeleaf y una aplicación Windows con WebView2 envuelve el mismo backend: no hay una segunda interfaz que mantener. La v3.0.0 suma una API REST versionada, un stack opcional de observabilidad y un build que exige arquitectura, análisis estático y cobertura.

- **FEFO de verdad.** Los lotes elegibles se ordenan por vencimiento ascendente —los que no tienen vencimiento van al final—, luego por fecha de recepción e id. Un lote que vence hoy todavía se vende; los retenidos y vencidos se informan aparte. Una venta repartida entre lotes redondea una sola vez por producto.
- **Bloqueos sin interbloqueo.** Toda escritura de stock bloquea el producto con `SELECT ... FOR UPDATE`. Una venta con varios productos toma los bloqueos en orden ascendente de id mediante un `TreeMap`; la anulación vuelve a bloquear los productos ordenados antes de reponer cada tramo en su lote original. `StressConcurrencyTest` lo ejecuta con 14–20 hilos.
- **Lecturas y esquema bajo control.** Paginación en SQL, lista blanca de orden, consulta de movimientos en dos fases e índices creados en `V2`; `V3` agrega los `CHECK` e índices que faltaban. Flyway es la fuente del esquema (`V1`–`V3`); Hibernate solo lo valida (`ddl-auto=validate`).
- **API REST versionada.** `/api/v1` expone catálogo, alertas, ventas, movimientos y conciliación `sum(movements) == lot.quantity` (solo ADMIN) sobre los mismos servicios de la web. Los errores son `ProblemDetail` (RFC 7807), el contrato OpenAPI se publica en `/v3/api-docs` y las escrituras usan comandos `record` inmutables.
- **Operación y seguridad.** Roles `ADMIN`/`VENTAS`, CSRF, `changeSessionId`, límite de 5 intentos de login en 15 minutos, auditoría de seguridad, cabeceras endurecidas y una prueba por reflexión que enumera cada ruta y falla si alguna no declara su rol. Actuator expone `health`, `metrics` y `prometheus`; los dos últimos exigen ADMIN, y el perfil `observability` levanta Prometheus + Grafana con un dashboard versionado.
- **Calidad verificable.** 232 pruebas rápidas sobre H2, 5 pruebas de integración con MariaDB 11.4 real vía Testcontainers, reglas de arquitectura con ArchUnit, suites OWASP y de accesibilidad, SpotBugs en 0, JaCoCo 89,4 % de líneas y 86,5 % de instrucciones, CI en Java 21/25 y CodeQL. La release suma ADR 0007–0010, `docs/RUNBOOK-INCIDENTES.md`, `README.en.md` y `docs/CASE-STUDY.md`.

[Repositorio](https://github.com/Sokir1/emporio-mvp) · [InventoryService](https://github.com/Sokir1/emporio-mvp/blob/main/Backend/src/main/java/cl/emporio/service/InventoryService.java) · [lockById](https://github.com/Sokir1/emporio-mvp/blob/main/Backend/src/main/java/cl/emporio/repository/ProductRepository.java) · [Pruebas FEFO](https://github.com/Sokir1/emporio-mvp/blob/main/verification/src/test/java/cl/emporio/FefoAllocationTest.java) · [Concurrencia](https://github.com/Sokir1/emporio-mvp/blob/main/verification/src/test/java/cl/emporio/StressConcurrencyTest.java) · [API REST](https://github.com/Sokir1/emporio-mvp/blob/main/Backend/src/main/java/cl/emporio/api/ApiInventoryController.java) · [Migración V3](https://github.com/Sokir1/emporio-mvp/blob/main/Backend/src/main/resources/db/migration/V3__constraints_y_indices.sql) · [ADR](https://github.com/Sokir1/emporio-mvp/tree/main/docs/adr) · [Runbook de incidentes](https://github.com/Sokir1/emporio-mvp/blob/main/docs/RUNBOOK-INCIDENTES.md) · [Arquitectura](https://github.com/Sokir1/emporio-mvp/blob/main/docs/ARCHITECTURE.md) · [Caso de ingeniería (EN)](https://github.com/Sokir1/emporio-mvp/blob/main/docs/CASE-STUDY.md) · [Release v3.0.0](https://github.com/Sokir1/emporio-mvp/releases/tag/v3.0.0)

[![CI de Emporio](https://github.com/Sokir1/emporio-mvp/actions/workflows/ci.yml/badge.svg)](https://github.com/Sokir1/emporio-mvp/actions/workflows/ci.yml)

### 02 · Librería Magna — biblioteca personal full-stack

**Node.js 22/24 · Express 4 · PostgreSQL 16 · HTML/CSS/JS sin framework**

Aplicación web para catalogar libros, seguir el progreso de lectura, valorar y administrar usuarios. El frontend no tiene build ni CDN; el backend es Express con SQL directo y una regla de dependencia explícita: `routes → controllers → services → db`.

- **SQL a mano, con límites claros.** Consultas parametrizadas (`$1`, `$2`…), orden por lista blanca, `ILIKE` escapado y paginación acotada. La propiedad se resuelve en el mismo `WHERE` que trae la fila: un libro ajeno responde 404, no 403, para no filtrar su existencia.
- **Seguridad como pipeline.** Helmet con CSP estricta (`'self'`, sin CDN), CSRF double-submit (`lm.csrf` + `x-csrf-token`), bcrypt, validación Zod por endpoint, sesiones en PostgreSQL, regeneración del id de sesión en login/registro/Google, rol y existencia revalidados contra la base en cada petición protegida y auditoría de login, cambios de rol y bajas en `audit_logs`.
- **Administración, exportación e importación.** El panel usa paginación en SQL (`scope=all` para ADMIN), estadísticas en `/api/books/stats`, exportación CSV/JSON con celdas neutralizadas contra fórmulas e importación masiva transaccional.
- **Contrato y observabilidad ejecutables.** OpenAPI 3.1 con 26 operaciones en `/api/docs` y pruebas de contrato; `/api/ready` comprueba la base y `/api/metrics` publica contadores e histogramas en formato Prometheus.
- **Calidad verificable.** 219 tests (174 sin base y 45 de integración con PostgreSQL 16), 4/4 pruebas E2E de navegador con Edge, cobertura de 93,39 % de líneas y 87,77 % de ramas en CI sin base, 0 errores de ESLint y 100/100 enlaces verificados. CI en Node 22/24 con PostgreSQL 16, build Docker y CodeQL semanal; ADR 0007–0010, `docs/RUNBOOK-OPERACION.md` y `docs/E2E.md`.
- **Interfaz propia.** Nueve páginas, tema claro/oscuro y sistema de diseño en CSS, sin framework, sin bundler y sin dependencias de CDN en runtime.

[Repositorio](https://github.com/Sokir1/libreria-magna) · [CSRF](https://github.com/Sokir1/libreria-magna/blob/main/backend/middleware/csrf.js) · [OpenAPI](https://github.com/Sokir1/libreria-magna/blob/main/docs/openapi.yaml) · [Pruebas de servicio](https://github.com/Sokir1/libreria-magna/blob/main/backend/test/unit/bookService.test.js) · [Integración PostgreSQL](https://github.com/Sokir1/libreria-magna/blob/main/backend/test/integration/books.test.js) · [E2E](https://github.com/Sokir1/libreria-magna/blob/main/docs/E2E.md) · [ADR 0009](https://github.com/Sokir1/libreria-magna/blob/main/docs/adr/0009-paginacion-admin-export-import-transaccional.md) · [Runbook](https://github.com/Sokir1/libreria-magna/blob/main/docs/RUNBOOK-OPERACION.md) · [Arquitectura](https://github.com/Sokir1/libreria-magna/blob/main/docs/ARCHITECTURE.md) · [Caso de ingeniería (EN)](https://github.com/Sokir1/libreria-magna/blob/main/docs/CASE-STUDY.md) · [Release v3.0.0](https://github.com/Sokir1/libreria-magna/releases/tag/v3.0.0)

[![CI de Librería Magna](https://github.com/Sokir1/libreria-magna/actions/workflows/ci.yml/badge.svg)](https://github.com/Sokir1/libreria-magna/actions/workflows/ci.yml)
[![CodeQL de Librería Magna](https://github.com/Sokir1/libreria-magna/actions/workflows/codeql.yml/badge.svg)](https://github.com/Sokir1/libreria-magna/actions/workflows/codeql.yml)

### 03 · Química Andina — control de asistencia

**Java 21 · Swing + FlatLaf 3.8 · JDBC + HikariCP · MariaDB 11.4 · Flyway**

Aplicación de escritorio para un caso de control de asistencia con datos ficticios: cada trabajador marca entrada y salida, y Recursos Humanos consulta atrasos, salidas anticipadas e inasistencias. Sin ORM: interfaces DAO e implementaciones JDBC explícitas, con las reglas de negocio en la capa de servicio.

- **Reglas V1–V6 con turnos y feriados.** Entrada duplicada, salida sin entrada, salida duplicada, fin de semana y feriados (`V5__feriados.sql`) se rechazan. V5/V6 comparan contra la hora de entrada y salida del turno asignado (`turno`), con 09:30:00 y 17:30:00 como respaldo: exactamente a la hora límite la marca es puntual/normal, un segundo después queda `ATRASADA` y un segundo antes queda `ANTICIPADA`.
- **Capas que se pueden seguir.** UI → servicios → interfaces DAO → JDBC. Los reportes de solo lectura salen de las vistas `vw_reporte_atrasos`, `vw_reporte_salidas_anticipadas` y `vw_resumen_asistencia`, más una consulta de inasistencias, a través de `ServicioReportes` con métodos tipados y exportación CSV.
- **Auditoría y bloqueo de acceso.** `ServicioAuditoria` registra accesos y altas/cambios/bajas de personas en `auditoria_evento` (`V6__auditoria_eventos.sql`); `ControlIntentosLogin` bloquea el correo 15 minutos después de 5 intentos fallidos.
- **Contraseñas migradas sin romper el acceso.** PBKDF2-HMAC-SHA256 con 600 000 iteraciones y sal de 16 bytes; los hashes SHA-256 históricos siguen verificando y se reemplazan por PBKDF2 en el siguiente inicio de sesión exitoso.
- **Interfaz que no se congela.** El login y la marcación corren en `SwingWorker` a través de `TareasUI`, y los errores se traducen a diálogos en el hilo de interfaz. Los paneles y el contrato asincrónico se prueban en modo headless.
- **Calidad verificable.** 145 pruebas rápidas con `./mvnw clean verify`; el perfil `-Pintegration` suma 21 pruebas de DAO sobre H2 y 7/7 de `MariaDbAsistenciaIT` contra MariaDB 11.4 real con Testcontainers, aplicando `V1`–`V6` (173 en total). `ArchitectureRulesTest` fija las dependencias entre capas, `PasswordSecurityTest` el contrato PBKDF2, y el build corre JaCoCo y SpotBugs. CI en Java 21/25, CodeQL, ADR 0006–0009 y `docs/RUNBOOK-OPERACION.md`.

[Repositorio](https://github.com/Sokir1/quimica-andina) · [ServicioAsistencia](https://github.com/Sokir1/quimica-andina/blob/main/src/main/java/cl/quimicaandina/asistencia/servicio/ServicioAsistencia.java) · [ServicioReportes](https://github.com/Sokir1/quimica-andina/blob/main/src/main/java/cl/quimicaandina/asistencia/servicio/ServicioReportes.java) · [ServicioAuditoria](https://github.com/Sokir1/quimica-andina/blob/main/src/main/java/cl/quimicaandina/asistencia/servicio/ServicioAuditoria.java) · [ControlIntentosLogin](https://github.com/Sokir1/quimica-andina/blob/main/src/main/java/cl/quimicaandina/asistencia/servicio/ControlIntentosLogin.java) · [PasswordUtil](https://github.com/Sokir1/quimica-andina/blob/main/src/main/java/cl/quimicaandina/asistencia/util/PasswordUtil.java) · [Pruebas de reglas](https://github.com/Sokir1/quimica-andina/blob/main/src/test/java/cl/quimicaandina/asistencia/servicio/ServicioAsistenciaTest.java) · [ADR](https://github.com/Sokir1/quimica-andina/tree/main/docs/adr) · [Runbook](https://github.com/Sokir1/quimica-andina/blob/main/docs/RUNBOOK-OPERACION.md) · [Arquitectura](https://github.com/Sokir1/quimica-andina/blob/main/docs/ARCHITECTURE.md) · [Caso de ingeniería (EN)](https://github.com/Sokir1/quimica-andina/blob/main/docs/CASE-STUDY.md) · [Release v3.0.0](https://github.com/Sokir1/quimica-andina/releases/tag/v3.0.0)

[![CI de Química Andina](https://github.com/Sokir1/quimica-andina/actions/workflows/ci.yml/badge.svg)](https://github.com/Sokir1/quimica-andina/actions/workflows/ci.yml)

### 04 · Comercializadora Ángel — inventario Android offline

**Java 11 · Android SDK 37 · SQLite · Material Components 1.14**

Aplicación Android para la bodega: productos, categorías, proveedores, usuarios y movimientos de entrada y salida. Todo vive en una base SQLite local, sin backend ni sincronización.

- **Precisión de un gramo.** El stock se persiste en gramos enteros; la interfaz captura kilogramos con hasta tres decimales y la migración v6 convierte los saldos heredados con `CAST(round(stock * 1000) AS INTEGER)`. El esquema refuerza la invariante con `CHECK (typeof(stock_actual) = 'integer' AND stock_actual >= 0)`.
- **SKU único sin distinguir mayúsculas.** `sku_codigo TEXT NOT NULL COLLATE NOCASE UNIQUE CHECK(length(trim(sku_codigo)) > 0)`: `abc` y `ABC` son el mismo SKU, y el catálogo no acepta códigos vacíos.
- **Movimiento y stock en una transacción.** `DBHelper.registrarMovimiento` actualiza el saldo y luego inserta el movimiento; si falla una validación, una referencia o el rango de stock, se revierte todo. El proveedor solo se admite en entradas y las bajas son lógicas para conservar el historial.
- **Pruebas sobre la base real.** Ocho pruebas instrumentadas crean sus propias bases y verifican precisión, unicidad de SKU, movimientos atómicos, bajas lógicas y la migración v5 → v6. El repositorio queda en su estado de `master` y no forma parte de la release v3: no tiene un workflow de CI configurado y las pruebas requieren un emulador o dispositivo.

[Repositorio](https://github.com/Sokir1/comercializadora-angel-inventario-sqlite) · [DBHelper](https://github.com/Sokir1/comercializadora-angel-inventario-sqlite/blob/master/app/src/main/java/com/example/sqlite/DBHelper.java) · [Esquema](https://github.com/Sokir1/comercializadora-angel-inventario-sqlite/blob/master/docs/esquema.sql) · [Pruebas instrumentadas](https://github.com/Sokir1/comercializadora-angel-inventario-sqlite/blob/master/app/src/androidTest/java/com/example/sqlite/InventarioDatabaseTest.java)

## Cómo trabajo

| Práctica | Cómo se ve en el código | Evidencia |
| --- | --- | --- |
| **Arquitectura y ADR** | Capas con una regla de dependencia explícita y decisiones registradas en formato MADR; las excepciones se documentan en vez de esconderse. | [Emporio](https://github.com/Sokir1/emporio-mvp/tree/main/docs/adr) · [Magna](https://github.com/Sokir1/libreria-magna/tree/main/docs/adr) · [Química Andina](https://github.com/Sokir1/quimica-andina/tree/main/docs/adr) |
| **Concurrencia e integridad** | Bloqueo pesimista en orden total, transacciones que escriben stock y auditoría juntas, restricciones `UNIQUE`/`CHECK` y migraciones versionadas. | [lockById](https://github.com/Sokir1/emporio-mvp/blob/main/Backend/src/main/java/cl/emporio/repository/ProductRepository.java) · [prueba de estrés](https://github.com/Sokir1/emporio-mvp/blob/main/verification/src/test/java/cl/emporio/StressConcurrencyTest.java) · [UPDATE condicional](https://github.com/Sokir1/quimica-andina/blob/main/src/main/java/cl/quimicaandina/asistencia/dao/RegistroDaoJdbc.java) |
| **Seguridad** | CSRF, sesiones con cookie segura y regeneración, hash de contraseñas con sal, autorización por rol y propiedad, límites de intentos, auditoría y análisis CodeQL. | [Modelo de amenazas](https://github.com/Sokir1/emporio-mvp/blob/main/docs/SEGURIDAD.md) · [CSRF double-submit](https://github.com/Sokir1/libreria-magna/blob/main/backend/middleware/csrf.js) · [auditoría](https://github.com/Sokir1/libreria-magna/blob/main/backend/services/auditService.js) · [OWASP](https://github.com/Sokir1/emporio-mvp/blob/main/verification/src/test/java/cl/emporio/web/SecurityHardeningTest.java) · [PBKDF2](https://github.com/Sokir1/quimica-andina/blob/main/src/main/java/cl/quimicaandina/asistencia/util/PasswordUtil.java) |
| **Pruebas y CI** | Suite rápida sin infraestructura, integración con la base real donde aporta valor, E2E de navegador, cobertura publicada y matriz de versiones. | [verification de Emporio](https://github.com/Sokir1/emporio-mvp/blob/main/verification/pom.xml) · [scripts de Magna](https://github.com/Sokir1/libreria-magna/blob/main/backend/package.json) · [E2E de Magna](https://github.com/Sokir1/libreria-magna/blob/main/backend/test/e2e/app.e2e.test.js) · [pom de Química Andina](https://github.com/Sokir1/quimica-andina/blob/main/pom.xml) |
| **Observabilidad y operación** | Health checks, métricas de negocio, logs con `requestId`, apagado ordenado, contenedores con healthcheck y runbooks de incidentes. | [Actuator/Prometheus](https://github.com/Sokir1/emporio-mvp/blob/main/Backend/src/main/resources/application.properties) · [dashboard de Grafana](https://github.com/Sokir1/emporio-mvp/blob/main/docker/observability/grafana/dashboards/emporio-inventario.json) · [métricas de Magna](https://github.com/Sokir1/libreria-magna/blob/main/backend/routes/opsRoutes.js) · [runbook de Química Andina](https://github.com/Sokir1/quimica-andina/blob/main/docs/RUNBOOK-OPERACION.md) |

## Verificación

Cada proyecto se puede ejecutar y comprobar por separado. Estos son los comandos que uso:

| Proyecto | Comando | Qué cubre |
| --- | --- | --- |
| Emporio | `./mvnw -f verification/pom.xml verify` | 232 pruebas rápidas sobre H2 y reporte JaCoCo; las 5 pruebas de integración con MariaDB 11.4 se ejecutan aparte con Testcontainers |
| Librería Magna | `cd backend && npm ci && npm test` | 219 tests: 174 corren sin base y 45 se activan con `TEST_DATABASE_URL` apuntando a PostgreSQL 16; `npm run test:e2e` suma 4/4 con Edge |
| Química Andina | `./mvnw clean verify` y `./mvnw clean verify -Pintegration` | 145 pruebas rápidas, JaCoCo y SpotBugs; el perfil `integration` suma 21 de DAO sobre H2 y 7/7 de MariaDB 11.4 (173 en total) |
| Inventario Android | `./gradlew connectedDebugAndroidTest` | 8 pruebas instrumentadas que necesitan emulador o dispositivo; el repositorio no tiene CI configurado |

## Alcance

Estos son proyectos de portafolio, no sistemas en producción. Prefiero decir qué no cubren antes de que lo descubras en una entrevista:

- **Emporio** registra ventas internas; no emite boletas ni facturas del SII, no integra balanzas ni códigos de barras y no soporta devoluciones parciales. La API `/api/v1` cubre consulta, venta y conciliación, mientras la administración sigue en la web. La observabilidad es opcional y las alertas son de pantalla, sin notificaciones externas. La aplicación de escritorio es Windows.
- **Química Andina** implementa las reglas del caso con turnos y feriados; vacaciones, ausencias justificadas, turnos nocturnos, horas extra y remuneraciones quedan fuera de alcance.
- **Librería Magna** no tiene recuperación de contraseña por correo ni subida de archivos; las portadas se referencian por URL. Los eventos de auditoría son *best effort* y las métricas y límites de peticiones viven en memoria del proceso.
- **Inventario Android** funciona solo en el dispositivo, sin sincronización, y conserva credenciales de demostración que deben reemplazarse antes de usarlo con datos reales.

El detalle de cada límite y de las decisiones que lo sostienen está en [docs/PROJECTS.md](docs/PROJECTS.md).

## Stack

- **Backend:** Java 21, Spring Boot 3.5, Spring Security, JPA, JDBC, Maven, Node.js 22/24, Express 4.
- **Datos:** MariaDB 11.4, PostgreSQL 16, SQLite, Flyway, SQL con paginación, locks e índices.
- **Interfaz:** Thymeleaf, HTML/CSS/JavaScript sin framework, Swing + FlatLaf, Android SDK + Material Components.
- **Calidad:** JUnit 5, Mockito, Testcontainers, `node:test`, Playwright, JaCoCo, c8, SpotBugs, ArchUnit, ESLint, Prettier, CodeQL, GitHub Actions, Docker.
- **Operación:** Actuator + Micrometer, Prometheus, Grafana, métricas de negocio, health/readiness y runbooks.

## Conversemos

¿Tienes una oportunidad en desarrollo backend, full-stack o mobile? Escríbeme a **[leanderleander19@gmail.com](mailto:leanderleander19@gmail.com)** y conversemos sobre el puesto y lo que puedo aportar.

<sub><a href="docs/PROJECTS.md">Casos técnicos</a> · <a href="docs/PORTFOLIO.md">Cómo mantengo este portafolio</a> · <a href="docs/PROJECT_README_TEMPLATE.md">Plantilla de proyecto</a> · <a href="README.en.md">English version</a> · Actualizado en noviembre de 2026</sub>
