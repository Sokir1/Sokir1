# Verificación del perfil

Todas las cifras de este perfil salen de los comandos de esta tabla. Se midieron el **2026-11-30** sobre el HEAD de `main` de cada repositorio (los repos de código no se modificaron). El comando manda: si un número cambia, se vuelve a medir y se actualiza esta página.

| Repositorio | Comando | Commit | Fecha | Suite | Cobertura | Integración |
| --- | --- | --- | --- | --- | --- | --- |
| [emporio-mvp](https://github.com/Sokir1/emporio-mvp) | `./mvnw -B -ntp -f verification/pom.xml verify` | `5992845` | 2026-11-30 | **271** pruebas (0 fail, 0 err, 0 skip) | **90,63 %** de líneas (1.645/1.815) · 67,92 % de ramas (684/1.007) | 5 IT de MariaDB 11.4 no ejecutadas (Testcontainers); SpotBugs **0** en el módulo `Backend` (el módulo `verification` no corre SpotBugs) |
| [libreria-magna](https://github.com/Sokir1/libreria-magna) | `npm --prefix backend run test:coverage` | `3d782e2` | 2026-11-30 | **376** declaradas: **316** ejecutadas + **60** omitidas (0 fail) | **95,38 %** de líneas (5.043/5.287) · 87,65 % de ramas (767/875) | Integración omitida sin `TEST_DATABASE_URL`; E2E no ejecutadas; ESLint **0 errores** (14 warnings) |
| [quimica-andina](https://github.com/Sokir1/quimica-andina) | `bash ./mvnw -B -ntp clean verify` | `0ba6b0e` | 2026-11-30 | **189** pruebas (0 fail, 0 err, 0 skip) | **61,37 %** de líneas (2.485/4.049) · 46,53 % de ramas (496/1.066) | `-Pintegration` no ejecutado; 21 SpotBugs Medium no bloqueantes (`failOnError=false`); JaCoCo sin umbral |
| [comercializadora-angel-inventario-sqlite](https://github.com/Sokir1/comercializadora-angel-inventario-sqlite) | `./gradlew connectedDebugAndroidTest` | `7699552` (`master`, fuera de v3.0.0) | 2026-11-30 | **8** pruebas instrumentadas | No se mide | Sin CI; no ejecutadas en esta ronda; requieren emulador o dispositivo |

## Cómo se lee

- **Suite:** el total que reporta el comando, no una suma de corridas distintas. En Librería Magna las 60 omitidas son la integración con PostgreSQL 16.
- **Cobertura:** líneas y ramas del mismo comando; no se mezclan con corridas con base de datos.
- **Integración:** lo que quedó fuera de la corrida y por qué. Una cifra sin su alcance no se publica.

## Qué no se verificó

- **Emporio:** las 5 pruebas de integración con MariaDB 11.4 real (Testcontainers) no se ejecutaron en esta ronda. El módulo `Backend` no tiene `src/test`; su gate es el análisis SpotBugs.
- **Librería Magna:** los 60 tests de integración necesitan PostgreSQL 16 y `TEST_DATABASE_URL`; los E2E de navegador no se ejecutaron.
- **Química Andina:** el perfil `-Pintegration` (Docker/Testcontainers) no se ejecutó; JaCoCo solo genera el informe y no rompe el build.
- **Android:** las 8 pruebas instrumentadas requieren emulador o dispositivo y no se ejecutaron; el repositorio no tiene workflow de CI.
- **Entrega de correo:** el `mailto:` existe, pero la entrega no se puede comprobar desde aquí.

## Estado de la release

Los tres proyectos backend publican la release **v3.0.0** con **29 ADR** en total (10 + 10 + 9) y CI y CodeQL **configurados**; no son "CI verde" ni "3 releases verificadas" en el sentido de una corrida observada en esta ronda. Son proyectos de portafolio, no sistemas en producción.

## Enlaces de evidencia

- Emporio: [CASE-STUDY](https://github.com/Sokir1/emporio-mvp/blob/main/docs/CASE-STUDY.md) · [prueba de concurrencia](https://github.com/Sokir1/emporio-mvp/blob/main/verification/src/test/java/cl/emporio/StressConcurrencyTest.java) · [release v3.0.0](https://github.com/Sokir1/emporio-mvp/releases/tag/v3.0.0)
- Librería Magna: [CASE-STUDY](https://github.com/Sokir1/libreria-magna/blob/main/docs/CASE-STUDY.md) · [release v3.0.0](https://github.com/Sokir1/libreria-magna/releases/tag/v3.0.0)
- Química Andina: [CASE-STUDY](https://github.com/Sokir1/quimica-andina/blob/main/docs/CASE-STUDY.md) · [reglas de asistencia](https://github.com/Sokir1/quimica-andina/blob/main/src/main/java/cl/quimicaandina/asistencia/servicio/ServicioAsistencia.java) · [release v3.0.0](https://github.com/Sokir1/quimica-andina/releases/tag/v3.0.0)
- Comercializadora Ángel: [prueba instrumentada](https://github.com/Sokir1/comercializadora-angel-inventario-sqlite/blob/master/app/src/androidTest/java/com/example/sqlite/InventarioDatabaseTest.java)

## Datos de demostración

Las capturas del sitio son de interfaz con datos de ejemplo. **Química Andina usa datos ficticios de demostración** (nombres, RUN y correos inventados); no corresponden a personas reales. El inventario Android conserva credenciales de demostración en el código y no debe usarse con datos reales sin cambiarlas.

[Volver al perfil](../README.md) · [Sitio](https://sokir1.github.io/Sokir1/) · [Casos técnicos](PROJECTS.md)
