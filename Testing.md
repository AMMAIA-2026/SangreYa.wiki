# Testing

Esta página reúne la estrategia, la ejecución y los resultados de las pruebas de **SangreYa – Aplicación Móvil** (Sprint 2).

**Contenido:** [Documentos](#documentos) · [Estrategia de automatización](#1-estrategia-de-automatización) · [Cómo ejecutar las pruebas](#2-cómo-ejecutar-las-pruebas) · [Resultados y evidencias](#3-resultados-y-evidencias) · [Accesibilidad](#4-accesibilidad) · [Reporte de bugs](#5-reporte-de-bugs) · [Histórico de Sprint 1](#6-documentación-histórica--sprint-1)

---

## Documentos

| Documento | Enlace |
|---|---|
| Plan de Pruebas vigente — Sprint 2 | [Plan de Pruebas de Sprint 2](https://docs.google.com/document/d/1nX0RaEZ0iS97L5eH-PgFRqjsaJ-ULC8T/edit) |
| Planilla de Test Cases | [Planilla de Test Cases](https://docs.google.com/spreadsheets/d/1ETlAcJX5BrIeJKuUAGbDvT1rjc6S3TO7/edit?gid=1419516657#gid=1419516657) |
| Requerimientos, HU y CA | [IEEE830](https://docs.google.com/document/d/17GDZtD1AhvdwksJffq-Q_G9Wtvm5zMUh/edit) |
| Trazabilidad de Testing | [Planilla: HU/RF/CA → caso → test automatizado → última ejecución → bug](https://docs.google.com/spreadsheets/d/1ETlAcJX5BrIeJKuUAGbDvT1rjc6S3TO7/edit?gid=1419516657&range=R3:AA61) |
| Evidencias automatizadas | [Carpeta `tests/` del repositorio](https://github.com/AMMAIA-2026/SangreYa/tree/develop/tests) |
| Tablero Kanban | [SangreYa – Aplicación Móvil](https://github.com/orgs/AMMAIA-2026/projects/3) |

La planilla es la referencia del número y estado de los casos. La trazabilidad utiliza los identificadores del IEEE830: columna **R** (RF/HU/CA/RNF), **A** (caso), **X** (test automatizado), **H y N** (estado y última ejecución/revisión) y **AA** (bug/Issue). Cuando no existe un criterio específico, se conserva **Sin trazabilidad explícita** junto con el vínculo funcional o no funcional disponible. **RNF-03** identifica protección de contraseñas; **RNF-04**, autenticación y expiración JWT; **RNF-10**, accesibilidad.

Los casos de seguridad integrados en esta planilla se referencian desde la sección de Ciberseguridad. La matriz de políticas y controles está integrada en el [Documento de Ciberseguridad, apartado 2](https://docs.google.com/document/d/11C92b9rvypv5KWIrl0TpGI4R-PRufRwW/edit). La matriz de trazabilidad de Testing se consulta en la planilla y reúne las columnas del requisito al caso, automatización, última ejecución y bug; el ABP no exige que sea un archivo independiente.

Las [políticas, responsables y frecuencias](https://github.com/AMMAIA-2026/SangreYa/wiki/Ciberseguridad#2-políticas-responsables-y-frecuencias) y el [documento de Ciberseguridad](https://docs.google.com/document/d/11C92b9rvypv5KWIrl0TpGI4R-PRufRwW/edit) se relacionan con los casos mediante la columna **AC**. La persona responsable de la prueba periódica puede diferir del ejecutor de la última corrida (columna M); las auditorías de seguridad y accesibilidad se informan como actividades diferentes.

---

## 1. Estrategia de automatización

| Capa | Herramienta | Tests | Casos de la planilla | Estado |
|---|---|---|---|---|
| UI instrumentada | Espresso + Screen Objects + Idling Resources | 3 flujos | TC-UI-01 a 03 | 3/3 aprobados el 12/10 |
| API | Postman + Newman | 147 requests, 1.197 aserciones | 120 casos | Ejecutadas el 07/10 |
| Integración | JUnit + MockWebServer | 5 | TC-NET-01 a 05 | 5/5 aprobadas el 09/10 |
| Unitarias | JUnit + Mockito | 24 | TC-UNIT-01 a 15 | 24/24 aprobadas el 09/10 |

La base de la pirámide son las pruebas de API: es donde viven las reglas de seguridad (autenticación, roles, permisos, límites de intentos) y donde una prueba automatizada da más valor por menos costo.

El diseño de los casos registra entradas válidas/inválidas, valores límite y variantes de condiciones. Por ejemplo, TC-AUTH-35/46 y TC-UNIT-14 cubren el límite de contraseña; TC-CAMP-23/24 y TC-INS-01/02, el de edad; y TC-CAMP-05 y TC-CONTACT-06, las decisiones por actor/permisos. Los datos, pasos, esperados y referencias HU/CA sustentan el diseño; los reportes y capturas sustentan la ejecución.

**Qué automatizamos:**

- **API (Newman):** autenticación, roles y permisos, campañas, inscripciones, perfil, contacto, centros de salud y dashboard. Las aserciones validan HTTP y contrato; las mediciones de 800 ms se registran como referencia orientativa de rendimiento, conforme al plan.
- **Unitarias (JUnit):** validadores (contraseña, perfil, campañas), mappers y ViewModels de login y perfil.
- **Integración (MockWebServer):** el cliente HTTP de la app contra un servidor simulado, para comprobar cómo la app interpreta respuestas 200, 401 y errores sin depender del backend real.
- **UI instrumentada (Espresso):** registro y login; CRUD administrativo de campañas; consulta de campaña e inscripción, con comprobaciones de persistencia y prevención de duplicados.

**Qué dejamos manual:**

- **Accesibilidad:** revisión manual con TalkBack y análisis de las capturas de Scanner, complementados por Accessibility Test Framework.
- **Navegación, logout, conservación de filtros y otras verificaciones móviles:** son automatizables; se decidió mantener manual por costo o prioridad en Sprint 2.
- **Errores desde el dispositivo:** TC-AUTH-39 y TC-CAMP-45 conservan el resultado registrado en la planilla; las variantes HTTP 500/timeout se documentan en sus comentarios. El cliente HTTP también se comprueba mediante MockWebServer.

UI Automator no aplica al alcance del build documentado en el plan vigente, sin permisos runtime ni interacción con otras apps. Appium se considera deseable.

---

## 2. Cómo ejecutar las pruebas

### Requisitos previos

| Herramienta | Versión |
|---|---|
| JDK | 17 |
| Gradle | 8.0 (incluido con el wrapper `gradlew`) |
| Android Gradle Plugin | 8.1.0-rc01, versión configurada en el proyecto |
| Android SDK | API 33 (`compileSdk` y `targetSdk`); mínimo API 24 |
| Emulador de la corrida Espresso | Pixel 3a, API 36 / Android 16 |
| Aplicación bajo prueba | SangreYa Mobile 1.0, versionCode 1 |
| Backend bajo prueba | Deploy QA: https://sangreyaispc.pythonanywhere.com/ |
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
| Resultado Espresso | [`tests/ui/espresso/junit.xml`](https://github.com/AMMAIA-2026/SangreYa/blob/develop/tests/ui/espresso/junit.xml) |
| HTML nativo de flujos críticos Espresso | [Reporte HTML de Gradle](https://github.com/AMMAIA-2026/SangreYa/blob/develop/tests/ui/espresso/html/index.html) · [Detalle de los tres métodos](https://github.com/AMMAIA-2026/SangreYa/blob/develop/tests/ui/espresso/html/com.ammaia_ispc.sangreyamobile.tests.CriticalFlowsTest.html) |
| Informe de Accesibilidad | [Informe de Accesibilidad — Sprint 2](https://github.com/AMMAIA-2026/SangreYa/blob/develop/tests/ui/Informe%20de%20Accesibilidad%20-%20SangreYa%20Android%20(Sprint%202).pdf) |
| Evidencia manual por caso | [Carpeta de evidencias](https://drive.google.com/drive/folders/17ZOg737M0Kjz431dxfRPFz92cK1aUGRw) |
| Evidencia de accesibilidad | [Carpeta de accesibilidad](https://drive.google.com/drive/folders/1JoHT-qcSNRxOHbPiSTwbTPl4SHKDl4OB) |
| Capturas de la app funcionando | [Screenshots — Sprint 2](https://drive.google.com/drive/folders/18NgPTK5_QxEZsZ94wes9vFZT2RAsgS4d) |
| Historial de ejecuciones | [GitHub Actions — CI](https://github.com/AMMAIA-2026/SangreYa/actions) · [Historial versionado de las evidencias](https://github.com/AMMAIA-2026/SangreYa/commits/develop/tests) · [Metadatos JVM](https://github.com/AMMAIA-2026/SangreYa/blob/develop/tests/jvm/reportes/ejecucion.json) |

Para ver un reporte HTML, descargarlo o clonar el repositorio y abrirlo en el navegador.

El HTML nativo de Espresso se generó con `TestReport` de Android Gradle Plugin a partir de la ejecución registrada del 12/10 y se publicó mediante [PR #195](https://github.com/AMMAIA-2026/SangreYa/pull/195), mergeada a `develop`. Su resumen conserva 3 aprobados, 0 fallos y 0 omitidos. GitHub Actions muestra la CI del proyecto; las corridas manuales de Newman/Espresso y sus antecedentes se documentan en los reportes versionados y en la columna AD de la planilla.

### Resultados de las pruebas automatizadas

| Suite | Fecha | Resultado |
|---|---|---|
| JUnit + MockWebServer | 09/10/2026 | 29/29 aprobadas en debug y 29/29 en release. Cobertura: 7,48 % de líneas y 9,59 % de ramas. |
| Newman | 07/10/2026 | 1.197 aserciones: 1.160 aprobadas y 37 fallidas. 32 son por superar los 800 ms; las 5 restantes corresponden a BUG-034 y BUG-035. |
| Espresso | 12/10/2026 | 3 flujos aprobados; 0 fallos y 0 omitidos. Registro/login, CRUD de campañas y consulta/inscripción. |

### Resultados por módulo (planilla de casos)

Conteo vigente de la planilla: 221 casos. Las pruebas de API se corrieron el 07/10, las unitarias y de integración el 09/10, y los tres flujos Espresso el 12/10. Cada caso conserva su fecha y resultado documentados.

| Módulo | Casos | PASS | FAIL | NOT RUN | BLOCKED | N/A |
|---|---|---|---|---|---|---|
| Auth | 58 | 54 | 2 | 0 | 0 | 2 |
| Campañas | 40 | 38 | 1 | 1 | 0 | 0 |
| Contacto | 23 | 23 | 0 | 0 | 0 | 0 |
| Perfil Usuario | 26 | 23 | 1 | 2 | 0 | 0 |
| Centros de Salud | 6 | 4 | 1 | 0 | 1 | 0 |
| Inscripciones | 48 | 47 | 0 | 1 | 0 | 0 |
| Dashboard | 13 | 12 | 0 | 0 | 1 | 0 |
| Accesibilidad | 7 | 1 | 6 | 0 | 0 | 0 |
| **Total** | **221** | **202** | **11** | **4** | **2** | **2** |

- Los estados registrados incluyen **213 de los 219 casos aplicables en PASS/FAIL (97,3 %)**.
- De los casos con resultado PASS/FAIL, **202 están PASS (94,8 %)**.
- **NOT RUN y BLOCKED** son estados admitidos y justificados; se informan por separado y no se contabilizan como PASS. Los casos corregidos sin retest conservan su último estado documentado.
- Los 2 casos N/A (TC-AUTH-11 y 13) corresponden al grupo sanguíneo, un requisito que se retiró.

### Casos fallidos y su bug

| Caso | Qué falló | Bug |
|---|---|---|
| TC-AUTH-44 | El refresh token anterior sigue válido después del cambio de contraseña; severidad Media | BUG-034 |
| TC-PERF-12 | Mismo resultado en el cambio de contraseña desde el perfil; severidad Media | BUG-034 |
| TC-AUTH-45 | Recuperación por email; alcance académico aceptado y conversado con las docentes | BUG-035 |
| TC-CAMP-68 | Al quitar el centro de salud se mantiene su dirección | BUG-029|
| TC-HEALTH-04 | Al cambiar de centro de salud se mantiene la dirección del anterior |BUG-030|
| TC-ACC-01 a 05 y TC-ACC-07 | Hallazgos de accesibilidad corregidos, pendientes de retest; se conserva FAIL | BUG-011 a BUG-025 y BUG-027 |

### Análisis

- **Pruebas de seguridad integradas.** La planilla conserva los resultados de acceso, roles, hash de contraseñas, inyección SQL y límite de intentos. TC-AUTH-44 y TC-PERF-12 mantienen FAIL y severidad Media; TC-AUTH-45 corresponde al alcance académico acordado. La documentación de políticas pertenece a Ciberseguridad.
- **Rendimiento.** 32 aserciones de Newman cumplieron lo funcional pero superaron el límite de 800 ms (tardaron entre 1,1 y 3 segundos). Lo atribuimos al servidor de prueba gratuito y queda como observación.
- **Accesibilidad.** 6 FAIL pendientes de retest y 1 PASS (TC-ACC-06), cuyo resultado documenta conformidad; 17 bugs registrados (ver [sección 4](#4-accesibilidad)).
- **Automatización.** Pasaron los 24 métodos unitarios, las 5 pruebas de integración y los 3 flujos Espresso. La cobertura JVM es global: 7,48 % de líneas y 9,59 % de ramas; la ejecución instrumentada se informa por separado.
- **Limitaciones.** No se pudieron simular errores HTTP 500 ni timeout desde el dispositivo (TC-AUTH-39 y TC-CAMP-45). Falta una campaña con centro de salud o cupo vacío para TC-CAMP-47 y TC-HEALTH-05.

### Pendientes

- **Sin ejecutar:** TC-CAMP-48 y 60, TC-PERF-20 y 21.
- **Bloqueados:** TC-HEALTH-05 (falta dato de prueba) y TC-DASH-05 (requiere base vacía).
- **Retest de accesibilidad pendiente:** TC-ACC-01 a 05 y TC-ACC-07, que conservan FAIL.

**Situación actual de gestión:** la consulta del tablero del 13/10/2026 ubica BUG-001 a BUG-033 en **Done** y BUG-034/035 en **Backlog**. Las Issues #52 y #67 están **abiertas**, aunque sus tarjetas están en Done. No se realizarán nuevos retests de esos hallazgos en Sprint 2; TC-ACC-02 y TC-HEALTH-04 conservan sus últimos resultados registrados. Estado de tablero, estado de Issue y resultado de prueba se informan por separado.



---

## 4. Accesibilidad

- Issues: [issues con la etiqueta `accesibilidad`](https://github.com/AMMAIA-2026/AplicacionMovil/issues?q=label%3Aaccesibilidad)
- Informe: [Informe de Accesibilidad — Sprint 2](https://github.com/AMMAIA-2026/SangreYa/blob/develop/tests/ui/Informe%20de%20Accesibilidad%20-%20SangreYa%20Android%20(Sprint%202).pdf)
- Capturas: [carpeta de evidencias de accesibilidad](https://drive.google.com/drive/folders/1JoHT-qcSNRxOHbPiSTwbTPl4SHKDl4OB)

Se registraron 17 bugs de accesibilidad (BUG-011 a BUG-027). Los principales problemas son áreas táctiles menores a 48 dp, contraste insuficiente, campos y filtros que TalkBack no anuncia correctamente y textos que no crecen con la fuente del sistema. La planilla conserva sus últimos resultados, con 6 FAIL y TC-ACC-06 en PASS. La severidad de cada caso FAIL se toma del hallazgo de mayor impacto entre sus Issues asociados. Los 17 bugs están en Done en el tablero consultado, mientras sus Issues permanecen abiertas; ese estado de gestión no representa una nueva ejecución. La suite y la consolidación de la auditoría de accesibilidad se centralizan en su responsable, conforme al Plan de Pruebas, y los aportes individuales de diseño/automatización se registran por separado.

---

## 5. Reporte de bugs

Los bugs se registran como issues en el repo [AplicacionMovil](https://github.com/AMMAIA-2026/AplicacionMovil/issues) y se siguen en el [tablero Kanban](https://github.com/orgs/AMMAIA-2026/projects/3).

Columnas del tablero: Backlog, Blocked, To Do, In progress, QA, Failed QA, Done.

Consulta completa del tablero público del **13/10/2026**: 92 elementos cargados. Las columnas siguientes reproducen el campo Status del Project y el estado de la Issue por separado; el resultado de prueba se consulta en TestCases.

| Bug | Título | Caso de prueba | Issue | Estado Kanban | Estado Issue |
|---|---|---|---|---|---|
| BUG-001 | Mensaje de error con errores gramaticales | TC-AUTH-12 | [#37](https://github.com/AMMAIA-2026/AplicacionMovil/issues/37) | Done | Cerrada |
| BUG-002 | Mostrar u ocultar contraseña en Login | TC-AUTH-19 | [#40](https://github.com/AMMAIA-2026/AplicacionMovil/issues/40) | Done | Cerrada |
| BUG-003 | Email con formato inválido en Login | TC-AUTH-17 | [#41](https://github.com/AMMAIA-2026/AplicacionMovil/issues/41) | Done | Cerrada |
| BUG-004 | Datos válidos y operación exitosa en Registro | TC-AUTH-01 | [#42](https://github.com/AMMAIA-2026/AplicacionMovil/issues/42) | Done | Cerrada |
| BUG-005 | DNI con formato inválido en Registro | TC-AUTH-10 | [#43](https://github.com/AMMAIA-2026/AplicacionMovil/issues/43) | Done | Cerrada |
| BUG-006 | Devolver 403 en lugar de 404 ante datos ajenos | TC-AUTH-31 | [#38](https://github.com/AMMAIA-2026/AplicacionMovil/issues/38) | Done | Cerrada |
| BUG-007 | Contraseña menor a 10 caracteres en Registro | TC-AUTH-04 | [#44](https://github.com/AMMAIA-2026/AplicacionMovil/issues/44) | Done | Cerrada |
| BUG-008 | Faltas ortográficas en Registro y Login | – | [#45](https://github.com/AMMAIA-2026/AplicacionMovil/issues/45) | Done | Cerrada |
| BUG-009 | Hora y fecha incorrectas en vista de contacto (admin) | – | [#46](https://github.com/AMMAIA-2026/AplicacionMovil/issues/46) | Done | Cerrada |
| BUG-010 | Filtro de campañas activas trae campañas futuras | TC-CAMP-43 | [#47](https://github.com/AMMAIA-2026/AplicacionMovil/issues/47) | Done | Cerrada |
| BUG-011 | Listas vacías no informan que están vacías | TC-ACC-01 | [#48](https://github.com/AMMAIA-2026/AplicacionMovil/issues/48) | Done | Abierta |
| BUG-012 | Botón Volver mide 40 dp (mínimo 48 dp) | TC-ACC-01 | [#49](https://github.com/AMMAIA-2026/AplicacionMovil/issues/49) | Done | Abierta |
| BUG-013 | Filtro Respondidos se corta con la fuente al máximo | TC-ACC-01 | [#50](https://github.com/AMMAIA-2026/AplicacionMovil/issues/50) | Done | Abierta |
| BUG-014 | TalkBack no permite borrar ni corregir texto en Perfil | TC-ACC-02 | [#51](https://github.com/AMMAIA-2026/AplicacionMovil/issues/51) | Done | Abierta |
| BUG-015 | TalkBack no abre el selector de fecha de nacimiento | TC-ACC-02 | [#52](https://github.com/AMMAIA-2026/AplicacionMovil/issues/52) | Done | Abierta |
| BUG-016 | Los filtros no anuncian cuál está seleccionado | TC-ACC-03 | [#53](https://github.com/AMMAIA-2026/AplicacionMovil/issues/53) | Done | Abierta |
| BUG-017 | Íconos de editar y eliminar miden 32 dp y se anuncian igual | TC-ACC-03 | [#54](https://github.com/AMMAIA-2026/AplicacionMovil/issues/54) | Done | Abierta |
| BUG-018 | Títulos de pantalla no se anuncian como encabezado | TC-ACC-03 | [#55](https://github.com/AMMAIA-2026/AplicacionMovil/issues/55) | Done | Abierta |
| BUG-019 | Contraste insuficiente en etiquetas de estado de campañas | TC-ACC-03 | [#56](https://github.com/AMMAIA-2026/AplicacionMovil/issues/56) | Done | Abierta |
| BUG-020 | Gráficos del Dashboard sin descripción accesible | TC-ACC-04 | [#57](https://github.com/AMMAIA-2026/AplicacionMovil/issues/57) | Done | Abierta |
| BUG-021 | Textos del Dashboard no crecen con la fuente del sistema | TC-ACC-04 | [#58](https://github.com/AMMAIA-2026/AplicacionMovil/issues/58) | Done | Abierta |
| BUG-022 | Campos de Login y Registro no anuncian su etiqueta | TC-ACC-05 | [#59](https://github.com/AMMAIA-2026/AplicacionMovil/issues/59) | Done | Abierta |
| BUG-023 | Enlaces del Login miden 19 dp de alto | TC-ACC-05 | [#60](https://github.com/AMMAIA-2026/AplicacionMovil/issues/60) | Done | Abierta |
| BUG-024 | Botones de mostrar contraseña con poco contraste | TC-ACC-05 | [#61](https://github.com/AMMAIA-2026/AplicacionMovil/issues/61) | Done | Abierta |
| BUG-025 | Errores de Login y Registro no identifican el campo | TC-ACC-05 | [#62](https://github.com/AMMAIA-2026/AplicacionMovil/issues/62) | Done | Abierta |
| BUG-026 | Botón «Cancelar inscripción» con poco contraste | TC-ACC-06 | [#63](https://github.com/AMMAIA-2026/AplicacionMovil/issues/63) | Done | Abierta |
| BUG-027 | Enlace «Contáctanos» mide 21 dp de alto | TC-ACC-07 | [#64](https://github.com/AMMAIA-2026/AplicacionMovil/issues/64) | Done | Abierta |
| BUG-028 | Fechas en editar campaña solo se eligen con calendario | TC-CAMP-67 | [#65](https://github.com/AMMAIA-2026/AplicacionMovil/issues/65) | Done | Abierta |
| BUG-029 | Al deseleccionar centro de salud no se borra la ubicación | TC-CAMP-68 | [#66](https://github.com/AMMAIA-2026/AplicacionMovil/issues/66) | Done | Abierta |
| BUG-030 | Al cambiar de centro de salud no se borra la ubicación anterior | TC-HEALTH-04 | [#67](https://github.com/AMMAIA-2026/AplicacionMovil/issues/67) | Done | Abierta |
| BUG-031 | Falta botón «volver» entre inscriptos y detalle de campaña | TC-CAMP-63 | [#68](https://github.com/AMMAIA-2026/AplicacionMovil/issues/68) | Done | Abierta |
| BUG-032 | Botones de cancelar ambiguos en el modal de cancelación | TC-CAMP-58 | [#69](https://github.com/AMMAIA-2026/AplicacionMovil/issues/69) | Done | Abierta |
| BUG-033 | Falta mensaje «No se hallaron coincidencias» en filtro de campañas | TC-CAMP-62 | [#70](https://github.com/AMMAIA-2026/AplicacionMovil/issues/70) | Done | Abierta |
| BUG-034 | Refresh token anterior aceptado después del cambio de contraseña | TC-AUTH-44, TC-PERF-12 | [#71](https://github.com/AMMAIA-2026/AplicacionMovil/issues/71) | Backlog | Abierta |
| BUG-035 | Recuperación por email, alcance académico aceptado | TC-AUTH-45 | [#72](https://github.com/AMMAIA-2026/AplicacionMovil/issues/72) | Backlog | Abierta |

---

## 6. Documentación histórica — Sprint 1

Los siguientes documentos corresponden a Sprint 1 y se conservan únicamente como antecedentes. El plan vigente de Sprint 2 y los estados actuales de los casos se consultan en [Documentos](#documentos).

| Documento histórico | Enlace |
|---|---|
| Plan de Pruebas de Sprint 1 | [Plan inicial — Sprint 1](https://docs.google.com/document/d/1SqHZRMvFp_QdhtwCAcLgEbuwzHjJbNr_K6naIi4p_ME/edit?tab=t.0) |
| Planilla de TestCases de Sprint 1 | [Planilla anterior — Sprint 1](https://docs.google.com/spreadsheets/d/1If1C-w9rYqVhN3Flv_mYiHqNhupkBMgO/edit?usp=sharing&ouid=110994530837453167663&rtpof=true&sd=true) |
