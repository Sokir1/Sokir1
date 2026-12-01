# Mantener y ampliar el portafolio

## Estructura

El perfil usa Markdown y recursos alojados en el propio repositorio. No requiere servidor, generador ni servicios externos de estadísticas. El texto alternativo y la presentación textual permiten leer el contenido aunque no se cargue una imagen.

| Archivo | Uso |
| --- | --- |
| `README.md` | Presentación breve en español, cuatro proyectos y enlace a la verificación |
| `README.en.md` | Versión breve en inglés, con los mismos proyectos y enlaces |
| `docs/index.html` | Sitio estático editorial del portafolio (GitHub Pages, 0 JS, 0 fuentes externas) |
| `docs/assets/styles.css` | Hoja de estilos del sitio (papel cálido, grilla 12 columnas, modo impresión) |
| `docs/assets/img/*.webp` | Tres capturas reales recortadas a 1200×750 (relación 16:10, decisión de diseño) |
| `docs/assets/og.png` | Tarjeta OpenGraph 1200×630 para vista previa social |
| `docs/.nojekyll` | Desactiva el procesamiento Jekyll en GitHub Pages |
| `assets/header.svg` | Identidad visual de respaldo; los README ya no la incrustan |
| `docs/VERIFICACION.md` | Fuente única de cifras medidas: comando, commit, fecha y alcance de cada suite |
| `docs/PROJECTS.md` | Problema, invariantes, decisiones, evidencia y límites por proyecto |
| `docs/PROJECT_README_TEMPLATE.md` | Plantilla para documentar nuevos repositorios |

## Estado de la release v3.0.0

Los tres proyectos backend publican la release v3.0.0 ([Emporio](https://github.com/Sokir1/emporio-mvp/releases/tag/v3.0.0), [Librería Magna](https://github.com/Sokir1/libreria-magna/releases/tag/v3.0.0) y [Química Andina](https://github.com/Sokir1/quimica-andina/releases/tag/v3.0.0)). Las cifras del perfil salen de las suites medidas el 2026-12-01: la tabla con comando, commit, cobertura e integración pendiente está en [VERIFICACION.md](VERIFICACION.md). Las tres capturas WebP del sitio conservan el recorte **1200×750 (16:10)** por decisión editorial. Los enlaces, comandos y límites se mantienen sincronizados entre `README.md`, `README.en.md`, `docs/index.html`, `docs/PROJECTS.md` y `docs/VERIFICACION.md`.

`comercializadora-angel-inventario-sqlite` queda fuera de la release: conserva su rama `master` en `7699552`, con sus ocho pruebas instrumentadas y sin workflow de CI. Este perfil no le atribuye capacidades v3 ni enlaza ramas, documentos o flujos que no existan en ese repositorio.

Las capturas y tablas de ejemplo no usan datos de terceros. **Química Andina trabaja con datos ficticios de demostración** (nombres, RUN y correos inventados): no corresponden a personas reales, y cualquier captura de su panel debe llevar esa aclaración visible.

## Añadir un proyecto

1. Documentar el repositorio con la [plantilla](PROJECT_README_TEMPLATE.md).
2. Incluir instrucciones reproducibles, comandos de verificación y una captura real con datos de demostración.
3. Añadir su caso a [PROJECTS.md](PROJECTS.md): problema, decisión técnica, código, evidencia y límites.
4. Elegir los cuatro proyectos más relevantes para el puesto objetivo y actualizar ambos README. El resto puede permanecer en el catálogo de casos.
5. Revisar enlaces, nombres de ramas, versiones y resultados de CI antes de publicar. No incluir repositorios privados entre los enlaces para reclutadores.
6. Mantener la paridad español/inglés: si cambia una cifra, un enlace o un límite, cambia en los dos idiomas.

## Configuración del perfil que queda por completar

Las herramientas GitHub disponibles permiten editar archivos, pero no modificar la biografía, los enlaces sociales, los repositorios fijados ni los detalles About. Propuestas listas para aplicar desde la interfaz:

**Nombre:** `Leander Rodriguez Maluenda` (ya publicado en los README y el sitio; actualizar también el campo Name del perfil de GitHub).

**Biografía propuesta:** `Desarrollo backend y datos con Java, Spring Boot, SQL y Node.js | Portafolio con pruebas, CI y ADR | Ovalle, Chile.`

**Fijados, en orden:** Emporio, Librería Magna, Química Andina e Inventario Android. Ajustar el orden según la oferta laboral.

| Repositorio | Descripción propuesta para About | Topics propuestos |
| --- | --- | --- |
| emporio-mvp | Ventas e inventario por lote con FEFO, Spring Boot, MariaDB y cliente Windows. | java, spring-boot, mariadb, inventory-management, thymeleaf |
| libreria-magna | Biblioteca personal con catálogo, progreso de lectura y usuarios. Express y PostgreSQL. | javascript, express, postgresql, books, full-stack |
| quimica-andina | Control de asistencia en Java Swing con roles, reportes y persistencia JDBC. | java, swing, jdbc, mariadb, attendance-management |
| comercializadora-angel-inventario-sqlite | Inventario Android local con SQLite, movimientos y migraciones de datos. | android, java, sqlite, inventory-management |

Agregar LinkedIn y CV solo cuando el titular facilite enlaces públicos correctos. Usar el perfil como enlace en el CV. Mantener privados los repositorios que ya lo son.

## Próximas mejoras, por prioridad

- [x] Publicar la release v3.0.0 de los tres proyectos backend y actualizar enlaces y cifras en ambos idiomas.
- [x] Publicar el nombre profesional (`Leander Rodriguez Maluenda`) en los README y en el sitio estático.
- [ ] Añadir enlace verificado de LinkedIn y CV cuando corresponda.
- [ ] Incorporar capturas reales al inventario Android y una demostración breve de Emporio: entrada de lote, venta, descuento y movimiento.
- [ ] Ejecutar las pruebas instrumentadas de Android en un emulador compatible y registrar la salida.
- [ ] Emporio: llevar las alertas a Prometheus Alertmanager y exponer la administración del catálogo en `/api/v1`.
- [ ] Librería Magna: escribir la auditoría en la misma transacción que la operación de negocio y habilitar recuperación de cuenta sin correo saliente.
- [ ] Química Andina: modelar vacaciones, ausencias justificadas y turnos nocturnos como reglas explícitas.
- [ ] Inventario Android: reemplazar el hash local por una función específica de contraseñas, extraer repositorios y mover SQLite fuera del hilo principal.

Estas tareas son propuestas pendientes, no funcionalidades entregadas. La presentación facilita evaluar el trabajo; la contratación depende también del encaje con el puesto, el CV y las entrevistas.

## Referencias consultadas

- [Guía oficial de GitHub para búsqueda laboral](https://docs.github.com/en/account-and-profile/tutorials/using-your-github-profile-to-enhance-your-resume): biografía clara, selección de proyectos y documentación verificable.
- [Discusión de GitHub Community](https://github.com/orgs/community/discussions/150827): presentación del perfil en una revisión breve.
- [Awesome GitHub Profile README](https://github.com/abhisheknaiidu/awesome-github-profile-readme): referencia visual de perfiles. El diseño y el texto de este perfil son propios.
