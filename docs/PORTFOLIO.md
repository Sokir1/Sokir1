# Mantener y ampliar el portafolio

## Estructura

El perfil utiliza Markdown y una cabecera SVG alojada en el propio repositorio. No requiere un servidor, un generador ni servicios externos de estadísticas. El texto alternativo y la presentación textual permiten consultar el contenido aunque no se cargue la imagen.

| Archivo | Uso |
| --- | --- |
| `README.md` | Presentación principal en español y cuatro proyectos destacados |
| `README.en.md` | Versión resumida en inglés |
| `assets/header.svg` | Identidad visual; editar el nombre aquí y en los README |
| `docs/PROJECTS.md` | Problema, implementación, evidencia y siguiente mejora por proyecto |
| `docs/PROJECT_README_TEMPLATE.md` | Plantilla para documentar nuevos repositorios |

## Añadir un proyecto

1. Documentar el repositorio con la [plantilla](PROJECT_README_TEMPLATE.md).
2. Incluir instrucciones reproducibles y una captura real con datos de demostración.
3. Añadir su caso a [PROJECTS.md](PROJECTS.md): problema, decisión técnica, código y límites.
4. Elegir los cuatro proyectos más relevantes para el puesto objetivo y actualizar ambos README. El resto puede permanecer en el catálogo de casos.
5. Revisar enlaces, nombres de ramas, versiones y resultados de CI. No incluir repositorios privados entre los enlaces para reclutadores.

## Configuración del perfil que queda por completar

Las herramientas GitHub disponibles permiten editar archivos, pero no modificar la biografía, los enlaces sociales, los repositorios fijados ni los detalles About. Propuestas listas para aplicar desde la interfaz:

**Nombre:** usar el nombre profesional que decida el titular. Por ahora se conserva Sokir1.

**Biografía propuesta:** `Desarrollo Java, web y Android | Spring Boot, JavaScript y SQL | Busco oportunidades en desarrollo de software.`

**Fijados, en orden:** Emporio, Librería Magna, Química Andina e Inventario Android. Ajustar el orden según la oferta laboral.

| Repositorio | Descripción propuesta para About | Topics propuestos |
| --- | --- | --- |
| emporio-mvp | Ventas e inventario por lotes con FEFO, Spring Boot, MariaDB y cliente Windows. | java, spring-boot, mariadb, inventory-management, thymeleaf |
| libreria-magna | Biblioteca personal con catálogo, progreso de lectura y usuarios. Express y PostgreSQL. | javascript, express, postgresql, books, full-stack |
| quimica-andina | Control de asistencia en Java Swing con roles, reportes y persistencia JDBC. | java, swing, jdbc, mariadb, attendance-management |
| comercializadora-angel-inventario-sqlite | Inventario Android local con SQLite, movimientos y migraciones de datos. | android, java, sqlite, inventory-management |

Agregar LinkedIn y CV solo cuando el titular facilite enlaces públicos correctos. Usar el perfil como enlace en el CV. Mantener privados los repositorios que ya lo son.

## Próximas mejoras, por prioridad

- [ ] Añadir nombre profesional y LinkedIn verificados.
- [ ] Incorporar capturas reales de los cuatro proyectos usando datos ficticios.
- [ ] Grabar una demostración breve de Emporio: entrada de lote, venta, descuento y movimiento.
- [ ] Ejecutar el inventario Android en un emulador compatible y registrar resultados de pruebas instrumentadas.
- [ ] Añadir pruebas de integración con PostgreSQL a Magna y preparar sesiones persistentes y CSRF antes de una demo pública.
- [ ] Mejorar la autenticación local y separación de responsabilidades del inventario Android.
- [ ] Documentar una mejora terminada por proyecto con un antes/después verificable.

Estas tareas son propuestas pendientes, no funcionalidades ya entregadas. La presentación facilita evaluar el trabajo; la contratación depende también del encaje con el puesto, el CV y las entrevistas.

## Referencias consultadas

- [Guía oficial de GitHub para búsqueda laboral](https://docs.github.com/en/account-and-profile/tutorials/using-your-github-profile-to-enhance-your-resume): biografía clara, selección de proyectos y documentación verificable.
- [Discusión de GitHub Community](https://github.com/orgs/community/discussions/150827): presentación del perfil en una revisión breve.
- [Awesome GitHub Profile README](https://github.com/abhisheknaiidu/awesome-github-profile-readme): referencia visual de perfiles. El diseño y el texto de este perfil son propios.
