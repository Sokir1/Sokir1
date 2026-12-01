# Verificación del perfil

Todas las cifras de este perfil salen de los comandos de esta tabla. Se midieron el **2026-12-01** sobre la rama `mejoras-2026-11-30` de cada repositorio backend (PRs #19, #26 y #23) y sobre `master` sin modificar para Android. El comando manda: si un número cambia, se vuelve a medir y se actualiza esta página.

| Repositorio | Comando | Commit | Fecha | Suite | Cobertura | Integración |
| --- | --- | --- | --- | --- | --- | --- |
| [emporio-mvp](https://github.com/Sokir1/emporio-mvp) | `./mvnw -B -ntp -f verification/pom.xml verify` | `c74e977` | 2026-12-01 | **276** pruebas (0 fail, 0 err, 0 skip) | **90,87 %** de líneas (1.682/1.851) · 68,47 % de ramas (710/1.037) | 5 IT de MariaDB 11.4 no ejecutadas localmente (Testcontainers en CI); SpotBugs **0** en `Backend` (`Backend/pom.xml verify`) |
| [libreria-magna](https://github.com/Sokir1/libreria-magna) | `npm --prefix backend run test:coverage` | `631aa70` | 2026-12-01 | **385** declaradas: **323** ejecutadas + **62** omitidas (0 fail) | **95,04 %** de líneas (5.140/5.408) · 87,56 % de ramas (824/941) | 62 IT de PostgreSQL 16 omitidas sin `TEST_DATABASE_URL` (corren en CI); 11 E2E declaradas (no ejecutadas); ESLint **0 errores** (14 warnings) |
| [quimica-andina](https://github.com/Sokir1/quimica-andina) | `bash ./mvnw -B -ntp clean verify` | `c085afd` | 2026-12-01 | **192** pruebas (0 fail, 0 err, 0 skip) | **61,53 %** de líneas (2.506/4.073) · 46,51 % de ramas (506/1.088) | `-Pintegration` (+23 DAO H2 + 7 MariaDB Testcontainers = 222) no ejecutado localmente (corre en CI); 21 SpotBugs Medium no bloqueantes (`failOnError=false`); JaCoCo sin umbral |
| [comercializadora-angel-inventario-sqlite](https://github.com/Sokir1/comercializadora-angel-inventario-sqlite) | `./gradlew connectedDebugAndroidTest` | `7699552` (`master`, fuera de v3.0.0) | 2026-12-01 | **8** pruebas instrumentadas | No se mide | Sin CI; no ejecutadas en esta ronda; requieren emulador o dispositivo |

## Cómo se lee

- **Suite:** el total que reporta el comando, no una suma de corridas distintas. En Librería Magna las 62 omitidas son la integración con PostgreSQL 16.
- **Cobertura:** líneas y ramas del mismo comando; no se mezclan con corridas con base de datos.
- **Integración:** lo que quedó fuera de la corrida y por qué. Una cifra sin su alcance no se publica.
- **Operaciones OpenAPI (38):** 8 en Emporio (`/v3/api-docs`, `ApiInventoryController`) + 30 en Librería Magna (`docs/openapi.yaml`).
- **ADR (29):** 10 en Emporio (`docs/adr/0001`–`0010`) + 10 en Librería Magna (`docs/adr/0001`–`0010`) + 9 en Química Andina (`docs/adr/0001`–`0009`).
- **Repos con CI (3):** workflows de GitHub Actions y CodeQL configurados en Emporio, Librería Magna y Química Andina.

## Qué no se verificó

- **Emporio:** las 5 pruebas de integración con MariaDB 11.4 real (Testcontainers) no se ejecutaron en local; `Escritorio/Emporio.ps1` (ACL/respaldos) requiere prueba manual en Windows. El módulo `Backend` no tiene `src/test`; su gate es SpotBugs.
- **Librería Magna:** los 62 tests de integración necesitan PostgreSQL 16 y `TEST_DATABASE_URL`; los 11 E2E de navegador no se ejecutaron en esta máquina.
- **Química Andina:** el perfil `-Pintegration` (23 DAO H2 + 7 MariaDB Testcontainers) no se ejecutó en esta máquina; JaCoCo solo genera el informe y no rompe el build.
- **Android:** las 8 pruebas instrumentadas requieren emulador o dispositivo y no se ejecutaron; el repositorio no tiene workflow de CI.
- **Entrega de correo:** el `mailto:` existe, pero la entrega no se puede comprobar desde aquí.

## Estado de la release

Los tres proyectos backend publican la release **v3.0.0** con **29 ADR** en total (10 + 10 + 9), **38 operaciones OpenAPI** (8 + 30) y **3 repos con CI** y CodeQL configurados. Son proyectos de portafolio, no sistemas en producción.

## Enlaces de evidencia

- Emporio: [CASE-STUDY](https://github.com/Sokir1/emporio-mvp/blob/main/docs/CASE-STUDY.md) · [prueba de concurrencia](https://github.com/Sokir1/emporio-mvp/blob/main/verification/src/test/java/cl/emporio/StressConcurrencyTest.java) · [release v3.0.0](https://github.com/Sokir1/emporio-mvp/releases/tag/v3.0.0)
- Librería Magna: [CASE-STUDY](https://github.com/Sokir1/libreria-magna/blob/main/docs/CASE-STUDY.md) · [release v3.0.0](https://github.com/Sokir1/libreria-magna/releases/tag/v3.0.0)
- Química Andina: [CASE-STUDY](https://github.com/Sokir1/quimica-andina/blob/main/docs/CASE-STUDY.md) · [reglas de asistencia](https://github.com/Sokir1/quimica-andina/blob/main/src/main/java/cl/quimicaandina/asistencia/servicio/ServicioAsistencia.java) · [release v3.0.0](https://github.com/Sokir1/quimica-andina/releases/tag/v3.0.0)
- Comercializadora Ángel: [prueba instrumentada](https://github.com/Sokir1/comercializadora-angel-inventario-sqlite/blob/master/app/src/androidTest/java/com/example/sqlite/InventarioDatabaseTest.java)

## Datos de demostración

Las capturas del sitio son de interfaz con datos de ejemplo. **Química Andina usa datos ficticios de demostración** (nombres, RUN y correos inventados); no corresponden a personas reales. El inventario Android conserva credenciales de demostración en el código y no debe usarse con datos reales sin cambiarlas.

[Volver al perfil](../README.md) · [Sitio](https://sokir1.github.io/Sokir1/) · [Casos técnicos](PROJECTS.md)
