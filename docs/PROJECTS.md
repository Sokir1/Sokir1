# Proyectos: problemas, decisiones y evidencia

Esta página no repite el perfil. Explica **por qué** cada sistema está construido así, qué invariantes defiende y qué se puede comprobar sin confiar en la descripción. Todos los enlaces apuntan a la rama por defecto (`main`) de cada repositorio; el inventario Android conserva `master` porque no forma parte de la release v3.0.0. Las releases `v3.0.0` de los tres proyectos backend están publicadas en GitHub: [Emporio](https://github.com/Sokir1/emporio-mvp/releases/tag/v3.0.0), [Librería Magna](https://github.com/Sokir1/libreria-magna/releases/tag/v3.0.0) y [Química Andina](https://github.com/Sokir1/quimica-andina/releases/tag/v3.0.0).

| Proyecto | El problema difícil | Mecanismo central | Empezar por |
| --- | --- | --- | --- |
| Emporio | Vender varios lotes sin sobrevender ni bloquearse entre sí, y exponer las mismas reglas por web y API | FEFO + bloqueo pesimista en orden de id + comandos inmutables + auditoría en la misma transacción | [InventoryService](https://github.com/Sokir1/emporio-mvp/blob/main/Backend/src/main/java/cl/emporio/service/InventoryService.java) |
| Librería Magna | Sostener un producto full-stack pequeño sin ORM, framework ni build | SQL parametrizado con capas, sesión revalidada contra PostgreSQL y un pipeline de seguridad explícito | [bookService](https://github.com/Sokir1/libreria-magna/blob/main/backend/services/bookService.js) |
| Química Andina | Reglas de asistencia exactas al segundo, ahora dependientes del turno y del calendario | Servicio con tiempo inyectable, turno y feriado consultados en la base, y un `UPDATE` condicional | [ServicioAsistencia](https://github.com/Sokir1/quimica-andina/blob/main/src/main/java/cl/quimicaandina/asistencia/servicio/ServicioAsistencia.java) |
| Inventario Android | Precisión decimal y movimientos atómicos en SQLite local | Gramos enteros + transacción + restricciones `CHECK` | [DBHelper](https://github.com/Sokir1/comercializadora-angel-inventario-sqlite/blob/master/app/src/main/java/com/example/sqlite/DBHelper.java) |

---

## 1. Emporio: vender sin perder la integridad del inventario

**Contexto.** Sistema de ventas, bodega y vencimientos para el Emporio Frutos Secos y Quesos, en Ovalle. La interfaz web está hecha con Thymeleaf; una aplicación Windows con WinForms + WebView2 muestra esa misma web y administra el arranque local. La release v3.0.0 agrega una API REST versionada `/api/v1`, un stack opcional de observabilidad y un build que exige arquitectura, análisis estático y cobertura.

**El problema.** Una venta puede necesitar varios lotes del mismo producto, con vencimientos y cantidades distintas. Dos ventas simultáneas no pueden descontar las mismas existencias, y una anulación debe devolver cada tramo a su lote original sin dejar movimientos huérfanos. Además, la web y la API tienen que aplicar exactamente las mismas reglas: una segunda fachada que reimplemente validaciones termina divergiendo.

### Invariantes que el código defiende

1. **FEFO.** Los lotes vendibles de la ubicación elegida se ordenan por vencimiento ascendente —los sin vencimiento van al final—, luego por fecha de recepción e id. Un lote que vence hoy todavía se vende; uno vencido o con calidad `RETENIDO` no.
2. **Stock vendible por lote.** La cantidad disponible se calcula por lote, no como un total agregado del producto. Los lotes retenidos y vencidos se informan aparte.
3. **Bloqueo por producto, en orden total.** Toda escritura de stock bloquea la fila del producto. En una venta con varios productos, los bloqueos se adquieren en orden ascendente de id; en la anulación se vuelven a bloquear los productos ordenados. Esa disciplina elimina la espera circular clásica entre dos ventas con productos en distinto orden.
4. **Dinero y cantidades exactos.** `kg` admite tres decimales y `unidad` exige enteros. Los precios son montos enteros en pesos chilenos; una venta repartida entre lotes redondea una vez por producto, no por tramo.
5. **Auditoría en la misma transacción.** Cada entrada, traslado, ajuste, cambio de calidad, venta y anulación escribe un `Movement` con lote, tipo, delta, actor, motivo, fecha y venta asociada. No existe un cambio de stock sin su movimiento.
6. **Una sola regla, dos fachadas.** `InventoryService` recibe comandos inmutables declarados como `record` (`SellCommand`, `ReceiveLotCommand`, `CancelSaleCommand`, `TransferCommand`…). La web traduce formularios a comandos y la API recibe JSON; ninguna de las dos escribe stock por su cuenta.

### Decisiones que vale la pena mirar

- **Bloqueo pesimista explícito.** `ProductRepository.lockById` declara `@Lock(LockModeType.PESSIMISTIC_WRITE)`; el servicio construye un `TreeMap` con los productos solicitados y bloquea en ese orden. La anulación usa `distinct().sorted()` antes de reponer.
- **Paginación en SQL, no en memoria.** `InventoryQueries` usa `PageRequest` y una lista blanca de orden. El historial de movimientos se resuelve en dos fases —ids ordenados y luego filas de la página— para evitar un join pesado en cada consulta. `V2` crea los índices que sostienen FEFO y los listados; `V3` agrega los `CHECK` e índices que faltaban. Flyway es la fuente del esquema y Hibernate solo lo valida.
- **Arquitectura ejecutable.** `ArchitectureRulesTest` (ArchUnit) impide que `service`, `model` o `repository` dependan de `controller`, `web` o `api`, y que la API dependa de la capa web. Los comandos inmutables y la regla de dependencia se comprueban en el build, no solo en un diagrama.
- **API REST con contrato.** `/api/v1` expone catálogo, alertas, ventas, movimientos, token CSRF y conciliación `sum(movements) == lot.quantity` (solo `ADMIN`). Los errores se traducen a `ProblemDetail` (`application/problem+json`, RFC 7807) y springdoc publica el contrato OpenAPI en `/v3/api-docs`, con Swagger UI protegido por sesión.
- **Concurrencia medida, no supuesta.** `StressConcurrencyTest` ejecuta ventas cruzadas con 14 hilos, anulación concurrente con 12 y operaciones mixtas con 20; exige cero timeouts y stock/auditoría exactos. `ConcurrencyTest` cubre el caso base y `MariaDbFullFlowIT` repite el flujo contra MariaDB real.
- **Observabilidad opcional y versionada.** El perfil `observability` de Docker Compose levanta Prometheus y Grafana con el dashboard `emporio-inventario` versionado y datasource provisionado. Actuator publica `health` (solo `status` en público), `metrics` y `prometheus`; los dos últimos exigen `ADMIN`.
- **Calidad que rompe el build.** SpotBugs corre con `effort=Max` y `failOnError=true`, y el umbral JaCoCo falla ante una regresión de cobertura. La suite rápida incluye OWASP (`SecurityHardeningTest`) y accesibilidad (`AccessibilityWebTest`).

### Números verificados (baseline 2026-12-01; v3.0.0 publicó 232 pruebas)

| Evidencia | Resultado |
| --- | --- |
| Suite rápida de `verification` sobre H2 | **276 pruebas**, 0 fallos |
| Integración con MariaDB 11.4 real | **5 pruebas** con Testcontainers, incluida `MariaDbFullFlowIT`; no re-ejecutadas localmente (corren en CI) |
| SpotBugs (`effort=Max`) | **0 hallazgos** |
| JaCoCo | **90,87 % de líneas** (1.682/1.851) y **88,37 % de instrucciones** (11.229/12.707) |
| Estrés de concurrencia | 14–20 hilos sin timeouts ni sobreventa |
| Documentación de release | ADR 0007–0010, `docs/RUNBOOK-INCIDENTES.md`, `README.en.md` y `docs/CASE-STUDY.md` |

### Evidencia

- [InventoryService.java](https://github.com/Sokir1/emporio-mvp/blob/main/Backend/src/main/java/cl/emporio/service/InventoryService.java): FEFO, bloqueo ordenado, anulación, validaciones y auditoría.
- [ProductRepository.java](https://github.com/Sokir1/emporio-mvp/blob/main/Backend/src/main/java/cl/emporio/repository/ProductRepository.java): `lockById` y consultas paginadas del catálogo.
- [ApiInventoryController.java](https://github.com/Sokir1/emporio-mvp/blob/main/Backend/src/main/java/cl/emporio/api/ApiInventoryController.java) y [ApiExceptionHandler.java](https://github.com/Sokir1/emporio-mvp/blob/main/Backend/src/main/java/cl/emporio/api/ApiExceptionHandler.java): API versionada y errores RFC 7807.
- [FefoAllocationTest.java](https://github.com/Sokir1/emporio-mvp/blob/main/verification/src/test/java/cl/emporio/FefoAllocationTest.java), [ConcurrencyTest.java](https://github.com/Sokir1/emporio-mvp/blob/main/verification/src/test/java/cl/emporio/ConcurrencyTest.java) y [StressConcurrencyTest.java](https://github.com/Sokir1/emporio-mvp/blob/main/verification/src/test/java/cl/emporio/StressConcurrencyTest.java).
- [ArchitectureRulesTest.java](https://github.com/Sokir1/emporio-mvp/blob/main/verification/src/test/java/cl/emporio/ArchitectureRulesTest.java), [SecurityHardeningTest.java](https://github.com/Sokir1/emporio-mvp/blob/main/verification/src/test/java/cl/emporio/web/SecurityHardeningTest.java) y [AccessibilityWebTest.java](https://github.com/Sokir1/emporio-mvp/blob/main/verification/src/test/java/cl/emporio/web/AccessibilityWebTest.java).
- [Migración V1](https://github.com/Sokir1/emporio-mvp/blob/main/Backend/src/main/resources/db/migration/V1__inventario.sql), [V2](https://github.com/Sokir1/emporio-mvp/blob/main/Backend/src/main/resources/db/migration/V2__indices_y_paginacion.sql) y [V3](https://github.com/Sokir1/emporio-mvp/blob/main/Backend/src/main/resources/db/migration/V3__constraints_y_indices.sql).
- [ADR 0002: JPA con bloqueo pesimista](https://github.com/Sokir1/emporio-mvp/blob/main/docs/adr/0002-jpa-con-bloqueo-pesimista.md), [ADR 0003: FEFO y stock por lote](https://github.com/Sokir1/emporio-mvp/blob/main/docs/adr/0003-fefo-y-stock-por-lote.md) y el resto de los [ADR 0001–0010](https://github.com/Sokir1/emporio-mvp/tree/main/docs/adr).
- [Modelo de amenazas](https://github.com/Sokir1/emporio-mvp/blob/main/docs/SEGURIDAD.md), [observabilidad](https://github.com/Sokir1/emporio-mvp/blob/main/docs/OBSERVABILIDAD.md), [concurrencia y benchmark](https://github.com/Sokir1/emporio-mvp/blob/main/docs/CONCURRENCIA-Y-BENCHMARK.md), [runbook de incidentes](https://github.com/Sokir1/emporio-mvp/blob/main/docs/RUNBOOK-INCIDENTES.md) y [caso de ingeniería completo (EN)](https://github.com/Sokir1/emporio-mvp/blob/main/docs/CASE-STUDY.md).
- [Dashboard de Grafana](https://github.com/Sokir1/emporio-mvp/blob/main/docker/observability/grafana/dashboards/emporio-inventario.json) y [README en inglés](https://github.com/Sokir1/emporio-mvp/blob/main/README.en.md).

### Límites y deuda visible

- Las ventas son registros internos: no emiten boletas ni facturas del SII, no integran balanzas, códigos de barras ni órdenes de compra, y no aceptan devoluciones parciales.
- La API `/api/v1` cubre consulta, venta y conciliación; la administración de catálogo, bodega y usuarios sigue en la web.
- La observabilidad es opcional: sin el perfil `observability` no hay tablero. Las alertas son de pantalla (reposición y vencimiento), sin notificaciones externas ni Alertmanager.
- Una instalación atiende un negocio; las ubicaciones son lugares de bodega, no sucursales. Los roles disponibles son `ADMIN` y `VENTAS`.
- La aplicación de escritorio es Windows: depende del paquete local, de Java y de WebView2 Runtime. La web puede ejecutarse en otro sistema operativo.

**Siguiente paso concreto.** Exponer la administración del catálogo en `/api/v1` y llevar las alertas a Prometheus Alertmanager, con un umbral de latencia y error en el dashboard.

---

## 2. Librería Magna: un full-stack pequeño con decisiones explícitas

**Contexto.** Biblioteca personal con catálogo, progreso de lectura, valoraciones, panel de administración y acceso opcional con Google. El frontend son nueve páginas HTML, dos hojas de estilo y JavaScript sin framework ni bundler. El backend es Express 4 sobre PostgreSQL 16.

**El problema.** Sostener un producto real sin las abstracciones que suelen esconder las decisiones: sin ORM, sin framework de frontend, sin bundler y con `node:test` como único runner. La restricción es deliberada: deja visibles el SQL, el pipeline de seguridad y los límites.

### SQL directo con reglas de capa

La dirección de dependencia es `routes → controllers → services → config/db.js`. Los controladores no escriben SQL y los servicios no conocen `req`/`res`. Cada consulta usa parámetros `$n`; el orden se resuelve con una lista blanca y la búsqueda escapa `\`, `%` y `_` antes de usar `ILIKE ... ESCAPE`.

La propiedad se resuelve en la misma sentencia que trae la fila:

```sql
WHERE b.id = $1 AND ($2::boolean OR b.user_id = $3::integer)
```

Si no hay fila, la respuesta es **404**, no 403. Es una decisión de divulgación de información: un usuario no puede sondear la existencia de libros ajenos. La misma forma aparece en `UPDATE` y `DELETE`.

### Seguridad como orden de middlewares

`backend/app.js` es el composition root y el orden importa:

1. Helmet con CSP estricta (`'self'`, sin CDN), compresión y `cookie-parser`.
2. `pino-http` asigna `req.id` y el header `X-Request-Id`.
3. Swagger UI antes del límite global, para que la documentación no consuma la cuota de la API.
4. Límite global de 300 peticiones por IP cada 15 minutos y body parsers de 100 KB.
5. Sesión en PostgreSQL (`connect-pg-simple`) y Passport.
6. Emisor de token CSRF y guard para métodos mutantes.
7. Estáticos con ETag, rutas de API, páginas HTML y manejador central de errores.

El CSRF es double-submit: `GET /api/csrf-token` devuelve `{ csrfToken }` y deja la cookie `lm.csrf`; cada `POST`, `PUT`, `PATCH` y `DELETE` debe repetir el token en `x-csrf-token`. El secreto se deriva del secreto de sesión con SHA-256, y el emisor se recupera si la cookie quedó firmada con un secreto anterior. El cliente centraliza el fetch y el reintento en `frontend/js/api.js`; Swagger UI repite el mismo interceptor.

La v3.0.0 agrega tres defensas que antes eran deuda: el id de sesión se **regenera** en login, registro y callback de Google; el rol y la existencia de la cuenta se **revalidan contra PostgreSQL** en cada petición protegida; y los accesos, cambios de rol y bajas quedan en `audit_logs` a través de `auditService`.

### Administración: paginación, estadísticas y datos

El panel de administración pagina en SQL con `scope=all` (solo `ADMIN`), expone estadísticas de lectura en `/api/books/stats` y permite exportar el catálogo a CSV/JSON e importarlo de forma masiva. La exportación neutraliza las celdas que empiezan con `=`, `+`, `-` o `@` para que la planilla no las ejecute como fórmula; la importación valida todo el lote, escribe dentro de una transacción y revierte el conjunto si una fila falla.

### Un contrato OpenAPI que se ejecuta

`docs/openapi.yaml` es OpenAPI **3.1.0** con **38 operaciones**. `routes/docsRoutes.js` lo lee una vez al arrancar y **rechaza el arranque** si el documento no es 3.1. Swagger UI queda en `/api/docs` y el JSON crudo en `/api/docs.json`; su interceptor pide el token CSRF para las operaciones mutantes. `openapiContract.test.js` verifica que el documento y las rutas implementadas sigan coincidiendo.

### Observabilidad

- `GET /api/health` es el liveness barato (no toca la base).
- `GET /api/ready` ejecuta `SELECT 1` y responde `200` o `503`.
- `GET /api/metrics` expone contadores e histogramas en formato Prometheus, protegido por sesión `ADMIN` o por `METRICS_TOKEN` (`401` sin credenciales, `403` sin rol suficiente).

### Pruebas: 385 casos (323 + 62) y 11 E2E declaradas

| Capa | Ubicación | Casos | Base de datos |
| --- | --- | ---: | --- |
| Unitaria y HTTP | `backend/test/unit/`, `backend/test/http.test.js` | 323 | Ninguna; pool falso o Express en proceso |
| Integración | `backend/test/integration/` | 62 | PostgreSQL 16 real |
| Navegador | `backend/test/e2e/` | 11 | `pg-mem` en memoria + Edge headless |

`npm test` reporta **385 tests: 323 passing y 62 skipped** cuando no hay `TEST_DATABASE_URL`; con PostgreSQL 16 real corren los 385. La suite E2E declara **11 pruebas** con Edge headless (no ejecutadas en la corrida local del 2026-12-01). La cobertura de la corrida sin base es **95,04 % de líneas** y **87,56 % de ramas**, con umbrales que bloquean el CI; `npm run lint` termina con **0 errores** y `tools/verificar-enlaces.mjs` valida **100/100 enlaces** en 24 archivos.

### Evidencia

- [app.js](https://github.com/Sokir1/libreria-magna/blob/main/backend/app.js), [csrf.js](https://github.com/Sokir1/libreria-magna/blob/main/backend/middleware/csrf.js) y [auditService.js](https://github.com/Sokir1/libreria-magna/blob/main/backend/services/auditService.js).
- [bookService.js](https://github.com/Sokir1/libreria-magna/blob/main/backend/services/bookService.js) y [sql.js](https://github.com/Sokir1/libreria-magna/blob/main/backend/services/sql.js).
- [openapi.yaml](https://github.com/Sokir1/libreria-magna/blob/main/docs/openapi.yaml), [openapiContract.test.js](https://github.com/Sokir1/libreria-magna/blob/main/backend/test/unit/openapiContract.test.js) y [docs/API.md](https://github.com/Sokir1/libreria-magna/blob/main/docs/API.md).
- [schemaSync.test.js](https://github.com/Sokir1/libreria-magna/blob/main/backend/test/unit/schemaSync.test.js), [pruebas unitarias](https://github.com/Sokir1/libreria-magna/tree/main/backend/test/unit) y [pruebas de integración](https://github.com/Sokir1/libreria-magna/tree/main/backend/test/integration).
- [E2E de navegador](https://github.com/Sokir1/libreria-magna/blob/main/backend/test/e2e/app.e2e.test.js) y [docs/E2E.md](https://github.com/Sokir1/libreria-magna/blob/main/docs/E2E.md).
- [ADR 0002: PostgreSQL con SQL directo](https://github.com/Sokir1/libreria-magna/blob/main/docs/adr/0002-postgresql-con-sql-directo.md), [ADR 0007: regeneración de sesión y rol](https://github.com/Sokir1/libreria-magna/blob/main/docs/adr/0007-regeneracion-sesion-y-revalidacion-rol.md), [ADR 0009: admin, export e import](https://github.com/Sokir1/libreria-magna/blob/main/docs/adr/0009-paginacion-admin-export-import-transaccional.md) y [ADR 0010: observabilidad y E2E](https://github.com/Sokir1/libreria-magna/blob/main/docs/adr/0010-observabilidad-prometheus-y-pruebas-e2e.md).
- [Runbook de operación](https://github.com/Sokir1/libreria-magna/blob/main/docs/RUNBOOK-OPERACION.md) y [caso de ingeniería completo (EN)](https://github.com/Sokir1/libreria-magna/blob/main/docs/CASE-STUDY.md).

### Límites y deuda visible

- **La auditoría es best effort:** los eventos se guardan junto a la operación de negocio, pero sin transacción compartida; nunca bloquean la respuesta.
- **Las métricas y los límites de peticiones viven en memoria** del proceso: con varias réplicas, Prometheus debe raspar cada una y los contadores no se comparten.
- No hay recuperación de contraseña por correo, subida de archivos ni cola de trabajos. Las portadas se referencian por URL.
- `getBooks` ejecuta `COUNT(*)` y la consulta de página por separado; bajo escrituras concurrentes el total puede no coincidir con la página. Se aceptó por el modelo de dos tablas y operaciones atómicas.
- Quedan 14 avisos heredados de ESLint (`no-console` en el seed y `require-atomic-updates`); no son errores y no bloquean el CI.

**Siguiente paso concreto.** Llevar la auditoría a una transacción junto con la operación de negocio y ampliar la recuperación de cuenta sin correo saliente.

---

## 3. Química Andina: reglas de asistencia exactas

**Contexto.** Aplicación de escritorio para un caso de control de asistencia con datos ficticios: el personal marca entrada y salida, y Recursos Humanos consulta atrasos, salidas anticipadas e inasistencias. Java 21, Swing con FlatLaf, JDBC con HikariCP, MariaDB 11.4 y Flyway.

**El problema.** Las reglas del caso son pequeñas pero exactas: importan el orden de las validaciones y los límites al segundo. La v3.0.0 suma dos dimensiones que antes eran fijas: cada trabajador puede tener un turno distinto y el calendario de feriados debe rechazar marcaciones. Además, la interfaz no puede congelarse mientras se consulta la base.

### Las reglas, en orden

| Momento | Orden | Regla | Efecto |
| --- | --- | --- | --- |
| Entrada | 1 | V4: sábado o domingo | Rechaza antes de tocar el DAO |
| Entrada | 2 | Calendario: feriado en `feriado` | Rechaza |
| Entrada | 3 | V1: ya existe registro del día | Rechaza |
| Entrada | 4 | V5: hora posterior al inicio del turno | Inserta como `ATRASADA`; exactamente a la hora es `PUNTUAL` |
| Salida | 1 | V4: fin de semana | Rechaza |
| Salida | 2 | Calendario: feriado | Rechaza |
| Salida | 3 | V2: no hay entrada | Rechaza |
| Salida | 4 | V3: ya hay salida | Rechaza |
| Salida | 5 | Salida no posterior a la entrada | Rechaza |
| Salida | 6 | V6: hora anterior al fin del turno | Actualiza como `ANTICIPADA`; exactamente a la hora es `NORMAL` |

V5/V6 leen `turno.hora_entrada` y `turno.hora_salida` del turno asignado; si el trabajador no tiene turno, se conservan los umbrales históricos de 09:30:00 y 17:30:00. Los feriados viven en la tabla `feriado` y la migración `V5__feriados.sql` incluye 16 fechas demo de 2026. El servicio recibe un `LocalDateTime` explícito en las sobrecargas de prueba y trunca a segundos, así que los límites se prueban sin depender del reloj.

### Concurrencia sin administrador de transacciones

La salida actualiza una fila existente. Un `SELECT` seguido de `UPDATE` podría pisar una segunda marcación; el DAO lo resuelve con una sola sentencia condicional:

```sql
UPDATE registro_asistencia SET hora_salida = ?, estado_salida = ?
WHERE id_empleado = ? AND fecha = ? AND hora_salida IS NULL AND hora_entrada < ?
```

Si `executeUpdate()` devuelve 0, se lanza una excepción de negocio. La base refuerza con `UNIQUE (id_empleado, fecha)` y `CHECK (hora_salida IS NULL OR hora_salida > hora_entrada)`. Es suficiente para operaciones de una sola sentencia; no reemplaza una transacción para trabajo multi-tabla, y así está documentado.

### Capas, reportes, auditoría y bloqueo

- La UI conoce servicios y modelos; los servicios conocen interfaces DAO; las implementaciones JDBC conocen SQL y MariaDB. `ArchitectureRulesTest` fija esa dirección y falla si aparece una dependencia inversa.
- Los reportes salen de las vistas `vw_reporte_atrasos`, `vw_reporte_salidas_anticipadas` y `vw_resumen_asistencia`, más una consulta de inasistencias, a través de **métodos tipados** de `ServicioReportes` que aceptan un rango opcional de fechas. `VistaAdmin` ya no ejecuta SQL de reportes.
- `ServicioAuditoria` registra accesos y altas, modificaciones o desactivaciones de personas en `auditoria_evento` (migración `V6__auditoria_eventos.sql`).
- `ControlIntentosLogin` bloquea temporalmente el correo después de cinco intentos fallidos (quince minutos) y el login devuelve un mensaje genérico ante cualquier fallo.
- `PasswordUtil` usa PBKDF2WithHmacSHA256 con 600 000 iteraciones, sal de 16 bytes y hash de 32 bytes. Los hashes SHA-256 históricos se verifican y, en el siguiente login exitoso, `ServicioUsuarios` los reemplaza por PBKDF2.
- El login y la marcación corren en un `SwingWorker` a través de `TareasUI`; los errores se muestran como diálogos en el hilo de interfaz. Los paneles y el contrato asincrónico se prueban en modo headless (`-Djava.awt.headless=true`).

### Pruebas: 192 rápidas (222 con `-Pintegration`)

| Perfil | Qué ejecuta | Total |
| --- | --- | ---: |
| `./mvnw clean verify` | Servicios, contraseñas, reportes, auditoría, DAO sobre H2, componentes Swing headless, migraciones y arquitectura | **192** |
| `./mvnw clean verify -Pintegration` | Las 192 anteriores + 23 DAO H2 + 7 `MariaDbAsistenciaIT` con MariaDB 11.4 real (Testcontainers, Flyway `V1`–`V6`) | no ejecutado localmente (corre en CI) |

`MariaDbAsistenciaIT` aplica las migraciones `V1`–`V6` en un contenedor `mariadb:11.4` y valida los DAO JDBC, la migración de contraseñas a PBKDF2 y las restricciones reales. Sin Docker se omite. `PasswordSecurityTest` fija el contrato PBKDF2 y `ArchitectureRulesTest` las reglas de capa; JaCoCo y SpotBugs se ejecutan en `verify`.

### Evidencia

- [ServicioAsistencia.java](https://github.com/Sokir1/quimica-andina/blob/main/src/main/java/cl/quimicaandina/asistencia/servicio/ServicioAsistencia.java) y [ServicioUsuarios.java](https://github.com/Sokir1/quimica-andina/blob/main/src/main/java/cl/quimicaandina/asistencia/servicio/ServicioUsuarios.java).
- [ServicioReportes.java](https://github.com/Sokir1/quimica-andina/blob/main/src/main/java/cl/quimicaandina/asistencia/servicio/ServicioReportes.java), [ServicioAuditoria.java](https://github.com/Sokir1/quimica-andina/blob/main/src/main/java/cl/quimicaandina/asistencia/servicio/ServicioAuditoria.java) y [ControlIntentosLogin.java](https://github.com/Sokir1/quimica-andina/blob/main/src/main/java/cl/quimicaandina/asistencia/servicio/ControlIntentosLogin.java).
- [RegistroDaoJdbc.java](https://github.com/Sokir1/quimica-andina/blob/main/src/main/java/cl/quimicaandina/asistencia/dao/RegistroDaoJdbc.java), [TareasUI.java](https://github.com/Sokir1/quimica-andina/blob/main/src/main/java/cl/quimicaandina/asistencia/ui/TareasUI.java) y [PasswordUtil.java](https://github.com/Sokir1/quimica-andina/blob/main/src/main/java/cl/quimicaandina/asistencia/util/PasswordUtil.java).
- [ServicioAsistenciaTest.java](https://github.com/Sokir1/quimica-andina/blob/main/src/test/java/cl/quimicaandina/asistencia/servicio/ServicioAsistenciaTest.java), [ArchitectureRulesTest.java](https://github.com/Sokir1/quimica-andina/blob/main/src/test/java/cl/quimicaandina/asistencia/ArchitectureRulesTest.java), [PasswordSecurityTest.java](https://github.com/Sokir1/quimica-andina/blob/main/src/test/java/cl/quimicaandina/asistencia/util/PasswordSecurityTest.java) y [MariaDbAsistenciaIT.java](https://github.com/Sokir1/quimica-andina/blob/main/src/test/java/cl/quimicaandina/asistencia/dao/MariaDbAsistenciaIT.java).
- [Migraciones V1–V6](https://github.com/Sokir1/quimica-andina/tree/main/database/migrations), incluida [V5__feriados.sql](https://github.com/Sokir1/quimica-andina/blob/main/database/migrations/V5__feriados.sql) y [V6__auditoria_eventos.sql](https://github.com/Sokir1/quimica-andina/blob/main/database/migrations/V6__auditoria_eventos.sql).
- [ADR 0006: reglas por turno y feriados](https://github.com/Sokir1/quimica-andina/blob/main/docs/adr/0006-reglas-por-turno-y-calendario-feriados.md), [ADR 0007: reportes y auditoría](https://github.com/Sokir1/quimica-andina/blob/main/docs/adr/0007-servicio-reportes-tipado-y-auditoria.md), [ADR 0008: SwingWorker](https://github.com/Sokir1/quimica-andina/blob/main/docs/adr/0008-swingworker-fuera-del-edt.md) y [ADR 0009: Testcontainers](https://github.com/Sokir1/quimica-andina/blob/main/docs/adr/0009-pruebas-integracion-mariadb-testcontainers.md).
- [Runbook de operación](https://github.com/Sokir1/quimica-andina/blob/main/docs/RUNBOOK-OPERACION.md), [guía de pruebas](https://github.com/Sokir1/quimica-andina/blob/main/docs/PRUEBAS.md), [caso de ingeniería completo (EN)](https://github.com/Sokir1/quimica-andina/blob/main/docs/CASE-STUDY.md) y [README en inglés](https://github.com/Sokir1/quimica-andina/blob/main/README.en.md).

### Límites y deuda visible

- Las reglas ya respetan turnos y feriados, pero **vacaciones, ausencias justificadas y turnos nocturnos** requieren reglas y datos que el caso no define; nómina, remuneraciones y biometría siguen fuera de alcance.
- La suite rápida de DAO corre sobre H2 en modo MySQL; la integración con MariaDB real requiere Docker y no forma parte del ciclo corto.
- Las pruebas de interfaz son de componentes y de contrato asincrónico en modo headless; no automatizan una ventana Swing completa.
- La autenticación es local (correo y contraseña); no hay SSO, MFA ni recuperación de contraseña por correo.
- No hay un administrador de transacciones para operaciones multi-tabla; la concurrencia crítica se resuelve con `UPDATE` condicional y restricciones de la base.

**Siguiente paso concreto.** Modelar vacaciones y ausencias justificadas como reglas explícitas y agregar una transacción cuando aparezcan operaciones que toquen más de una tabla.

---

## 4. Inventario Android: precisión y atomicidad en el dispositivo

**Contexto.** Aplicación Android para la bodega de Comercializadora Ángel: productos, categorías, proveedores, usuarios y movimientos de entrada y salida. Todo vive en SQLite, sin backend ni sincronización.

**El problema.** La bodega trabaja en kilogramos con tres decimales, pero persistir esos valores como coma flotante acumula errores. Además, un movimiento debe actualizar el stock y dejar historial, o no debe ocurrir.

### Invariantes

1. **Gramos enteros.** `stock_actual`, `stock_minimo` y `cantidad` son `INTEGER` en gramos. La interfaz convierte kilogramos y la migración v6 usa `CAST(round(stock * 1000) AS INTEGER)` para los saldos heredados.
2. **SKU único sin distinguir mayúsculas.** `sku_codigo TEXT NOT NULL COLLATE NOCASE UNIQUE CHECK(length(trim(sku_codigo)) > 0)`: `abc` y `ABC` son el mismo código y no se aceptan vacíos.
3. **Nunca stock negativo.** El esquema lo refuerza con `CHECK(typeof(stock_actual)='integer' AND stock_actual>=0)`; la actualización usa `stock_actual + ?` con `BETWEEN 0 AND 1000000000000` y `activo = 1` en el `WHERE`. Una salida mayor al saldo no modifica nada.
4. **Movimiento y stock en una transacción.** `DBHelper.registrarMovimiento` abre la transacción, actualiza el saldo, inserta `MOVIMIENTO` y confirma solo si ambas operaciones terminan bien.
5. **Bajas lógicas.** Deshabilitar un producto pone `activo = 0`; no se borra la fila. El catálogo solo lista activos y el historial de movimientos se conserva.
6. **Proveedor solo en entradas.** El esquema lo impone con `CHECK (tipo = 'ENTRADA' OR id_proveedor IS NULL)`.

### Evidencia

- [DBHelper.java](https://github.com/Sokir1/comercializadora-angel-inventario-sqlite/blob/master/app/src/main/java/com/example/sqlite/DBHelper.java): esquema, transacciones y migración v6.
- [docs/esquema.sql](https://github.com/Sokir1/comercializadora-angel-inventario-sqlite/blob/master/docs/esquema.sql): referencia del esquema.
- [InventarioDatabaseTest.java](https://github.com/Sokir1/comercializadora-angel-inventario-sqlite/blob/master/app/src/androidTest/java/com/example/sqlite/InventarioDatabaseTest.java): ocho pruebas instrumentadas sobre bases temporales.
- [SessionManager.java](https://github.com/Sokir1/comercializadora-angel-inventario-sqlite/blob/master/app/src/main/java/com/example/sqlite/SessionManager.java): sesión en `SharedPreferences` y revalidación del usuario activo.
- [README del proyecto](https://github.com/Sokir1/comercializadora-angel-inventario-sqlite/blob/master/README.md): instalación, credenciales demo y alcance.

### Límites y deuda visible

- La autenticación local usa un hash propio basado en SHA-256, sin sal ni coste configurable.
- La cuenta de demostración `admin` / `admin123` está fija en el código y debe reemplazarse antes de usar datos reales.
- Las operaciones SQLite se ejecutan desde las Activities, en el hilo principal; separar repositorios y mover el acceso a datos fuera del hilo es la mejora pendiente.
- No hay sincronización con Emporio ni respaldo automático.
- La rama por defecto es `master` y el último commit es `7699552`; el repositorio no forma parte de la release v3. No hay workflow de CI ni CodeQL configurados, ni ADR ni `docs/ARCHITECTURE.md`; las 8 pruebas instrumentadas requieren emulador o dispositivo.

**Siguiente paso concreto.** Migrar a una función de hash específica para contraseñas, extraer un repositorio y ejecutar SQLite fuera del hilo principal, con una prueba de respaldo/restauración.

---

## Cómo verifico

No pido que confíes en los números: los comandos están en cada repositorio.

```bash
# Emporio: suite rápida (H2) + JaCoCo
./mvnw -f verification/pom.xml clean verify

# Emporio: integración con MariaDB 11.4 (requiere Docker)
./mvnw -f verification/pom.xml verify -Dgroups=mariadb-it -DexcludedGroups=

# Librería Magna: unitarias + HTTP
cd backend && npm ci && npm test

# Librería Magna: integración con PostgreSQL 16
export TEST_DATABASE_URL='postgres://postgres:test@127.0.0.1:55433/libreria_it'
npm run test:integration

# Librería Magna: E2E de navegador con Edge headless
npm run test:e2e

# Química Andina: 192 rápidas; -Pintegration suma 23 DAO H2 + 7 MariaDB (222)
./mvnw clean verify
./mvnw clean verify -Pintegration

# Inventario Android: 8 pruebas instrumentadas (requieren emulador o dispositivo)
# La rama master no tiene workflow de CI configurado.
./gradlew connectedDebugAndroidTest
```

Los conteos que aparecen en el perfil salen de estas suites y están fechados en [VERIFICACION.md](VERIFICACION.md) (2026-12-01): **276** en Emporio, **385** en Magna (323 ejecutadas + 62 omitidas; 11 E2E declaradas), **192** en Química Andina (222 con `-Pintegration`), y **8 instrumentadas** en Android, que sigue en su rama `master` sin CI. Cuando un número cambie, el comando sigue siendo la fuente de verdad.

[Volver al perfil](../README.md) · [Versión en inglés del perfil](../README.en.md)
