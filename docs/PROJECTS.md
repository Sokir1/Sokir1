# Proyectos: problemas, decisiones y evidencia

Esta página no repite el perfil. Explica **por qué** cada sistema está construido así, qué invariantes defiende y qué se puede comprobar sin confiar en la descripción. Todos los enlaces apuntan a archivos de la rama por defecto de cada repositorio, salvo los casos de ingeniería de los tres proyectos backend, que se publican con la release v3 y quedarán en `main` al integrarse.

| Proyecto | El problema difícil | Mecanismo central | Empezar por |
| --- | --- | --- | --- |
| Emporio | Vender varios lotes sin sobrevender ni bloquearse entre sí | FEFO + bloqueo pesimista en orden de id + auditoría en la misma transacción | [InventoryService](https://github.com/Sokir1/emporio-mvp/blob/main/Backend/src/main/java/cl/emporio/service/InventoryService.java) |
| Librería Magna | Sostener un producto full-stack pequeño sin ORM, framework ni build | SQL parametrizado con capas y un pipeline de seguridad explícito | [bookService](https://github.com/Sokir1/libreria-magna/blob/main/backend/services/bookService.js) |
| Química Andina | Reglas de asistencia exactas al segundo sobre Swing y JDBC | Servicio con tiempo inyectable + un `UPDATE` condicional | [ServicioAsistencia](https://github.com/Sokir1/quimica-andina/blob/main/src/main/java/cl/quimicaandina/asistencia/servicio/ServicioAsistencia.java) |
| Inventario Android | Precisión decimal y movimientos atómicos en SQLite local | Gramos enteros + transacción + restricciones `CHECK` | [DBHelper](https://github.com/Sokir1/comercializadora-angel-inventario-sqlite/blob/master/app/src/main/java/com/example/sqlite/DBHelper.java) |

---

## 1. Emporio: vender sin perder la integridad del inventario

**Contexto.** Sistema de ventas, bodega y vencimientos para el Emporio Frutos Secos y Quesos, en Ovalle. La interfaz web está hecha con Thymeleaf; una aplicación Windows con WinForms + WebView2 muestra esa misma web y administra el arranque local. No hay una API REST separada ni una segunda interfaz que mantener.

**El problema.** Una venta puede necesitar varios lotes del mismo producto, con vencimientos y cantidades distintas. Dos ventas simultáneas no pueden descontar las mismas existencias, y una anulación debe devolver cada tramo a su lote original sin dejar movimientos huérfanos.

### Invariantes que el código defiende

1. **FEFO.** Los lotes vendibles de la ubicación elegida se ordenan por vencimiento ascendente —los sin vencimiento van al final—, luego por fecha de recepción e id. Un lote que vence hoy todavía se vende; uno vencido o con calidad `RETENIDO` no.
2. **Stock vendible por lote.** La cantidad disponible se calcula por lote, no como un total agregado del producto. Los lotes retenidos y vencidos se informan aparte.
3. **Bloqueo por producto, en orden total.** Toda escritura de stock bloquea la fila del producto. En una venta con varios productos, los bloqueos se adquieren en orden ascendente de id; en la anulación se vuelven a bloquear los productos ordenados. Esa disciplina elimina la espera circular clásica entre dos ventas con productos en distinto orden.
4. **Dinero y cantidades exactos.** `kg` admite tres decimales y `unidad` exige enteros. Los precios son montos enteros en pesos chilenos; una venta repartida entre lotes redondea una vez por producto, no por tramo.
5. **Auditoría en la misma transacción.** Cada entrada, traslado, ajuste, cambio de calidad, venta y anulación escribe un `Movement` con lote, tipo, delta, actor, motivo, fecha y venta asociada. No existe un cambio de stock sin su movimiento.

### Decisiones que vale la pena mirar

- **Bloqueo pesimista explícito.** `ProductRepository.lockById` declara `@Lock(LockModeType.PESSIMISTIC_WRITE)`; el servicio construye un `TreeMap` con los productos solicitados y bloquea en ese orden. La anulación usa `distinct().sorted()` antes de reponer.
- **Paginación en SQL, no en memoria.** `InventoryQueries` usa `PageRequest` y una lista blanca de orden. El historial de movimientos se resuelve en dos fases —ids ordenados y luego filas de la página— para evitar un join pesado en cada consulta. La migración `V2` crea los índices que sostienen FEFO y los listados.
- **Verificación sobre el código que se publica.** El módulo `verification/` compila las fuentes reales de `Backend/src/main/java` y carga las vistas de `Frontend`; no prueba una copia. Corre sobre H2 en la suite rápida y contra un contenedor `mariadb:11.4` en `MariaDbSmokeIT`.
- **Seguridad proporcionada al despliegue.** Formularios con CSRF, `changeSessionId`, cookie de sesión `HttpOnly` + `SameSite=Lax`, límite de intentos por usuario/IP, token de venta de un solo uso contra el doble submit y un log de auditoría para login, bloqueo y cambios de clave. Una prueba por reflexión enumera cada `@RequestMapping` y falla si alguna ruta no declara su rol. Actuator expone `health`, `metrics` y `prometheus`; los dos últimos exigen ADMIN y permiten HTTP Basic para el scraper.

### Evidencia

- [InventoryService.java](https://github.com/Sokir1/emporio-mvp/blob/main/Backend/src/main/java/cl/emporio/service/InventoryService.java): FEFO, bloqueo ordenado, anulación, validaciones y auditoría.
- [ProductRepository.java](https://github.com/Sokir1/emporio-mvp/blob/main/Backend/src/main/java/cl/emporio/repository/ProductRepository.java): `lockById` y consultas paginadas del catálogo.
- [FefoAllocationTest.java](https://github.com/Sokir1/emporio-mvp/blob/main/verification/src/test/java/cl/emporio/FefoAllocationTest.java), [ConcurrencyTest.java](https://github.com/Sokir1/emporio-mvp/blob/main/verification/src/test/java/cl/emporio/ConcurrencyTest.java) y [AutorizacionTest.java](https://github.com/Sokir1/emporio-mvp/blob/main/verification/src/test/java/cl/emporio/web/AutorizacionTest.java).
- [Migración V1](https://github.com/Sokir1/emporio-mvp/blob/main/Backend/src/main/resources/db/migration/V1__inventario.sql) y [V2](https://github.com/Sokir1/emporio-mvp/blob/main/Backend/src/main/resources/db/migration/V2__indices_y_paginacion.sql).
- [ADR 0002: JPA con bloqueo pesimista](https://github.com/Sokir1/emporio-mvp/blob/main/docs/adr/0002-jpa-con-bloqueo-pesimista.md) y [ADR 0003: FEFO y stock por lote](https://github.com/Sokir1/emporio-mvp/blob/main/docs/adr/0003-fefo-y-stock-por-lote.md).
- [Modelo de amenazas](https://github.com/Sokir1/emporio-mvp/blob/main/docs/SEGURIDAD.md) y [caso de ingeniería completo (EN)](https://github.com/Sokir1/emporio-mvp/blob/main/docs/CASE-STUDY.md).

### Límites y deuda visible

- Las ventas son registros internos: no emiten boletas ni facturas del SII, no integran balanzas, códigos de barras ni órdenes de compra, y no aceptan devoluciones parciales.
- No todas las listas están paginadas: catálogo, movimientos y bodega sí; la pantalla de ventas muestra las últimas 100 y el historial de producto se corta en 100.
- El límite de intentos vive en memoria del proceso; se pierde al reiniciar y no se comparte entre instancias. No hay MFA ni recuperación de contraseña por correo.
- Hay contadores de negocio en Actuator/Prometheus, pero no un tablero de Grafana ni alertas configuradas. La cobertura se reporta (87,5 % de líneas en la última corrida documentada) y no bloquea el build.

**Siguiente paso concreto.** Llevar las métricas a un tablero con alertas, definir un umbral de cobertura y documentar el contrato si el sistema necesita exponer una API para terceros.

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

1. Helmet con CSP, compresión y `cookie-parser`.
2. `pino-http` asigna `req.id` y el header `X-Request-Id`.
3. Swagger UI antes del límite global, para que la documentación no consuma la cuota de la API.
4. Límite global de 300 peticiones por IP cada 15 minutos y body parsers de 100 KB.
5. Sesión en PostgreSQL (`connect-pg-simple`) y Passport.
6. Emisor de token CSRF y guard para métodos mutantes.
7. Estáticos con ETag, rutas de API, páginas HTML y manejador central de errores.

El CSRF es double-submit: `GET /api/csrf-token` devuelve `{ csrfToken }` y deja la cookie `lm.csrf`; cada `POST`, `PUT`, `PATCH` y `DELETE` debe repetir el token en `x-csrf-token`. El secreto se deriva del secreto de sesión con SHA-256, y el emisor se recupera si la cookie quedó firmada con un secreto anterior. El cliente centraliza el fetch y el reintento en `frontend/js/api.js`; Swagger UI repite el mismo interceptor.

### Un contrato OpenAPI que se ejecuta

`docs/openapi.yaml` es OpenAPI **3.1.0** con **22 operaciones en 19 rutas**. `routes/docsRoutes.js` lo lee una vez al arrancar y **rechaza el arranque** si el documento no es 3.1. Swagger UI queda en `/api/docs` y el JSON crudo en `/api/docs.json`; su interceptor pide el token CSRF para las operaciones mutantes. Una especificación que no se puede ejecutar termina desactualizada.

### Pruebas: 95 unitarias, 5 HTTP y 26 de integración

| Capa | Ubicación | Casos | Base de datos |
| --- | --- | ---: | --- |
| Unitaria | `backend/test/unit/` | 95 | Ninguna; pool falso |
| HTTP | `backend/test/http.test.js` | 5 | Ninguna; Express en proceso |
| Integración | `backend/test/integration/` | 26 | PostgreSQL 16 real |

`npm test` reporta **129 tests: 103 passing y 26 skipped** cuando no hay `TEST_DATABASE_URL`. Las pruebas unitarias usan un pool falso que registra cada `{ sql, params }`, así que pueden afirmar sobre el SQL: que el predicado de propiedad esté en `SELECT`, `UPDATE` y `DELETE`, que `ILIKE` escape `%`, o que un `sort` fuera de la lista blanca caiga al valor por defecto. La integración aplica el esquema con una huella SHA-256 y un advisory lock para que los archivos no compitan por el DDL.

### Evidencia

- [app.js](https://github.com/Sokir1/libreria-magna/blob/main/backend/app.js) y [csrf.js](https://github.com/Sokir1/libreria-magna/blob/main/backend/middleware/csrf.js).
- [bookService.js](https://github.com/Sokir1/libreria-magna/blob/main/backend/services/bookService.js) y [sql.js](https://github.com/Sokir1/libreria-magna/blob/main/backend/services/sql.js).
- [openapi.yaml](https://github.com/Sokir1/libreria-magna/blob/main/docs/openapi.yaml) y [docs/API.md](https://github.com/Sokir1/libreria-magna/blob/main/docs/API.md).
- [Pruebas unitarias](https://github.com/Sokir1/libreria-magna/tree/main/backend/test/unit) y [pruebas de integración](https://github.com/Sokir1/libreria-magna/tree/main/backend/test/integration).
- [ADR 0002: PostgreSQL con SQL directo](https://github.com/Sokir1/libreria-magna/blob/main/docs/adr/0002-postgresql-con-sql-directo.md) y [ADR 0006: estrategia de pruebas](https://github.com/Sokir1/libreria-magna/blob/main/docs/adr/0006-estrategia-de-pruebas.md).
- [Caso de ingeniería completo (EN)](https://github.com/Sokir1/libreria-magna/blob/main/docs/CASE-STUDY.md).

### Límites y deuda visible

- **No hay regeneración de sesión al iniciar sesión** ni relectura del rol en cada petición: el rol vive en la sesión. Es deuda registrada, no una capacidad entregada.
- No hay tabla de auditoría; sí logs estructurados con `requestId` y redacción de cookies, tokens y contraseñas.
- No hay recuperación de contraseña por correo, subida de archivos ni cola de trabajos. Las portadas se referencian por URL.
- La CSP todavía permite orígenes de CDN heredados, aunque el frontend no los usa en runtime.
- `getBooks` ejecuta `COUNT(*)` y la consulta de página por separado; bajo escrituras concurrentes el total puede no coincidir con la página. Se aceptó por el modelo de dos tablas y operaciones atómicas.

**Siguiente paso concreto.** Regenerar la sesión y releer el rol desde PostgreSQL al autenticar, agregar una tabla de auditoría para cambios de rol y limpiar la CSP.

---

## 3. Química Andina: reglas de asistencia exactas

**Contexto.** Aplicación de escritorio para un caso de control de asistencia con datos ficticios: el personal marca entrada y salida, y Recursos Humanos consulta atrasos, salidas anticipadas e inasistencias. Java 21, Swing con FlatLaf, JDBC con HikariCP, MariaDB 11.4 y Flyway.

**El problema.** Las reglas del caso son pequeñas pero exactas: importan el orden de las validaciones y los límites al segundo. Además, la interfaz no puede congelarse mientras se consulta la base.

### Las reglas, en orden

| Momento | Orden | Regla | Efecto |
| --- | --- | --- | --- |
| Entrada | 1 | V4: sábado o domingo | Rechaza antes de tocar el DAO |
| Entrada | 2 | V1: ya existe registro del día | Rechaza |
| Entrada | 3 | V5: hora posterior a 09:30:00 | Inserta como `ATRASADA`; 09:30:00 exactas es `PUNTUAL` |
| Salida | 1 | V4: fin de semana | Rechaza |
| Salida | 2 | V2: no hay entrada | Rechaza |
| Salida | 3 | V3: ya hay salida | Rechaza |
| Salida | 4 | Salida no posterior a la entrada | Rechaza |
| Salida | 5 | V6: hora anterior a 17:30:00 | Actualiza como `ANTICIPADA`; 17:30:00 exactas es `NORMAL` |

El servicio recibe un `LocalDateTime` explícito en las sobrecargas de prueba y trunca a segundos, así que los límites se prueban sin depender del reloj. La interfaz llama a las versiones sin argumento, que usan `now()`.

### Concurrencia sin administrador de transacciones

La salida actualiza una fila existente. Un `SELECT` seguido de `UPDATE` podría pisar una segunda marcación; el DAO lo resuelve con una sola sentencia condicional:

```sql
UPDATE registro_asistencia SET hora_salida = ?, estado_salida = ?
WHERE id_empleado = ? AND fecha = ? AND hora_salida IS NULL AND hora_entrada < ?
```

Si `executeUpdate()` devuelve 0, se lanza una excepción de negocio. La base refuerza con `UNIQUE (id_empleado, fecha)` y `CHECK (hora_salida IS NULL OR hora_salida > hora_entrada)`. Es suficiente para operaciones de una sola sentencia; no reemplaza una transacción para trabajo multi-tabla, y así está documentado.

### Capas, reportes y migración de contraseñas

- La UI conoce servicios y modelos; los servicios conocen interfaces DAO; las implementaciones JDBC conocen SQL y MariaDB. La única excepción consciente es `VistaAdmin`, que ejecuta reportes de solo lectura a través de `RegistroDao`.
- Los reportes salen de las vistas `vw_reporte_atrasos`, `vw_reporte_salidas_anticipadas` y `vw_resumen_asistencia`, más una consulta de inasistencias, y se exportan a CSV.
- `PasswordUtil` usa PBKDF2WithHmacSHA256 con 600 000 iteraciones, sal de 16 bytes y hash de 32 bytes. Los hashes SHA-256 históricos se verifican y, en el siguiente login exitoso, `ServicioUsuarios` los reemplaza por PBKDF2.
- El login y la marcación corren en `SwingWorker`; los errores se muestran como diálogos en el hilo de interfaz.

### Evidencia

- [ServicioAsistencia.java](https://github.com/Sokir1/quimica-andina/blob/main/src/main/java/cl/quimicaandina/asistencia/servicio/ServicioAsistencia.java) y [ServicioUsuarios.java](https://github.com/Sokir1/quimica-andina/blob/main/src/main/java/cl/quimicaandina/asistencia/servicio/ServicioUsuarios.java).
- [RegistroDaoJdbc.java](https://github.com/Sokir1/quimica-andina/blob/main/src/main/java/cl/quimicaandina/asistencia/dao/RegistroDaoJdbc.java) y [PasswordUtil.java](https://github.com/Sokir1/quimica-andina/blob/main/src/main/java/cl/quimicaandina/asistencia/util/PasswordUtil.java).
- [ServicioAsistenciaTest.java](https://github.com/Sokir1/quimica-andina/blob/main/src/test/java/cl/quimicaandina/asistencia/servicio/ServicioAsistenciaTest.java) y [PasswordUtilTest.java](https://github.com/Sokir1/quimica-andina/blob/main/src/test/java/cl/quimicaandina/asistencia/util/PasswordUtilTest.java).
- [Migraciones V1–V4](https://github.com/Sokir1/quimica-andina/tree/main/database/migrations) y [ADR 0004: PBKDF2](https://github.com/Sokir1/quimica-andina/blob/main/docs/adr/0004-pbkdf2-para-contrasenas.md).
- [Caso de ingeniería completo (EN)](https://github.com/Sokir1/quimica-andina/blob/main/docs/CASE-STUDY.md).

### Límites y deuda visible

- Los umbrales de 09:30 y 17:30 son fijos por definición del caso. La tabla `turno` guarda horarios por trabajador y se usa en asignación y reportes, pero **todavía no reemplaza esos umbrales**.
- Feriados, turnos nocturnos, horas extra, nómina y biometría están fuera de alcance.
- No hay bloqueo por intentos fallidos ni pista de auditoría de cambios de empleado; el caso no los pedía y el README los lista como deuda.
- La suite rápida de DAO corre sobre H2 en modo MySQL; la integración con MariaDB real requiere Docker y no forma parte del ciclo corto.
- No hay pruebas automatizadas de la interfaz Swing; las capturas se generan en modo headless desde los paneles reales.

**Siguiente paso concreto.** Llevar V5/V6 a `turno`, agregar una transacción explícita cuando aparezcan operaciones multi-tabla y construir una pista de auditoría para cambios manuales.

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
./mvnw -f verification/pom.xml verify

# Emporio: integración con MariaDB 11.4 (requiere Docker)
./mvnw -f verification/pom.xml verify -Dgroups=mariadb-it -DexcludedGroups=

# Librería Magna: unitarias + HTTP
cd backend && npm ci && npm test

# Librería Magna: integración con PostgreSQL 16
export TEST_DATABASE_URL='postgres://postgres:test@127.0.0.1:55433/libreria_it'
npm run test:integration

# Química Andina: 41 unitarias, cobertura y SpotBugs; -Pintegration agrega 9 de DAO
./mvnw verify
./mvnw verify -Pintegration

# Inventario Android: 8 pruebas instrumentadas (requieren emulador o dispositivo)
# La rama master no tiene workflow de CI configurado.
./gradlew connectedDebugAndroidTest
```

Los conteos que aparecen en el perfil salen de estas suites: **157** en Emporio, **129** en Magna, **50** en Química Andina (41 unitarias + 9 de DAO) y **8 instrumentadas** en Android, que sigue en su rama `master` sin CI. Cuando un número cambie, el comando sigue siendo la fuente de verdad.

[Volver al perfil](../README.md) · [Versión en inglés del perfil](../README.en.md)
