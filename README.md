<p align="center">
  <img src="assets/header.svg" alt="Sokir1 — Software developer · Java, Web y Android" width="100%">
</p>

<p align="center">
  <strong>Aplicaciones para organizar información, gestionar inventarios y resolver tareas cotidianas.</strong><br>
  Java · Spring Boot · JavaScript · SQL · Android
</p>

<p align="center">
  <a href="mailto:leanderleander19@gmail.com">Contacto</a> ·
  <a href="#proyectos-destacados">Proyectos</a> ·
  <a href="docs/PROJECTS.md">Decisiones técnicas</a> ·
  <a href="README.en.md">English</a>
</p>

## Hola, soy Sokir1

Desarrollo aplicaciones web, de escritorio y Android. Mi portafolio reúne proyectos de inventario, asistencia y organización de libros, con especial interés en Java y bases de datos relacionales.

**Busco oportunidades laborales en desarrollo de software.** Aquí puedes revisar el código, las decisiones técnicas y cómo ejecutar cada proyecto.

## Proyectos destacados

### 01 / Emporio — ventas e inventario por lotes

Aplicación con interfaz web y escritorio Windows para registrar ventas, gestionar bodega y consultar vencimientos.

**Java · Spring Boot · Spring Security · JPA · MariaDB · Thymeleaf · C# / WebView2**

- Descuento de existencias por vencimiento (FEFO), movimientos y trazabilidad por lote.
- Operaciones transaccionales y pruebas de reglas de inventario en un módulo independiente.
- [Código e instalación](https://github.com/Sokir1/emporio-mvp) · [Pruebas](https://github.com/Sokir1/emporio-mvp/tree/main/verification) · [CI](https://github.com/Sokir1/emporio-mvp/actions)

### 02 / Librería Magna — biblioteca personal

Aplicación web para organizar libros, registrar el progreso de lectura y administrar usuarios.

**JavaScript · Node.js · Express · PostgreSQL · HTML · CSS**

- Registro, sesiones, perfiles, catálogo personal y estados de lectura.
- Separación entre rutas, controladores y servicios; pruebas HTTP y configuración de ejemplo.
- [Código e instalación](https://github.com/Sokir1/libreria-magna) · [Pruebas](https://github.com/Sokir1/libreria-magna/blob/main/backend/test/http.test.js) · [CI](https://github.com/Sokir1/libreria-magna/actions)

### 03 / Química Andina — control de asistencia

Aplicación de escritorio para marcar jornadas y consultar asistencia, atrasos e inasistencias.

**Java · Swing · JDBC · MariaDB**

- Roles de administrador y trabajador, gestión de turnos y validaciones de marcación.
- Arquitectura en capas, contraseñas PBKDF2 y pruebas de reglas sin base de datos.
- [Código e instalación](https://github.com/Sokir1/quimica-andina) · [Pruebas](https://github.com/Sokir1/quimica-andina/blob/main/src/test/java/Pruebas.java) · [CI](https://github.com/Sokir1/quimica-andina/actions)

### 04 / Comercializadora Ángel — inventario Android

Aplicación Android con almacenamiento local para gestionar productos, categorías, proveedores y movimientos de bodega.

**Java · Android SDK · SQLite · Material Components**

- Stock almacenado en gramos enteros, SKU único y bajas lógicas que conservan el historial.
- Transacciones y pruebas instrumentadas de inventario y migraciones de base de datos.
- [Código e instalación](https://github.com/Sokir1/comercializadora-angel-inventario-sqlite) · [Pruebas](https://github.com/Sokir1/comercializadora-angel-inventario-sqlite/blob/master/app/src/androidTest/java/com/example/sqlite/InventarioDatabaseTest.java)

## Cómo trabajo

| Enfoque | Dónde verlo |
| --- | --- |
| Separación de responsabilidades | Servicios y repositorios en Emporio; controladores y servicios en Magna; DAO en Química Andina |
| Integridad de los datos | Transacciones, restricciones SQL, migraciones y validaciones de stock |
| Verificación | Pruebas y workflows consultables desde cada proyecto |
| Documentación | Instalación, configuración y límites actuales descritos en los README |

Los repositorios incluyen proyectos de aprendizaje y portafolio. El alcance, las limitaciones y las mejoras pendientes se explican en cada uno.

## Conversemos

¿Tienes una oportunidad en desarrollo Java, web o Android? Escríbeme a **[leanderleander19@gmail.com](mailto:leanderleander19@gmail.com)** y conversemos sobre el puesto y los proyectos.

<sub>[Guía para ampliar este portafolio](docs/PORTFOLIO.md) · [Plantilla de proyecto](docs/PROJECT_README_TEMPLATE.md)</sub>
