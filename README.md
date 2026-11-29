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

Trabajo con **Java / Spring Boot**, **SQL** y **Node.js**, y también construyo aplicaciones **Android**. Los tres proyectos backend están en la release v3.0.0, con integración continua y decisiones de arquitectura documentadas; el inventario Android queda fuera de esa release y conserva su estado de `master`, con su propio esquema SQLite y pruebas instrumentadas. No son maquetas: cada sección enlaza al código y a la evidencia para que puedas revisarla.

**Busco un rol backend, full-stack o mobile donde pueda hacerme cargo de sistemas con datos reales.** Si tienes una oportunidad, escríbeme a **[leanderleander19@gmail.com](mailto:leanderleander19@gmail.com)**.

## Proyectos

### 01 · Emporio — ventas e inventario por lote

**Spring Boot 3.5 · Java 21 · MariaDB 11.4 · Flyway · Thymeleaf · WebView2 (C#)**

Sistema de ventas, bodega y vencimientos para el Emporio Frutos Secos y Quesos (Ovalle). La web se renderiza en el servidor con Thymeleaf y una aplicación Windows con WebView2 envuelve el mismo backend: no hay una segunda interfaz que mantener.

- **FEFO de verdad.** Los lotes elegibles se ordenan por vencimiento ascendente —los que no tienen vencimiento van al final—, luego por fecha de recepción e id. Un lote que vence hoy todavía se vende; los retenidos y vencidos se informan aparte. Una venta repartida entre lotes redondea una sola vez por producto.
- **Bloqueos sin interbloqueo.** Toda escritura de stock bloquea el producto con `SELECT ... FOR UPDATE`. Una venta con varios productos toma los bloqueos en orden ascendente de id mediante un `TreeMap`; la anulación vuelve a bloquear los productos ordenados antes de reponer cada tramo en su lote original.
- **Lecturas y esquema bajo control.** Paginación en SQL, lista blanca de orden, consulta de movimientos en dos fases e índices creados en `V2` para FEFO, listados y detalle. Flyway es la fuente del esquema; Hibernate solo lo valida (`ddl-auto=validate`).
- **Operación y seguridad.** Roles `ADMIN`/`VENTAS`, CSRF, `changeSessionId`, límite de 5 intentos de login en 15 minutos, auditoría de seguridad, cabeceras endurecidas y una prueba por reflexión que enumera cada ruta y falla si alguna no declara su rol. Actuator expone `health`, `metrics` y `prometheus`; los dos últimos exigen ADMIN y admiten HTTP Basic para el scraper.
- **Calidad verificable.** 157 pruebas de dominio y web en la suite rápida, integración real con MariaDB 11.4 mediante Testcontainers, JaCoCo y CI en Java 21 y 25 más CodeQL; SpotBugs analiza el backend en `mvn verify`.

[Repositorio](https://github.com/Sokir1/emporio-mvp) · [InventoryService](https://github.com/Sokir1/emporio-mvp/blob/main/Backend/src/main/java/cl/emporio/service/InventoryService.java) · [lockById](https://github.com/Sokir1/emporio-mvp/blob/main/Backend/src/main/java/cl/emporio/repository/ProductRepository.java) · [Pruebas FEFO](https://github.com/Sokir1/emporio-mvp/blob/main/verification/src/test/java/cl/emporio/FefoAllocationTest.java) · [Concurrencia](https://github.com/Sokir1/emporio-mvp/blob/main/verification/src/test/java/cl/emporio/ConcurrencyTest.java) · [ADR de bloqueo](https://github.com/Sokir1/emporio-mvp/blob/main/docs/adr/0002-jpa-con-bloqueo-pesimista.md) · [Arquitectura](https://github.com/Sokir1/emporio-mvp/blob/main/docs/ARCHITECTURE.md) · [Caso de ingeniería (EN)](https://github.com/Sokir1/emporio-mvp/blob/main/docs/CASE-STUDY.md)

[![CI de Emporio](https://github.com/Sokir1/emporio-mvp/actions/workflows/ci.yml/badge.svg)](https://github.com/Sokir1/emporio-mvp/actions/workflows/ci.yml)

### 02 · Librería Magna — biblioteca personal full-stack

**Node.js 22 · Express 4 · PostgreSQL 16 · HTML/CSS/JS sin framework**

Aplicación web para catalogar libros, seguir el progreso de lectura, valorar y administrar usuarios. El frontend no tiene build ni CDN; el backend es Express con SQL directo y una regla de dependencia explícita: `routes → controllers → services → db`.

- **SQL a mano, con límites claros.** Consultas parametrizadas (`$1`, `$2`…), orden por lista blanca, `ILIKE` escapado y paginación acotada. La propiedad se resuelve en el mismo `WHERE` que trae la fila: un libro ajeno responde 404, no 403, para no filtrar su existencia.
- **Seguridad como pipeline.** Helmet con CSP, CSRF double-submit (`lm.csrf` + `x-csrf-token`), bcrypt, validación Zod por endpoint, sesiones persistidas en PostgreSQL, cookie `httpOnly`/`SameSite=Lax`, límites por ruta y un manejador de errores que no filtra stack ni mensajes internos.
- **Contrato de API ejecutable.** OpenAPI 3.1 con 22 operaciones en 19 rutas, Swagger UI en `/api/docs` y `/api/docs.json`. El arranque rechaza un documento que no sea 3.1 y la UI adjunta el token CSRF a las peticiones mutantes.
- **95 unitarios, 5 HTTP y 26 de integración.** El runner reporta 129 pruebas porque cuenta además tres archivos de soporte; cobertura con c8, ESLint y Prettier, CI en Node 22/24 con PostgreSQL 16 y build Docker, más CodeQL semanal.
- **Interfaz propia.** Nueve páginas, tema claro/oscuro y sistema de diseño en CSS, sin framework, sin bundler y sin dependencias de CDN en runtime.

[Repositorio](https://github.com/Sokir1/libreria-magna) · [CSRF](https://github.com/Sokir1/libreria-magna/blob/main/backend/middleware/csrf.js) · [OpenAPI](https://github.com/Sokir1/libreria-magna/blob/main/docs/openapi.yaml) · [Pruebas de servicio](https://github.com/Sokir1/libreria-magna/blob/main/backend/test/unit/bookService.test.js) · [Integración PostgreSQL](https://github.com/Sokir1/libreria-magna/blob/main/backend/test/integration/books.test.js) · [ADR de pruebas](https://github.com/Sokir1/libreria-magna/blob/main/docs/adr/0006-estrategia-de-pruebas.md) · [Arquitectura](https://github.com/Sokir1/libreria-magna/blob/main/docs/ARCHITECTURE.md) · [Caso de ingeniería (EN)](https://github.com/Sokir1/libreria-magna/blob/main/docs/CASE-STUDY.md)

[![CI de Librería Magna](https://github.com/Sokir1/libreria-magna/actions/workflows/ci.yml/badge.svg)](https://github.com/Sokir1/libreria-magna/actions/workflows/ci.yml)
[![CodeQL de Librería Magna](https://github.com/Sokir1/libreria-magna/actions/workflows/codeql.yml/badge.svg)](https://github.com/Sokir1/libreria-magna/actions/workflows/codeql.yml)

### 03 · Química Andina — control de asistencia

**Java 21 · Swing + FlatLaf 3.8 · JDBC + HikariCP · MariaDB 11.4 · Flyway**

Aplicación de escritorio para un caso de control de asistencia con datos ficticios: cada trabajador marca entrada y salida, y Recursos Humanos consulta atrasos, salidas anticipadas e inasistencias. Sin ORM: interfaces DAO e implementaciones JDBC explícitas, con las reglas de negocio en la capa de servicio.

- **Reglas V1–V6 con límites exactos.** Entrada duplicada, salida sin entrada, salida duplicada y fin de semana se rechazan; una entrada después de las 09:30:00 queda `ATRASADA` y una salida antes de las 17:30:00 queda `ANTICIPADA`. A las 09:30:00 exactas la entrada es puntual; a las 17:30:00 exactas, la salida es normal. Los umbrales son fijos por definición del caso y la tabla `turno` se usa para asignación y reportes, no para reemplazarlos todavía.
- **Capas que se pueden seguir.** UI → servicios → interfaces DAO → JDBC. Los reportes de solo lectura salen de las vistas `vw_reporte_atrasos`, `vw_reporte_salidas_anticipadas` y `vw_resumen_asistencia`, más una consulta de inasistencias, a través de `RegistroDao` y con exportación CSV.
- **Contraseñas migradas sin romper el acceso.** PBKDF2-HMAC-SHA256 con 600 000 iteraciones y sal de 16 bytes; los hashes SHA-256 históricos siguen verificando y se reemplazan por PBKDF2 en el siguiente inicio de sesión exitoso.
- **Interfaz que no se congela.** El login y la marcación corren en `SwingWorker`, y los errores se traducen a diálogos en el hilo de interfaz.
- **50 casos y análisis estático.** 41 unitarios y 9 de DAO con JUnit 5 + Mockito, JaCoCo, SpotBugs y perfil de integración con H2 en modo MySQL; CI en Java 21/25 y CodeQL.

[Repositorio](https://github.com/Sokir1/quimica-andina) · [ServicioAsistencia](https://github.com/Sokir1/quimica-andina/blob/main/src/main/java/cl/quimicaandina/asistencia/servicio/ServicioAsistencia.java) · [PasswordUtil](https://github.com/Sokir1/quimica-andina/blob/main/src/main/java/cl/quimicaandina/asistencia/util/PasswordUtil.java) · [Pruebas de reglas](https://github.com/Sokir1/quimica-andina/blob/main/src/test/java/cl/quimicaandina/asistencia/servicio/ServicioAsistenciaTest.java) · [ADR de PBKDF2](https://github.com/Sokir1/quimica-andina/blob/main/docs/adr/0004-pbkdf2-para-contrasenas.md) · [Arquitectura](https://github.com/Sokir1/quimica-andina/blob/main/docs/ARCHITECTURE.md) · [Caso de ingeniería (EN)](https://github.com/Sokir1/quimica-andina/blob/main/docs/CASE-STUDY.md)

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
| **Concurrencia e integridad** | Bloqueo pesimista en orden total, transacciones que escriben stock y auditoría juntas, restricciones `UNIQUE`/`CHECK` y migraciones versionadas. | [lockById](https://github.com/Sokir1/emporio-mvp/blob/main/Backend/src/main/java/cl/emporio/repository/ProductRepository.java) · [transacción Android](https://github.com/Sokir1/comercializadora-angel-inventario-sqlite/blob/master/app/src/main/java/com/example/sqlite/DBHelper.java) · [UPDATE condicional](https://github.com/Sokir1/quimica-andina/blob/main/src/main/java/cl/quimicaandina/asistencia/dao/RegistroDaoJdbc.java) |
| **Seguridad** | CSRF, sesiones con cookie segura, hash de contraseñas con sal, autorización por rol y propiedad, límites de intentos y análisis CodeQL. | [Modelo de amenazas](https://github.com/Sokir1/emporio-mvp/blob/main/docs/SEGURIDAD.md) · [CSRF double-submit](https://github.com/Sokir1/libreria-magna/blob/main/backend/middleware/csrf.js) · [PBKDF2](https://github.com/Sokir1/quimica-andina/blob/main/src/main/java/cl/quimicaandina/asistencia/util/PasswordUtil.java) |
| **Pruebas y CI** | Suite rápida sin infraestructura, integración con la base real donde aporta valor, cobertura publicada y matriz de versiones. | [verification de Emporio](https://github.com/Sokir1/emporio-mvp/blob/main/verification/pom.xml) · [scripts de Magna](https://github.com/Sokir1/libreria-magna/blob/main/backend/package.json) · [pom de Química Andina](https://github.com/Sokir1/quimica-andina/blob/main/pom.xml) |
| **Observabilidad y operación** | Health checks, métricas de negocio, logs con `requestId`, apagado ordenado y contenedores con healthcheck. | [Actuator/Prometheus](https://github.com/Sokir1/emporio-mvp/blob/main/Backend/src/main/resources/application.properties) · [métricas de inventario](https://github.com/Sokir1/emporio-mvp/blob/main/Backend/src/main/java/cl/emporio/service/metricas/MetricasInventario.java) · [logs de Magna](https://github.com/Sokir1/libreria-magna/blob/main/backend/lib/logger.js) |

## Verificación

Cada proyecto se puede ejecutar y comprobar por separado. Estos son los comandos que uso:

| Proyecto | Comando | Qué cubre |
| --- | --- | --- |
| Emporio | `./mvnw -f verification/pom.xml verify` | 157 pruebas sobre H2 y reporte JaCoCo; la integración con MariaDB 11.4 se ejecuta aparte con Testcontainers |
| Librería Magna | `cd backend && npm ci && npm test` | 129 tests: 103 corren sin base y 26 se activan con `TEST_DATABASE_URL` apuntando a PostgreSQL 16 |
| Química Andina | `./mvnw verify` y `./mvnw verify -Pintegration` | 41 pruebas unitarias, JaCoCo y SpotBugs; el perfil `integration` agrega 9 pruebas de DAO sobre H2 (50 en total) |
| Inventario Android | `./gradlew connectedDebugAndroidTest` | 8 pruebas instrumentadas que necesitan emulador o dispositivo; el repositorio no tiene CI configurado |

## Alcance

Estos son proyectos de portafolio, no sistemas en producción. Prefiero decir qué no cubren antes de que lo descubras en una entrevista:

- **Emporio** registra ventas internas; no emite boletas ni facturas del SII, no integra balanzas ni códigos de barras y no soporta devoluciones parciales. La aplicación de escritorio es Windows.
- **Química Andina** implementa la regla del caso con umbrales fijos; feriados, turnos nocturnos, horas extra y remuneraciones quedan fuera de alcance.
- **Librería Magna** no tiene recuperación de contraseña por correo ni subida de archivos; las portadas se referencian por URL.
- **Inventario Android** funciona solo en el dispositivo, sin sincronización, y conserva credenciales de demostración que deben reemplazarse antes de usarlo con datos reales.

El detalle de cada límite y de las decisiones que lo sostienen está en [docs/PROJECTS.md](docs/PROJECTS.md).

## Stack

- **Backend:** Java 21, Spring Boot 3.5, Spring Security, JPA, JDBC, Maven, Node.js 22, Express 4.
- **Datos:** MariaDB 11.4, PostgreSQL 16, SQLite, Flyway, SQL con paginación, locks e índices.
- **Interfaz:** Thymeleaf, HTML/CSS/JavaScript sin framework, Swing + FlatLaf, Android SDK + Material Components.
- **Calidad:** JUnit 5, Mockito, Testcontainers, `node:test`, Playwright, JaCoCo, c8, SpotBugs, ESLint, Prettier, CodeQL, GitHub Actions, Docker.

## Conversemos

¿Tienes una oportunidad en desarrollo backend, full-stack o mobile? Escríbeme a **[leanderleander19@gmail.com](mailto:leanderleander19@gmail.com)** y conversemos sobre el puesto y lo que puedo aportar.

<sub><a href="docs/PROJECTS.md">Casos técnicos</a> · <a href="docs/PORTFOLIO.md">Cómo mantengo este portafolio</a> · <a href="docs/PROJECT_README_TEMPLATE.md">Plantilla de proyecto</a> · <a href="README.en.md">English version</a> · Actualizado en noviembre de 2026</sub>
