# Proyectos: decisiones y evidencia

Una ruta breve para revisar el portafolio desde el problema hasta el código. Las verificaciones indicadas existen en los repositorios; su resultado actualizado se consulta en los workflows correspondientes. Esta revisión de presentación no vuelve a certificar la ejecución de las aplicaciones.

## Emporio: vender sin perder la integridad del inventario

**Problema.** Una venta puede requerir varios lotes, con diferentes fechas de vencimiento y cantidades disponibles.

**Implementación.** Servicios transaccionales, selección FEFO y bloqueos por producto. La interfaz web y el cliente Windows utilizan el mismo backend.

**Evidencia.** [InventoryService.java](https://github.com/Sokir1/emporio-mvp/blob/main/Backend/src/main/java/cl/emporio/service/InventoryService.java), [InventoryTest.java](https://github.com/Sokir1/emporio-mvp/blob/main/verification/src/test/java/cl/emporio/InventoryTest.java) y [migración inicial](https://github.com/Sokir1/emporio-mvp/blob/main/Backend/src/main/resources/db/migration/V1__inventario.sql).

**Siguiente mejora propuesta.** Paginación de ventas y movimientos; pruebas que recorran el flujo completo desde la interfaz. No incluye facturación SII.

## Librería Magna: separar la interfaz de las operaciones

**Problema.** Organizar una biblioteca personal y el progreso de lectura con usuarios y permisos diferenciados.

**Implementación.** Express organizado en rutas, controladores y servicios; PostgreSQL para persistencia y autenticación por sesiones.

**Evidencia.** [Servicios](https://github.com/Sokir1/libreria-magna/tree/main/backend/services), [esquema SQL](https://github.com/Sokir1/libreria-magna/blob/main/backend/database/database.sql) y [pruebas HTTP](https://github.com/Sokir1/libreria-magna/blob/main/backend/test/http.test.js).

**Siguiente mejora propuesta.** Sesiones persistentes, CSRF y pruebas de integración de registro y CRUD con PostgreSQL. Las pruebas HTTP actuales no validan todos los flujos con base real.

## Química Andina: verificar reglas sin depender de la base

**Problema.** Registrar entradas y salidas, rechazar duplicados y consultar reportes de asistencia.

**Implementación.** UI Swing, servicios y DAO JDBC separados; actualización de contraseñas históricas a PBKDF2 al iniciar sesión.

**Evidencia.** [ServicioAsistencia.java](https://github.com/Sokir1/quimica-andina/blob/main/src/main/java/cl/quimicaandina/asistencia/servicio/ServicioAsistencia.java), [DAO](https://github.com/Sokir1/quimica-andina/tree/main/src/main/java/cl/quimicaandina/asistencia/dao) y [pruebas de reglas](https://github.com/Sokir1/quimica-andina/blob/main/src/test/java/Pruebas.java).

**Siguiente mejora propuesta.** Unificar las validaciones de marcación con los turnos y mover las consultas JDBC fuera del hilo de interfaz con SwingWorker.

## Inventario Android: conservar cantidades e historial

**Problema.** Gestionar existencias con tres decimales en kilogramos y registrar movimientos locales sin dejar stock negativo.

**Implementación.** Gramos enteros en SQLite, SKU único sin distinguir mayúsculas, movimientos transaccionales y baja lógica de productos. La migración v6 conserva identificadores y existencias de la versión anterior.

**Evidencia.** [DBHelper.java](https://github.com/Sokir1/comercializadora-angel-inventario-sqlite/blob/master/app/src/main/java/com/example/sqlite/DBHelper.java), [esquema](https://github.com/Sokir1/comercializadora-angel-inventario-sqlite/blob/master/docs/esquema.sql) y [pruebas instrumentadas](https://github.com/Sokir1/comercializadora-angel-inventario-sqlite/blob/master/app/src/androidTest/java/com/example/sqlite/InventarioDatabaseTest.java).

**Siguiente mejora propuesta.** Mejorar el almacenamiento de contraseñas, separar el acceso a datos de las Activities y ejecutar SQLite fuera del hilo principal. No existe sincronización con Emporio.

[Volver al perfil](../README.md)
