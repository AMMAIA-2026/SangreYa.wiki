# Testing

Esta página reúne la estrategia, la ejecución y los resultados de las pruebas de **SangreYa – Aplicación Móvil** (Sprint 2).

**Contenido:** [Documentos](#documentos) · [Estrategia de automatización](#1-estrategia-de-automatización) · [Cómo ejecutar las pruebas](#2-cómo-ejecutar-las-pruebas) · [Resultados y evidencias](#3-resultados-y-evidencias) · [Accesibilidad](#4-accesibilidad) · [Reporte de bugs](#5-reporte-de-bugs) · [Histórico de Sprint 1](#6-documentación-histórica--sprint-1) · [Reproducibilidad y criterios de verificación](#7-reproducibilidad-y-criterios-de-verificación)

---

## Documentos

| Documento | Enlace |
|---|---|
| Plan de Pruebas vigente — Sprint 2 | [Plan de Pruebas de Sprint 2](https://docs.google.com/document/d/1nX0RaEZ0iS97L5eH-PgFRqjsaJ-ULC8T/edit) |
| Planilla de Test Cases | [Planilla de Test Cases](https://docs.google.com/spreadsheets/d/1ETlAcJX5BrIeJKuUAGbDvT1rjc6S3TO7/edit?gid=1419516657#gid=1419516657) |
| Requerimientos, HU, CA y Sprint Backlog | [IEEE830 vigente](https://docs.google.com/document/d/1lo2YI6ZWAAM3bIxZ0SA_7kyJtbQXkogg/edit) |
| Trazabilidad de Testing | [Planilla: HU/RF/CA → caso → test automatizado → última ejecución → bug](https://docs.google.com/spreadsheets/d/1ETlAcJX5BrIeJKuUAGbDvT1rjc6S3TO7/edit?gid=1419516657&range=R3:AA61) |
| Evidencias automatizadas | [Carpeta `tests/` del repositorio](https://github.com/AMMAIA-2026/SangreYa/tree/develop/tests) |
| Tablero Kanban | [SangreYa – Aplicación Móvil](https://github.com/orgs/AMMAIA-2026/projects/3) |
| Milestone Sprint 2 | [Sprint 2 — SangreYa](https://github.com/AMMAIA-2026/SangreYa/milestone/2) |

La planilla es la referencia del número y estado de los casos. La trazabilidad utiliza los identificadores del IEEE830: columna **R** (RF/HU/CA/RNF), **A** (caso), **X** (test automatizado), **H y N** (estado y última ejecución/revisión) y **AA** (bug/Issue). Cuando no existe un criterio específico, se conserva **Sin trazabilidad explícita** junto con el vínculo funcional o no funcional disponible. **RNF-03** identifica protección de contraseñas; **RNF-04**, autenticación y expiración JWT; **RNF-10**, accesibilidad.

Los casos de seguridad integrados en esta planilla se referencian desde la sección de Ciberseguridad. La matriz de políticas y controles está integrada en el [Documento de Ciberseguridad, apartado 2](https://docs.google.com/document/d/11C92b9rvypv5KWIrl0TpGI4R-PRufRwW/edit). La matriz de trazabilidad de Testing se consulta en la planilla y reúne las columnas del requisito al caso, automatización, última ejecución y bug; el ABP no exige que sea un archivo independiente.

Las [políticas, responsables y frecuencias](https://github.com/AMMAIA-2026/SangreYa/wiki/Ciberseguridad#2-políticas-responsables-y-frecuencias) y el [documento de Ciberseguridad](https://docs.google.com/document/d/11C92b9rvypv5KWIrl0TpGI4R-PRufRwW/edit) se relacionan con los casos mediante la columna **AC**. La persona responsable de la prueba periódica puede diferir del ejecutor de la última corrida (columna M); las auditorías de seguridad y accesibilidad se informan como actividades diferentes.

---

## 1. Estrategia de automatización

| Capa | Herramienta | Tests | Casos de la planilla | Estado |
|---|---|---|---|---|
| UI instrumentada | Espresso + Screen Objects + Idling Resources | 3 flujos | TC-UI-01 a 03 | 3/3 aprobados el 12/10 |
| API | Postman + Newman | 147 suites de requests, 1.197 aserciones | 120 casos | Última ejecución documentada: 07/10/2026 |
| Integración | JUnit + MockWebServer | 5 | TC-NET-01 a 05 | 5/5 aprobadas el 09/10 |
| Unitarias | JUnit + Mockito | 24 | TC-UNIT-01 a 15 | 24/24 aprobadas el 09/10 |

La tabla registra las corridas históricas de Sprint 2, no el inventario actual de métodos. Las reglas del backend se comprueban mediante API; los validadores, ViewModels y el cliente HTTP se aíslan con JUnit/Mockito/MockWebServer. No se equipara la colección contra Deploy QA con una suite hermética. Los conteos actuales y la ampliación de cobertura se distinguen en la [sección 7](#7-reproducibilidad-y-criterios-de-verificación).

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
| Node.js, Newman y reporter HTML | `npm install -g newman newman-reporter-html` |
| Python 3 | Para la limpieza de datos de Newman |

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

---

## 3. Resultados y evidencias

### Enlaces

| Evidencia | Enlace |
|---|---|
| Reporte JUnit (debug, release y cobertura) | [Vista legible en esta página](#junit-y-mockwebserver) · [Archivos originales](https://github.com/AMMAIA-2026/SangreYa/tree/develop/tests/jvm/reportes) |
| Resumen de la corrida JUnit | [`resumen.md`](https://github.com/AMMAIA-2026/SangreYa/blob/develop/tests/jvm/reportes/resumen.md) |
| Reporte Newman (HTML y JUnit XML) | [Vista legible en esta página](#newman) · [Archivos originales](https://github.com/AMMAIA-2026/SangreYa/tree/develop/tests/api/Newman/reportes) |
| Resultado Espresso | [Vista legible por flujo en esta página](#espresso) · [JUnit XML](https://github.com/AMMAIA-2026/SangreYa/blob/develop/tests/ui/espresso/junit.xml) |
| HTML nativo de flujos críticos Espresso | [Reporte HTML de Gradle](https://github.com/AMMAIA-2026/SangreYa/blob/develop/tests/ui/espresso/html/index.html) · [Detalle de los tres métodos](https://github.com/AMMAIA-2026/SangreYa/blob/develop/tests/ui/espresso/html/com.ammaia_ispc.sangreyamobile.tests.CriticalFlowsTest.html) |
| Informe de Accesibilidad | [Informe de Accesibilidad — Sprint 2](https://github.com/AMMAIA-2026/SangreYa/blob/develop/tests/ui/Informe%20de%20Accesibilidad%20-%20SangreYa%20Android%20(Sprint%202).pdf) |
| Evidencia manual por caso | [Carpeta de evidencias](https://drive.google.com/drive/folders/17ZOg737M0Kjz431dxfRPFz92cK1aUGRw) |
| Evidencia de accesibilidad | [Carpeta de accesibilidad](https://drive.google.com/drive/folders/1JoHT-qcSNRxOHbPiSTwbTPl4SHKDl4OB) |
| Capturas de la app funcionando | [Screenshots — Sprint 2](https://drive.google.com/drive/folders/18NgPTK5_QxEZsZ94wes9vFZT2RAsgS4d) |
| Historial de ejecuciones | [GitHub Actions — CI](https://github.com/AMMAIA-2026/SangreYa/actions) · [Historial versionado de las evidencias](https://github.com/AMMAIA-2026/SangreYa/commits/develop/tests) · [Metadatos JVM](https://github.com/AMMAIA-2026/SangreYa/blob/develop/tests/jvm/reportes/ejecucion.json) |

Las tablas siguientes presentan los resultados de las corridas referenciadas en la planilla vigente: resumen, cobertura y detalle de los flujos críticos. Se pueden revisar directamente en la Wiki; para Newman se utiliza el JUnit XML que respalda los resultados por caso. Para abrir los HTML completos con su formato y navegación, descargar el repositorio como ZIP desde **Code → Download ZIP**, extraerlo y abrir `tests/jvm/reportes/indice.html`, `tests/api/Newman/reportes/reporte.html` o `tests/ui/espresso/html/index.html`, conservando sus carpetas CSS/JS. GitHub muestra esos archivos HTML como código fuente.

El HTML nativo de Espresso se generó con `TestReport` de Android Gradle Plugin a partir de la ejecución registrada del 12/10 y se publicó mediante [PR #195](https://github.com/AMMAIA-2026/SangreYa/pull/195), mergeada a `develop`. Su resumen conserva 3 aprobados, 0 fallos y 0 omitidos. GitHub Actions muestra la CI del proyecto; las corridas manuales de Newman/Espresso y sus antecedentes se documentan en los reportes versionados y en la columna AD de la planilla.

### Resultados de las pruebas automatizadas

| Suite | Fecha | Resultado |
|---|---|---|
| JUnit + MockWebServer | 09/10/2026 | 29/29 aprobadas en debug y 29/29 en release. Cobertura: 7,48 % de líneas y 9,59 % de ramas. |
| Newman | 07/10/2026 | 1.197 aserciones: 1.160 aprobadas y 37 fallidas. 32 son por superar los 800 ms; las 5 restantes corresponden a BUG-034 y BUG-035. |
| Espresso | 12/10/2026 | 3 flujos aprobados; 0 fallos y 0 omitidos. Registro/login, CRUD de campañas y consulta/inscripción. |

#### JUnit y MockWebServer

Ejecución del **09/10/2026**, correspondiente a **20 casos y 29 métodos**. Los totales del HTML de Gradle son:

| Variante | Tests | Aprobados | Fallos | Omitidos | Duración | Éxito |
|---|---|---|---|---|---|---|
| Debug | 29 | 29 | 0 | 0 | 3,117 s | 100 % |
| Release | 29 | 29 | 0 | 0 | 3,070 s | 100 % |

En cada variante se ejecutaron **24 métodos unitarios** y **5 con MockWebServer**. Los casos TC-UNIT-01 a 13 tienen un método cada uno; TC-UNIT-14 tiene ocho y TC-UNIT-15 tiene tres. Los cinco casos TC-NET tienen un método cada uno. Todos aprobaron en debug y release.

| Cobertura JaCoCo debug | Cubiertos / total | Porcentaje |
|---|---|---|
| Líneas | 235 / 3.140 | 7,48 % |
| Ramas | 101 / 1.053 | 9,59 % |

La cobertura es global sobre las clases de producción compiladas en debug, incluidas las Activities y el código no ejercitado; no es cobertura aislada por caso. El [resumen por los 20 casos](https://github.com/AMMAIA-2026/SangreYa/blob/develop/tests/jvm/reportes/resumen.md) también se puede leer online.

#### Newman

La **última ejecución documentada de Newman es del 07/10/2026** y corresponde a los **120 casos automatizados de API de la planilla vigente**. El [JUnit XML de esa corrida](https://github.com/AMMAIA-2026/SangreYa/blob/develop/tests/api/Newman/reportes/junit.xml) respalda sus resultados por caso:

| Medida | Resultado |
|---|---|
| Casos de la planilla | 120 |
| Suites de requests en el XML | 147 |
| Aserciones ejecutadas | 1.197 |
| Aserciones aprobadas | 1.160 |
| Aserciones fallidas | 37 |
| Fallos por superar la referencia de 800 ms | 32 |
| Otros fallos funcionales/de seguridad | 5 |

Los cinco fallos funcionales/de seguridad se distribuyen así:

| Caso | Aserciones fallidas | Resultado observado | Seguimiento |
|---|---|---|---|
| TC-AUTH-44 | 2 | El refresh anterior al cambio de contraseña sigue aceptado: HTTP 200 en lugar de 401 y contrato de rechazo incumplido. | BUG-034 |
| TC-PERF-12 | 2 | El refresh anterior al cambio de contraseña desde Perfil sigue aceptado: HTTP 200 en lugar de 401 y contrato de rechazo incumplido. | BUG-034 |
| TC-AUTH-45 | 1 | Se puede cambiar la contraseña sin demostrar posesión del correo; alcance académico aceptado. | BUG-035 |

El XML permite consultar las aserciones y sus mensajes originales asociados a los casos. El [HTML publicado](https://github.com/AMMAIA-2026/SangreYa/blob/develop/tests/api/Newman/reportes/reporte.html) permite abrir el detalle visual por request siguiendo las instrucciones de descarga indicadas arriba.

#### Espresso

Ejecución instrumentada del **12/10/2026** en **Pixel 3a, Android 16 / API 36**. El HTML de Gradle informa **3 tests, 0 fallos, 0 omitidos y 100 % de éxito**, con duración total de **1 min 17,50 s**.

| Caso | Flujo | Método | Resultado | Duración |
|---|---|---|---|---|
| TC-UI-01 | Registro e inicio de sesión | `tcUI01_registerAndLogin` | PASS | 25,535 s |
| TC-UI-02 | CRUD administrativo de campañas | `tcUI02_adminCampaignCrud` | PASS | 28,997 s |
| TC-UI-03 | Consulta de campaña e inscripción | `tcUI03_consultAndEnroll` | PASS | 22,972 s |

El HTML fue generado el 13/10 a partir del [XML de la ejecución del 12/10](https://github.com/AMMAIA-2026/SangreYa/blob/develop/tests/ui/espresso/junit.xml); la fecha de generación no representa una nueva corrida.

### Resultados por módulo (planilla de casos)

Conteo vigente de la planilla: 221 casos. La última ejecución documentada de API con Newman es del 07/10/2026; las corridas JVM y los tres flujos Espresso registrados en estos reportes son del 09/10 y del 12/10, respectivamente. Cada caso conserva su fecha y resultado documentados.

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

**Situación actual de gestión:** la consulta del tablero del 13/10/2026 ubica BUG-001 a BUG-033 en **Done** y BUG-034/035 en **Backlog**. El Kanban es la referencia de gestión. No se realizarán nuevos retests de esos hallazgos en Sprint 2; TC-ACC-02 y TC-HEALTH-04 conservan sus últimos resultados registrados. El estado de gestión y el resultado de prueba se informan por separado.



---

## 4. Accesibilidad

- Issues: [issues con la etiqueta `accesibilidad`](https://github.com/AMMAIA-2026/AplicacionMovil/issues?q=label%3Aaccesibilidad)
- Informe: [Informe de Accesibilidad — Sprint 2](https://github.com/AMMAIA-2026/SangreYa/blob/develop/tests/ui/Informe%20de%20Accesibilidad%20-%20SangreYa%20Android%20(Sprint%202).pdf)
- Capturas: [carpeta de evidencias de accesibilidad](https://drive.google.com/drive/folders/1JoHT-qcSNRxOHbPiSTwbTPl4SHKDl4OB)

Se registraron 17 bugs de accesibilidad (BUG-011 a BUG-027). Los principales problemas son áreas táctiles menores a 48 dp, contraste insuficiente, campos y filtros que TalkBack no anuncia correctamente y textos que no crecen con la fuente del sistema. La planilla conserva sus últimos resultados, con 6 FAIL y TC-ACC-06 en PASS. La severidad de cada caso FAIL se toma del hallazgo de mayor impacto entre sus Issues asociados. Los 17 bugs están en Done en el tablero consultado; ese estado de gestión no representa una nueva ejecución. La suite y la consolidación de la auditoría de accesibilidad se centralizan en Melina Belén Bruvera, conforme al Plan de Pruebas, y los aportes individuales de diseño/automatización se registran por separado.

---

## 5. Reporte de bugs

Los bugs se registran como issues en el repo [AplicacionMovil](https://github.com/AMMAIA-2026/AplicacionMovil/issues) y se siguen en el [tablero Kanban](https://github.com/orgs/AMMAIA-2026/projects/3).

Columnas del tablero: Backlog, Blocked, To Do, In progress, QA, Failed QA, Done.

Consulta completa del tablero público del **13/10/2026**: 92 elementos cargados. La columna de gestión reproduce el campo Status del Project; el resultado de prueba se consulta en TestCases.

| Bug | Título | Caso de prueba | Issue | Estado Kanban |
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
| BUG-011 | Listas vacías no informan que están vacías | TC-ACC-01 | [#48](https://github.com/AMMAIA-2026/AplicacionMovil/issues/48) | Done |
| BUG-012 | Botón Volver mide 40 dp (mínimo 48 dp) | TC-ACC-01 | [#49](https://github.com/AMMAIA-2026/AplicacionMovil/issues/49) | Done |
| BUG-013 | Filtro Respondidos se corta con la fuente al máximo | TC-ACC-01 | [#50](https://github.com/AMMAIA-2026/AplicacionMovil/issues/50) | Done |
| BUG-014 | TalkBack no permite borrar ni corregir texto en Perfil | TC-ACC-02 | [#51](https://github.com/AMMAIA-2026/AplicacionMovil/issues/51) | Done |
| BUG-015 | TalkBack no abre el selector de fecha de nacimiento | TC-ACC-02 | [#52](https://github.com/AMMAIA-2026/AplicacionMovil/issues/52) | Done |
| BUG-016 | Los filtros no anuncian cuál está seleccionado | TC-ACC-03 | [#53](https://github.com/AMMAIA-2026/AplicacionMovil/issues/53) | Done |
| BUG-017 | Íconos de editar y eliminar miden 32 dp y se anuncian igual | TC-ACC-03 | [#54](https://github.com/AMMAIA-2026/AplicacionMovil/issues/54) | Done |
| BUG-018 | Títulos de pantalla no se anuncian como encabezado | TC-ACC-03 | [#55](https://github.com/AMMAIA-2026/AplicacionMovil/issues/55) | Done |
| BUG-019 | Contraste insuficiente en etiquetas de estado de campañas | TC-ACC-03 | [#56](https://github.com/AMMAIA-2026/AplicacionMovil/issues/56) | Done |
| BUG-020 | Gráficos del Dashboard sin descripción accesible | TC-ACC-04 | [#57](https://github.com/AMMAIA-2026/AplicacionMovil/issues/57) | Done |
| BUG-021 | Textos del Dashboard no crecen con la fuente del sistema | TC-ACC-04 | [#58](https://github.com/AMMAIA-2026/AplicacionMovil/issues/58) | Done |
| BUG-022 | Campos de Login y Registro no anuncian su etiqueta | TC-ACC-05 | [#59](https://github.com/AMMAIA-2026/AplicacionMovil/issues/59) | Done |
| BUG-023 | Enlaces del Login miden 19 dp de alto | TC-ACC-05 | [#60](https://github.com/AMMAIA-2026/AplicacionMovil/issues/60) | Done |
| BUG-024 | Botones de mostrar contraseña con poco contraste | TC-ACC-05 | [#61](https://github.com/AMMAIA-2026/AplicacionMovil/issues/61) | Done |
| BUG-025 | Errores de Login y Registro no identifican el campo | TC-ACC-05 | [#62](https://github.com/AMMAIA-2026/AplicacionMovil/issues/62) | Done |
| BUG-026 | Botón «Cancelar inscripción» con poco contraste | TC-ACC-06 | [#63](https://github.com/AMMAIA-2026/AplicacionMovil/issues/63) | Done |
| BUG-027 | Enlace «Contáctanos» mide 21 dp de alto | TC-ACC-07 | [#64](https://github.com/AMMAIA-2026/AplicacionMovil/issues/64) | Done |
| BUG-028 | Fechas en editar campaña solo se eligen con calendario | TC-CAMP-67 | [#65](https://github.com/AMMAIA-2026/AplicacionMovil/issues/65) | Done |
| BUG-029 | Al deseleccionar centro de salud no se borra la ubicación | TC-CAMP-68 | [#66](https://github.com/AMMAIA-2026/AplicacionMovil/issues/66) | Done |
| BUG-030 | Al cambiar de centro de salud no se borra la ubicación anterior | TC-HEALTH-04 | [#67](https://github.com/AMMAIA-2026/AplicacionMovil/issues/67) | Done |
| BUG-031 | Falta botón «volver» entre inscriptos y detalle de campaña | TC-CAMP-63 | [#68](https://github.com/AMMAIA-2026/AplicacionMovil/issues/68) | Done |
| BUG-032 | Botones de cancelar ambiguos en el modal de cancelación | TC-CAMP-58 | [#69](https://github.com/AMMAIA-2026/AplicacionMovil/issues/69) | Done |
| BUG-033 | Falta mensaje «No se hallaron coincidencias» en filtro de campañas | TC-CAMP-62 | [#70](https://github.com/AMMAIA-2026/AplicacionMovil/issues/70) | Done |
| BUG-034 | Refresh token anterior aceptado después del cambio de contraseña | TC-AUTH-44, TC-PERF-12 | [#71](https://github.com/AMMAIA-2026/AplicacionMovil/issues/71) | Backlog |
| BUG-035 | Recuperación por email, alcance académico aceptado | TC-AUTH-45 | [#72](https://github.com/AMMAIA-2026/AplicacionMovil/issues/72) | Backlog |

---

## 6. Documentación histórica — Sprint 1

Los siguientes documentos corresponden a Sprint 1 y se conservan únicamente como antecedentes. El plan vigente de Sprint 2 y los estados actuales de los casos se consultan en [Documentos](#documentos).

| Documento histórico | Enlace |
|---|---|
| Plan de Pruebas de Sprint 1 | [Plan inicial — Sprint 1](https://docs.google.com/document/d/1SqHZRMvFp_QdhtwCAcLgEbuwzHjJbNr_K6naIi4p_ME/edit?tab=t.0) |
| Planilla de TestCases de Sprint 1 | [Planilla anterior — Sprint 1](https://docs.google.com/spreadsheets/d/1If1C-w9rYqVhN3Flv_mYiHqNhupkBMgO/edit?usp=sharing&ouid=110994530837453167663&rtpof=true&sd=true) |

---

## 7. Reproducibilidad y criterios de verificación

Segmento incorporado el **22/10/2026** para completar las instrucciones y distinguir
inventario, inspección y ejecución. Las corridas de Sprint 2 y los estados de la
planilla se conservan con sus fechas y referencias originales.

### 7.1. Preparar y levantar el emulador

1. Instalar Android Studio y seleccionar **JDK 17** para Gradle. Verificar `java -version`
   y `gradlew --version`. Mantener SDK Platform 33 y Build Tools 33.0.1 para compilar.
2. En **SDK Manager**, instalar Android Emulator, Platform Tools y Android SDK
   Command-line Tools. Para reproducir el entorno documentado, instalar también la
   imagen **Google APIs x86_64 de API 36**. API del emulador y `compileSdk` no son lo mismo.
3. En **Device Manager → Create Device**, elegir Pixel 3a y la imagen API 36. Se puede
   crear un AVD nuevo, por ejemplo `SangreYa_QA_API_36`; el de la corrida histórica se
   llamaba `Pixel_3a_API_36_extension_level_17_x86_64`.
4. Iniciar el AVD con ▶ y esperar a que termine de arrancar. En Windows, estas son
   las alternativas por terminal, con `ANDROID_HOME` apuntando al SDK instalado:

```powershell
# En la raíz del repositorio. Ajustar JAVA_HOME a un JDK 17 instalado.
$env:JAVA_HOME = '<ruta al JDK 17>'
$env:ANDROID_HOME = "$env:LOCALAPPDATA\Android\Sdk"
$env:Path = "$env:JAVA_HOME\bin;$env:ANDROID_HOME\platform-tools;$env:ANDROID_HOME\emulator;$env:ANDROID_HOME\cmdline-tools\latest\bin;$env:Path"

sdkmanager --licenses
sdkmanager 'platforms;android-33' 'build-tools;33.0.1' 'platform-tools' 'emulator' 'system-images;android-36;google_apis;x86_64'
avdmanager create avd --name SangreYa_QA_API_36 --package 'system-images;android-36;google_apis;x86_64' --device pixel_3a
emulator -list-avds
emulator -avd SangreYa_QA_API_36 -no-snapshot-load -no-boot-anim
```

El último comando mantiene ocupado ese terminal: usar otro para ejecutar las pruebas,
con las mismas rutas configuradas. No recrear un AVD si ya existe. Si la imagen exacta
histórica no está disponible, registrar la imagen instalada en la nueva evidencia;
no atribuirle el entorno de la corrida anterior.

```powershell
adb devices
adb wait-for-device
adb shell getprop sys.boot_completed
# Continuar cuando el dispositivo esté en estado device y sys.boot_completed sea 1.
```

Usar un solo dispositivo/emulador conectado para este procedimiento. Si se conectan
varios, seleccionar explícitamente el destino y registrar su serial. Para evitar
interferencias de animación, desactivar en el AVD las tres escalas de animación desde
Opciones de desarrollador y restaurarlas al terminar si se usa para otras tareas.

### 7.2. Credenciales y datos de Espresso

La suite `CriticalFlowsTest` usa **Deploy QA real**, no MockWebServer. Solicitar al
equipo una cuenta semilla de rol **Administrador**, con permiso para listar usuarios,
crear/eliminar campañas y eliminar las cuentas sintéticas de la ejecución. Verificar
que `ApiConfig.BASE_URL` apunte al entorno QA autorizado; no usar producción ni cuentas
reales de donantes. El emulador necesita Internet y acceso HTTPS al backend.

Configurar las variables solo en el entorno privado de la terminal que lanza Gradle:

```powershell
$env:SANGREYA_UI_ADMIN_EMAIL = '<email QA facilitado por el equipo>'
$env:SANGREYA_UI_ADMIN_PASSWORD = '<contraseña QA facilitada por el equipo>'
```

`app/build.gradle` las convierte en los argumentos instrumentados `adminEmail` y
`adminPassword`. No son campos de `local.properties`, no se versionan y no se deben
imprimir en logs ni incluir en capturas. En Bash usar `export` para esas mismas
variables. La cuenta no se crea automáticamente: si falta, la preparación falla.

`TestFixtures` autentica a la cuenta administrativa, genera cuentas y campañas con
identificadores únicos y limpia los recursos propios al finalizar. La suite realiza
altas, modificaciones y bajas reales. Un fallo de preparación, throttling o limpieza
debe registrarse y analizarse antes de abrir un bug de la app. No borrar datos ajenos
para recuperar el entorno. Las otras pruebas de accesibilidad pueden requerir datos
o sesión adicionales según su clase; no se confunden con estos tres flujos.

### 7.3. Ejecutar Espresso y ubicar los resultados

Desde la raíz del repositorio, con el AVD arrancado y las variables anteriores:

```powershell
# Solo los tres flujos críticos (reproduce la selección del reporte publicado).
.\gradlew.bat :app:connectedDebugAndroidTest '-Pandroid.testInstrumentationRunnerArguments.class=com.ammaia_ispc.sangreyamobile.tests.CriticalFlowsTest' --console=plain --no-daemon

# Alternativa: toda la suite instrumentada, incluida accesibilidad.
# Requiere preparar las precondiciones de todas esas clases.
.\gradlew.bat :app:connectedDebugAndroidTest --console=plain --no-daemon
```

En Linux/macOS usar `./gradlew`. El primer comando ejecuta los tests: no es una
regeneración del reporte archivado. Resultados nuevos:

- HTML: `app/build/reports/androidTests/connected/debug/index.html`.
- XML: `app/build/outputs/androidTest-results/connected/debug/`.
- Si la versión de AGP agrega subcarpetas por dispositivo, conservar también esas
  carpetas; no mezclar resultados de dispositivos o corridas diferentes.

Conservar fecha, commit, variante, AVD/dispositivo, versión Android, selección de
tests y resultado. Revisar y sanitizar los artefactos antes de publicarlos. Actualizar
la planilla solo con el resultado que esa corrida demuestre. Después de la ejecución:

```powershell
Remove-Item Env:SANGREYA_UI_ADMIN_EMAIL, Env:SANGREYA_UI_ADMIN_PASSWORD
```

### 7.4. Regenerar y consultar los HTML archivados

La regeneración del HTML desde el XML es un procedimiento válido y se mantiene para
cumplir con la entrega del informe. Para el XML Espresso registrado del 12/10/2026:

```powershell
.\gradlew.bat --offline --init-script tests/ui/espresso/generate-report.init.gradle :app:reportRecordedEspresso --console=plain
```

Requiere JDK 17 y dependencias ya descargadas. Si faltan dependencias, omitir `--offline`
para permitir su descarga. Este comando lee `tests/ui/espresso/junit.xml` y genera
`tests/ui/espresso/html/`: no requiere emulador ni modifica la fecha de la ejecución
registrada. La fecha de generación del HTML y la fecha de ejecución son datos distintos.
Esto no invalida el HTML ni exige ejecutar de nuevo los tests para regenerarlo.

GitHub muestra HTML versionado como código. Para navegar los informes, descargar el
ZIP del repositorio, extraerlo y abrir los índices con sus carpetas CSS/JS completas:

- JVM: `tests/jvm/reportes/indice.html`.
- API: `tests/api/Newman/reportes/reporte.html`.
- Espresso: `tests/ui/espresso/html/index.html`.

La [sección 3](#3-resultados-y-evidencias) ofrece además resúmenes legibles online.

### 7.5. Oráculos de errores y sesión

Los códigos se verifican por endpoint y escenario; **400 y 401 no son equivalentes**.

| Escenario | Código / resultado esperado | Efecto observable |
|---|---|---|
| Login rechazado por credenciales | HTTP 401 y cuerpo de error, sin access/refresh | Callback de error; no guardar sesión ni notificar éxito. El repositorio limpia la sesión local |
| Perfil rechazado por datos inválidos | HTTP 400 y errores de validación | Termina carga, conserva formulario, no actualiza nombre de sesión como si fuera éxito |
| Recurso protegido rechaza el access; refresh válido | Recurso 401 → refresh 200 → reintento con access nuevo | Actualiza tokens, conserva rotación y no expira la sesión; un segundo 401 termina sin bucle |
| Endpoint de refresh rechaza la renovación | Probar por separado refresh HTTP 400 y HTTP 401 | Una orden de expiración, sin repetir el recurso protegido |
| Recurso protegido devuelve error de validación | HTTP 400 del recurso, no del refresh | No dispara renovación ni expiración de sesión |
| Fallo de transporte al renovar | `IOException`, no un rechazo HTTP del refresh | No borrar tokens por atribuir un fallo de red a credenciales inválidas |
| Sin refresh disponible | El recurso conserva HTTP 401 | No enviar renovación vacía ni iniciar un ciclo de reintentos |

MockWebServer demuestra el comportamiento del cliente ante esas respuestas; no
demuestra que el backend implemente correctamente cada contrato. El servidor se
verifica con Newman. Las propiedades visuales se verifican con Espresso o manualmente.

### 7.6. Conteos e incorporación de pruebas

| Referencia | Unitarios sin MockWebServer | Con MockWebServer | Total |
|---|---:|---:|---:|
| Corrida histórica JVM del 09/10, publicada en `tests/jvm/reportes/` | 24 | 5 | 29 por variante |
| Código de `develop` revisado, commit `e3bc963` | 24 | 9 | 33 métodos |
| Ampliación local, código validado en commit `14d350a` | 29 | 17 | 46 métodos |

Los resultados históricos y el inventario del código se identifican por separado.
La diferencia 29 → 33 corresponde a cuatro escenarios adicionales de `CampaignApiTest`.

La rama **local, pendiente de integración**
`fix/SYM-037-Login-session-tests-and-testing-docs` incorpora tres pruebas nuevas de
login, dos de perfil y ocho del authenticator. La validación JVM local del 22/10/2026
registró **46/46 aprobados en debug y 46/46 en release**, sin fallos ni omitidos, con
Windows y JDK 17.
El resumen y la trazabilidad están en `tests/jvm/REVISION-AUTH-2026-10-22.md` de esa rama;
no se enlaza a un archivo remoto hasta que esté integrado/publicado.

| Caso / requisito | Ampliación | Tarea de referencia |
|---|---|---|
| TC-UNIT-12; RF-02 / HU-02 / CA-05, CA-06 / RNF-04 | `LoginViewModelTest`: éxito, HTTP 401 y fallo de transporte, además de campos vacíos | TK-37: conectar login JWT |
| TC-UNIT-05; RF-15 / HU-11 | `ProfileViewModelTest`: HTTP 400 y fallo de red/reintento, además del caso feliz | TK-58: conectar edición de perfil |
| TC-AUTH-40; RF-03 / HU-03 / CA-09 / RNF-04 | `TokenAuthenticatorTest`: renovación, rotación, reintento acotado, token actualizado, falta de refresh y errores | TK-39: renovación de sesión |
| TC-AUTH-41; RF-03 / HU-03 / CA-10 / RNF-04 | `TokenAuthenticatorTest`: refresh 400 y 401 ordenan expirar; fallo de red no expira | TK-40: sesión vencida |

**Alcance de la evidencia:** cliente HTTP y authenticator reales contra MockWebServer,
con almacenamiento de sesión modelado en memoria; ViewModels con callbacks y estados
observables de carga, éxito, error y reintento.

TC-AUTH-40 y TC-AUTH-41 conservan en la planilla el resultado histórico **PASS por
inspección del 02/10**. Se identifican las dos capas de evidencia: inspección histórica
y automatización del cliente HTTP. Los casos son
**automatizables** y sus métodos de referencia se identifican en la tabla anterior.
El conteo de evidencia estática se informa por separado del de ejecución dinámica.

TC-AUTH-45 ya tiene trazabilidad RF-04 / HU-04 / RNF-06,
`AUT-API-AUTH-45`, evidencia Newman del 07/10 y [BUG-035 / Issue #72](https://github.com/AMMAIA-2026/AplicacionMovil/issues/72).
Permanece **FAIL de seguridad, severidad Alta**, con riesgo académico aceptado. No se
reclasifica como PASS ni se cambia el mecanismo de recuperación en esta revisión.

### 7.7. Criterios medibles para la próxima verificación

Se operacionalizan los criterios del plan; no se aplican como una aprobación
retroactiva del cierre ni se afirman cumplidos por agregar documentación.

1. **100 % de casos del alcance seleccionado identificados** con ID, requisito o
   salvedad de trazabilidad, escenario, capa y oráculo. Definir esa selección antes
   de ejecutar y registrar el denominador utilizado.
2. **100 % de casos con PASS/FAIL respaldados** por fecha, build/commit, resultado y
   evidencia accesible. Registrar por separado inspección estática y prueba dinámica.
3. **100 % de casos críticos seleccionados con ejecución o excepción explícita**
   aceptada por el equipo; cada NOT RUN/BLOCKED debe indicar motivo, responsable y
   próximo ciclo. Ninguno se contabiliza como PASS.
4. **Cero defectos críticos/altos sin decisión documentada** de tratamiento. Una
   aceptación de riesgo no elimina la severidad ni el FAIL; los resultados se
   respaldan con la evidencia de su corrida correspondiente.
5. **100 % de métodos seleccionados reportados por variante** con ejecutados,
   aprobados, fallidos y omitidos. Informar JVM, UI, API y accesibilidad por separado;
   no sumar el mismo método debug/release como dos métodos de cobertura.
6. Informar ejecución dinámica como `casos ejecutados dinámicamente / casos
   aplicables seleccionados × 100`, y aprobación dinámica como `PASS dinámicos /
   casos ejecutados dinámicamente × 100`. Mostrar inspección, NOT RUN, BLOCKED y N/A
   aparte, junto con el denominador. El 97,3 % histórico de la sección 3 refleja
   estados PASS/FAIL registrados, **no** un porcentaje demostrado de ejecución dinámica.
7. Para cada nueva prueba hermética, **tres ejecuciones consecutivas aprobadas**, sin
   acceso a Deploy QA, esperas arbitrarias ni reintentos que oculten fallos. Registrar
   cualquier intermitencia y analizarla antes de abrir un bug funcional. Este umbral
   es un criterio de estabilidad para la próxima verificación, no una garantía absoluta.

La **planilla** sigue siendo la fuente de verdad de estados y conteos de casos; el
**reporte de cada corrida** es la evidencia de ejecución y el **Kanban/Milestone** es
la fuente de gestión. La Wiki resume esas referencias con fecha, sin convertir Done
en PASS ni un inventario de métodos en una corrida. UI hermética por PR y E2E nocturna
contra QA quedan para el próximo sprint, según lo conversado.
