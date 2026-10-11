# Testing

Esta página reúne la estrategia, la ejecución y los resultados de las pruebas de **SangreYa – Aplicación Móvil** (Sprint 2).

**Contenido:** [Documentos](#documentos) · [Estrategia de automatización](#1-estrategia-de-automatización) · [Cómo ejecutar las pruebas](#2-cómo-ejecutar-las-pruebas) · [Resultados y evidencias](#3-resultados-y-evidencias) · [Accesibilidad](#4-accesibilidad) · [Reporte de bugs](#5-reporte-de-bugs)

---

## Documentos

| Documento | Enlace |
|---|---|
| Plan de Pruebas | [Plan de Pruebas de la app](https://docs.google.com/document/d/1SqHZRMvFp_QdhtwCAcLgEbuwzHjJbNr_K6naIi4p_ME/edit?tab=t.0) |
| Planilla de Test Cases | [Planilla de Test Cases](https://docs.google.com/spreadsheets/d/1ETlAcJX5BrIeJKuUAGbDvT1rjc6S3TO7/edit?gid=1419516657#gid=1419516657) |
| Matriz de Trazabilidad | [Matriz de Trazabilidad](https://docs.google.com/document/d/1sjQ0EV8onIhpjfB1RTTe-kn7KUVZ31neXfdN1ESxLvY/edit?usp=sharing) |
| Evidencias manuales (capturas y videos) | [Drive – Evidencias](COMPLETAR) |
| Evidencias automatizadas | [Carpeta `tests/` del repositorio](https://github.com/AMMAIA-2026/SangreYa/tree/develop/tests) |
| Informe de Accesibilidad | [Accesibilidad](Accesibilidad) |
| Tablero Kanban | [SangreYa – Aplicación Móvil](https://github.com/orgs/AMMAIA-2026/projects/3) |

---

## 1. Estrategia de automatización

| Capa | Herramienta | Tests | Casos de la planilla | Estado |
|---|---|---|---|---|
| UI (end-to-end) | Espresso | 0 | TC-UI-01 a 03 | Planificadas, sin implementar |
| API | Postman + Newman | 147 requests, 1.197 aserciones | 120 casos | Ejecutadas el 07/10 |
| Integración | JUnit + MockWebServer | 5 | TC-NET-01 a 05 | 5/5 aprobadas el 09/10 |
| Unitarias | JUnit + Mockito | 24 | TC-UNIT-01 a 15 | 24/24 aprobadas el 09/10 |

La base de la pirámide son las pruebas de API: es donde viven las reglas de seguridad (autenticación, roles, permisos, límites de intentos) y donde una prueba automatizada da más valor por menos costo.

**Qué automatizamos:**

- **API (Newman):** autenticación, roles y permisos, campañas, inscripciones, perfil, contacto, centros de salud y dashboard. Cada request valida el código HTTP, el contrato de la respuesta y un tiempo máximo de 800 ms.
- **Unitarias (JUnit):** validadores (contraseña, perfil, campañas), mappers y ViewModels de login y perfil.
- **Integración (MockWebServer):** el cliente HTTP de la app contra un servidor simulado, para comprobar cómo la app interpreta respuestas 200, 401 y errores sin depender del backend real.

**Qué dejamos manual:**

- **Accesibilidad:** TalkBack, tamaño de fuente, contraste y áreas táctiles. Requieren el criterio de una persona usando el dispositivo.
- **Flujos completos en pantalla y revisión visual de textos:** las pruebas Espresso (TC-UI-01 a 03) están planificadas pero todavía no se implementaron.
- **Errores HTTP 500 y timeout desde el dispositivo** (TC-AUTH-39 y TC-CAMP-45): no se pueden provocar contra el servidor real.

---

## 2. Cómo ejecutar las pruebas

### Requisitos previos

| Herramienta | Versión |
|---|---|
| JDK | 17 |
| Gradle | 8.0 (incluido con el wrapper `gradlew`) |
| Android Gradle Plugin | 8.1.0 |
| Android SDK | API 33 (`compileSdk` y `targetSdk`); mínimo API 24 |
| Emulador (pruebas manuales) | COMPLETAR, con API 24 o superior |
| Node.js y Newman | `npm install -g newman` |
| Python 3 | Para la limpieza de datos de Newman y la sanitización de evidencias |

### Configuración de `local.properties`

El archivo está excluido de Git. Solo necesita la ruta al SDK, sin secretos:

```properties
sdk.dir=/ruta/al/Android/sdk
```

La URL del backend no va en este archivo: está definida en `ApiConfig.BASE_URL` y apunta al servidor de prueba (`https://sangreyaispc.pythonanywhere.com/`).

### Credenciales de Newman

Las credenciales nunca se suben al repositorio. Antes de correr Newman, en `tests/api/Newman/`:

1. Copiar `SangreYa-Deploy.template.postman_environment.json` como `SangreYa_Deploy.private.postman_environment.json` y completar al menos `baseUrl`, `adminEmail` y `adminPassword`.
2. Copiar `Cleanup-Connection.template.json` como `Cleanup-Connection.private.json` y completar el token de limpieza.

Git ignora todos los archivos `*.private.*`.

### Comandos

```bash
# Unitarias e integración (JUnit) + cobertura JaCoCo
./gradlew :app:testDebugUnitTest :app:testReleaseUnitTest :app:jacocoDebugReport --rerun-tasks --continue
# En Windows: .\gradlew.bat con los mismos argumentos
```

```powershell
# API (Newman), desde la raíz del proyecto en PowerShell
.\tests\api\Newman\Run-Newman-Deploy.ps1
```

> **Importante:** el script de Newman crea y modifica datos en el backend de prueba, y al final los limpia. No correrlo sin el environment privado completo.

Después de cada corrida, sanitizar y verificar la evidencia antes de subirla:

```bash
python tests/Sanitize-Evidence.py --write
python tests/Sanitize-Evidence.py --check
```

---

## 3. Resultados y evidencias

### Enlaces

| Evidencia | Enlace |
|---|---|
| Reporte JUnit navegable (debug, release y cobertura) | [`tests/jvm/reportes/`](https://github.com/AMMAIA-2026/SangreYa/tree/develop/tests/jvm/reportes) |
| Resumen de la corrida JUnit | [`resumen.md`](https://github.com/AMMAIA-2026/SangreYa/blob/develop/tests/jvm/reportes/resumen.md) |
| Reporte Newman (HTML y JUnit XML) | [`tests/api/Newman/reportes/`](https://github.com/AMMAIA-2026/SangreYa/tree/develop/tests/api/Newman/reportes) |
| Historial de ejecuciones | El proyecto todavía no tiene pipeline de GitHub Actions. Las corridas se ejecutan localmente y su evidencia sanitizada se versiona en el repositorio, con hashes de integridad (`sha256.json`). |

Para ver un reporte HTML, descargarlo o clonar el repositorio y abrirlo en el navegador.

### Resultados de las pruebas automatizadas

| Suite | Fecha | Resultado |
|---|---|---|
| JUnit + MockWebServer | 09/10/2026 | 29/29 aprobadas en debug y 29/29 en release. Cobertura: 7,48 % de líneas y 9,59 % de ramas. |
| Newman | 07/10/2026 | 1.197 aserciones: 1.160 aprobadas y 37 fallidas. 32 son por superar los 800 ms; las 5 restantes corresponden a BUG-034 y BUG-035. |

### Resultados por módulo (planilla de casos)

Conteo según la planilla de casos de prueba al 11/10/2026. Las pruebas de API se corrieron el 07/10, las unitarias y de integración el 09/10, y las manuales entre el 28/09 y el 11/10.

| Módulo | Casos | PASS | FAIL | NOT RUN | BLOCKED | N/A |
|---|---|---|---|---|---|---|
| Auth | 58 | 53 | 2 | 1 | 0 | 2 |
| Campañas | 40 | 37 | 1 | 2 | 0 | 0 |
| Contacto | 23 | 23 | 0 | 0 | 0 | 0 |
| Perfil Usuario | 26 | 23 | 1 | 2 | 0 | 0 |
| Centros de Salud | 6 | 4 | 1 | 0 | 1 | 0 |
| Inscripciones | 48 | 46 | 0 | 2 | 0 | 0 |
| Dashboard | 13 | 12 | 0 | 0 | 1 | 0 |
| Accesibilidad | 7 | 0 | 3 | 4 | 0 | 0 |
| **Total** | **221** | **198** | **8** | **11** | **2** | **2** |

- Se ejecutaron **206 de los 219 casos aplicables (94 %)**.
- De los casos ejecutados, **198 pasaron (96 %)**.
- Los 2 casos N/A (TC-AUTH-11 y 13) corresponden al grupo sanguíneo, un requisito que se retiró.

### Casos fallidos y su bug

| Caso | Qué falló | Bug |
|---|---|---|
| TC-AUTH-44 | Después de cambiar la contraseña, el refresh token anterior sigue siendo válido | BUG-034 |
| TC-PERF-12 | Mismo problema al cambiar la contraseña desde el perfil | BUG-034 |
| TC-AUTH-45 | La recuperación de contraseña funciona solo con el email (riesgo académico aceptado por el equipo) | BUG-035 |
| TC-CAMP-68 | Al quitar el centro de salud se mantiene su dirección | [BUG-029](https://github.com/AMMAIA-2026/AplicacionMovil/issues/66) |
| TC-HEALTH-04 | Al cambiar de centro de salud se mantiene la dirección del anterior | [BUG-030](https://github.com/AMMAIA-2026/AplicacionMovil/issues/67) |
| TC-ACC-02, 03 y 04 | Problemas de accesibilidad en Perfil, Campañas y Dashboard | BUG-014 a BUG-021 |

### Análisis

- **Seguridad.** Pasaron los controles de acceso, roles, hash de contraseñas, inyección SQL y límite de intentos. Fallan la revocación de tokens después de cambiar la contraseña y la recuperación solo con email.
- **Rendimiento.** 32 aserciones de Newman cumplieron lo funcional pero superaron el límite de 800 ms (tardaron entre 1,1 y 3 segundos). Lo atribuimos al servidor de prueba gratuito y queda como observación.
- **Accesibilidad.** Es el módulo más débil: 3 casos fallidos y 4 sin ejecutar, con 17 bugs registrados (ver [sección 4](#4-accesibilidad)).
- **Automatización.** Las 29 pruebas JVM pasan, pero la cobertura de código es baja (7,48 % de líneas), porque las Activities no tienen pruebas. Las pruebas Espresso todavía no se implementaron.
- **Limitaciones.** No se pudieron simular errores HTTP 500 ni timeout desde el dispositivo (TC-AUTH-39 y TC-CAMP-45). Falta una campaña con centro de salud o cupo vacío para TC-CAMP-47 y TC-HEALTH-05.

### Pendientes

- **Sin ejecutar:** TC-UI-01, 02 y 03, TC-CAMP-48 y 60, TC-PERF-20 y 21, TC-ACC-01, 05, 06 y 07.
- **Bloqueados:** TC-HEALTH-05 (falta dato de prueba) y TC-DASH-05 (requiere base vacía).

### Cumplimiento del plan de pruebas

| Criterio | Estado |
|---|---|
| Al menos 90 % de casos ejecutados | ✅ Se cumple (94 %) |
| 100 % de casos críticos ejecutados | ❌ Todavía no: quedan casos de prioridad alta sin ejecutar |
| Sin defectos altos sin resolver | ❌ Todavía no: BUG-034 sin resolver y BUG-030 en QA, pendiente de validación |

---

## 4. Accesibilidad

- Informe completo: [Accesibilidad](Accesibilidad)
- Issues: [issues con la etiqueta `accesibilidad`](https://github.com/AMMAIA-2026/AplicacionMovil/issues?q=label%3Aaccesibilidad)

Se registraron 17 bugs de accesibilidad (BUG-011 a BUG-027). Los principales problemas son áreas táctiles menores a 48 dp, contraste insuficiente, campos y filtros que TalkBack no anuncia correctamente y textos que no crecen con la fuente del sistema. 16 están en QA y 1 en Backlog (BUG-021).

---

## 5. Reporte de bugs

Los bugs se registran como issues en el repo [AplicacionMovil](https://github.com/AMMAIA-2026/AplicacionMovil/issues) y se siguen en el [tablero Kanban](https://github.com/orgs/AMMAIA-2026/projects/3).

Columnas del tablero: Backlog, Blocked, To Do, In progress, QA, Failed QA, Done.

| Bug | Título | Caso de prueba | Issue | Estado en el Kanban |
|---|---|---|---|---|
| BUG-001 | Mensaje de error con errores gramaticales | TC-AUTH-12 | [#37](https://github.com/AMMAIA-2026/AplicacionMovil/issues/37) | Done |
| BUG-002 | Mostrar u ocultar contraseña en Login | TC-AUTH-19 | [#40](https://github.com/AMMAIA-2026/AplicacionMovil/issues/40) | Done |
| BUG-003 | Email con formato inválido en Login | TC-AUTH-17 | [#41](https://github.com/AMMAIA-2026/AplicacionMovil/issues/41) | Done |
| BUG-004 | Datos válidos y operación exitosa en Registro | TC-AUTH-01 | [#42](https://github.com/AMMAIA-2026/AplicacionMovil/issues/42) | Done |
| BUG-005 | DNI con formato inválido en Registro | TC-AUTH-10 | [#43](https://github.com/AMMAIA-2026/AplicacionMovil/issues/43) | Done |
| BUG-006 | Devolver 403 en lugar de 404 ante datos ajenos | TC-AUTH-31 | [#38](https://github.com/AMMAIA-2026/AplicacionMovil/issues/38) | Done |
| BUG-007 | Contraseña menor a 10 caracteres en Registro | TC-AUTH-04 | [#44](https://github.com/AMMAIA-2026/AplicacionMovil/issues/44) | Done |
| BUG-008 | Faltas ortográficas en Registro y Login | – | [#45](https://github.com/AMMAIA-2026/AplicacionMovil/issues/45) | Done |
| BUG-009 | Hora y fecha incorrectas en vista de contacto (admin) | – | [#46](https://github.com/AMMAIA-2026/AplicacionMovil/issues/46) | Done |
| BUG-010 | Filtro de campañas activas trae campañas futuras | TC-CAMP-43 | [#47](https://github.com/AMMAIA-2026/AplicacionMovil/issues/47) | Done |
| BUG-011 | Listas vacías no informan que están vacías | TC-ACC-01 | [#48](https://github.com/AMMAIA-2026/AplicacionMovil/issues/48) | QA |
| BUG-012 | Botón Volver mide 40 dp (mínimo 48 dp) | TC-ACC-01 | [#49](https://github.com/AMMAIA-2026/AplicacionMovil/issues/49) | QA |
| BUG-013 | Filtro Respondidos se corta con la fuente al máximo | TC-ACC-01 | [#50](https://github.com/AMMAIA-2026/AplicacionMovil/issues/50) | QA |
| BUG-014 | TalkBack no permite borrar ni corregir texto en Perfil | TC-ACC-02 | [#51](https://github.com/AMMAIA-2026/AplicacionMovil/issues/51) | QA |
| BUG-015 | TalkBack no abre el selector de fecha de nacimiento | TC-ACC-02 | [#52](https://github.com/AMMAIA-2026/AplicacionMovil/issues/52) | QA |
| BUG-016 | Los filtros no anuncian cuál está seleccionado | TC-ACC-03 | [#53](https://github.com/AMMAIA-2026/AplicacionMovil/issues/53) | QA |
| BUG-017 | Íconos de editar y eliminar miden 32 dp y se anuncian igual | TC-ACC-03 | [#54](https://github.com/AMMAIA-2026/AplicacionMovil/issues/54) | QA |
| BUG-018 | Títulos de pantalla no se anuncian como encabezado | TC-ACC-03 | [#55](https://github.com/AMMAIA-2026/AplicacionMovil/issues/55) | QA |
| BUG-019 | Contraste insuficiente en etiquetas de estado de campañas | TC-ACC-03 | [#56](https://github.com/AMMAIA-2026/AplicacionMovil/issues/56) | QA |
| BUG-020 | Gráficos del Dashboard sin descripción accesible | TC-ACC-04 | [#57](https://github.com/AMMAIA-2026/AplicacionMovil/issues/57) | QA |
| BUG-021 | Textos del Dashboard no crecen con la fuente del sistema | TC-ACC-04 | [#58](https://github.com/AMMAIA-2026/AplicacionMovil/issues/58) | Backlog |
| BUG-022 | Campos de Login y Registro no anuncian su etiqueta | TC-ACC-05 | [#59](https://github.com/AMMAIA-2026/AplicacionMovil/issues/59) | QA |
| BUG-023 | Enlaces del Login miden 19 dp de alto | TC-ACC-05 | [#60](https://github.com/AMMAIA-2026/AplicacionMovil/issues/60) | QA |
| BUG-024 | Botones de mostrar contraseña con poco contraste | TC-ACC-05 | [#61](https://github.com/AMMAIA-2026/AplicacionMovil/issues/61) | QA |
| BUG-025 | Errores de Login y Registro no identifican el campo | TC-ACC-05 | [#62](https://github.com/AMMAIA-2026/AplicacionMovil/issues/62) | QA |
| BUG-026 | Botón «Cancelar inscripción» con poco contraste | TC-ACC-06 | [#63](https://github.com/AMMAIA-2026/AplicacionMovil/issues/63) | QA |
| BUG-027 | Enlace «Contáctanos» mide 21 dp de alto | TC-ACC-07 | [#64](https://github.com/AMMAIA-2026/AplicacionMovil/issues/64) | QA |
| BUG-028 | Fechas en editar campaña solo se eligen con calendario | TC-CAMP-67 | [#65](https://github.com/AMMAIA-2026/AplicacionMovil/issues/65) | In progress |
| BUG-029 | Al deseleccionar centro de salud no se borra la ubicación | TC-CAMP-68 | [#66](https://github.com/AMMAIA-2026/AplicacionMovil/issues/66) | QA |
| BUG-030 | Al cambiar de centro de salud no se borra la ubicación anterior | TC-HEALTH-04 | [#67](https://github.com/AMMAIA-2026/AplicacionMovil/issues/67) | QA |
| BUG-031 | Falta botón «volver» entre inscriptos y detalle de campaña | TC-CAMP-63 | [#68](https://github.com/AMMAIA-2026/AplicacionMovil/issues/68) | QA |
| BUG-032 | Botones de cancelar ambiguos en el modal de cancelación | TC-CAMP-58 | [#69](https://github.com/AMMAIA-2026/AplicacionMovil/issues/69) | QA |
| BUG-033 | Falta mensaje «No se hallaron coincidencias» en filtro de campañas | TC-CAMP-62 | [#70](https://github.com/AMMAIA-2026/AplicacionMovil/issues/70) | To Do |
| BUG-034 | Refresh token anterior sigue válido tras cambiar la contraseña | TC-AUTH-44, TC-PERF-12 | #COMPLETAR | COMPLETAR |
| BUG-035 | Recuperación de contraseña solo con el email | TC-AUTH-45 | #COMPLETAR | COMPLETAR |
