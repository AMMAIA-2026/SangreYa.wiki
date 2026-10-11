Debe incluir:

•  Estrategia de automatización: la pirámide del proyecto, con la cantidad de tests por capa y la justificación de qué se automatizó y qué no.

•  Cómo ejecutar las pruebas: requisitos previos (JDK, Android SDK, emulador y API level), configuración de local.properties sin secretos reales y comandos de Gradle y Newman.

•  Resultados: enlaces a los reportes (artifacts del pipeline o Drive) y al historial de ejecuciones de GitHub Actions.

•  Accesibilidad: enlace al Informe de Accesibilidad (puede ser una subpágina, Accesibilidad.md) y a los Issues con la etiqueta accesibilidad.

•  [Plan de Pruebas de la app](https://docs.google.com/document/d/1SqHZRMvFp_QdhtwCAcLgEbuwzHjJbNr_K6naIi4p_ME/edit?tab=t.0).

•  [Planilla de Test Cases](https://docs.google.com/spreadsheets/d/1ETlAcJX5BrIeJKuUAGbDvT1rjc6S3TO7/edit?gid=1419516657#gid=1419516657).

•  Matriz de Trazabilidad

•  Tablero Kanban




## Reporte de bugs

Los bugs se registran como issues en el repo [AplicacionMovil](https://github.com/AMMAIA-2026/AplicacionMovil/issues) y se siguen en el [tablero Kanban](https://github.com/orgs/AMMAIA-2026/projects/3).

Columnas del tablero: Backlog, Blocked, To Do, In progress, QA, Failed QA, Done.

| Bug | Título | Caso de prueba | Issue | Estado en el Kanban |
|---|---|---|---|---|
| BUG-001 | Mensaje de error gramaticalmente correcto | TC-AUTH-12 | [#37](https://github.com/AMMAIA-2026/AplicacionMovil/issues/37) | Done |
| BUG-002 | Mostrar u ocultar contraseña en Login | TC-AUTH-19 | [#40](https://github.com/AMMAIA-2026/AplicacionMovil/issues/40) | Done |
| BUG-003 | Email con formato inválido en Login | TC-AUTH-17 | [#41](https://github.com/AMMAIA-2026/AplicacionMovil/issues/41) | Done |
| BUG-004 | Datos válidos y operación exitosa en Registro | TC-AUTH-01 | [#42](https://github.com/AMMAIA-2026/AplicacionMovil/issues/42) | Done |
| BUG-005 | DNI con formato inválido en Registro | TC-AUTH-10 | [#43](https://github.com/AMMAIA-2026/AplicacionMovil/issues/43) | Done |
| BUG-006 | Devolver 403 en lugar de 404 ante datos ajenos | TC-AUTH-31 | [#38](https://github.com/AMMAIA-2026/AplicacionMovil/issues/38) | Done |
| BUG-007 | Contraseña menor a 10 caracteres en Registro | TC-AUTH-04 | [#44](https://github.com/AMMAIA-2026/AplicacionMovil/issues/44) | Done |
| BUG-008 | Faltas ortográficas en Registro y Login | - | [#45](https://github.com/AMMAIA-2026/AplicacionMovil/issues/45) | Done |
| BUG-009 | Hora y fecha incorrectas en vista de contacto (admin) | - | [#46](https://github.com/AMMAIA-2026/AplicacionMovil/issues/46) | Done |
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
| BUG-034 | Refresh token anterior sigue válido tras cambiar la contraseña | TC-AUTH-44, TC-PERF-12 | #XX | #XX |
| BUG-035 | Recuperación de contraseña solo con el email | TC-AUTH-45 | #XX | #XX |

## Resultados y análisis (Sprint 2)

Conteo según la planilla de casos de prueba al 11/10/2026. Las pruebas de API (Newman) se corrieron el 07/10, las unitarias y de integración (JUnit) el 09/10, y las manuales entre el 28/09 y el 11/10.

### Resultados por módulo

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

- Se ejecutaron 206 de los 219 casos aplicables (94 %).
- De los casos ejecutados, 198 pasaron (96 %).
- Los 2 casos N/A (TC-AUTH-11 y 13) corresponden al grupo sanguíneo, un requisito retirado.

### Casos fallidos y su bug

| Caso | Qué falló | Bug |
|---|---|---|
| TC-AUTH-44 | Tras cambiar la contraseña, el refresh token anterior sigue siendo válido | BUG-034 |
| TC-PERF-12 | Mismo problema al cambiar la contraseña desde el perfil | BUG-034 |
| TC-AUTH-45 | La recuperación de contraseña funciona solo con el email (riesgo académico aceptado por el equipo) | BUG-035 |
| TC-CAMP-68 | Al quitar el centro de salud se mantiene su dirección | [BUG-029](https://github.com/AMMAIA-2026/AplicacionMovil/issues/66) |
| TC-HEALTH-04 | Al cambiar de centro de salud se mantiene la dirección del anterior | [BUG-030](https://github.com/AMMAIA-2026/AplicacionMovil/issues/67) |
| TC-ACC-02, 03, 04 | Problemas de accesibilidad en Perfil, Campañas y Dashboard | BUG-014 a BUG-021 |

### Análisis

1. **Seguridad.** Los controles de acceso, roles, hash de contraseñas, inyección SQL y límites de intentos pasaron. Lo que falló es la revocación de tokens después de cambiar la contraseña y la recuperación solo con email.
2. **Rendimiento.** Muchas pruebas de API cumplieron lo funcional pero superaron el límite de 800 ms (tardaron entre 1,1 y 3 segundos). Lo atribuimos al servidor de prueba gratuito y lo dejamos como observación.
3. **Accesibilidad.** Es el módulo más débil: 3 casos fallidos y 4 sin ejecutar. Hay 17 bugs de accesibilidad (BUG-011 a BUG-027) en revisión.
4. **Automatización.** Hay pruebas de API con Newman, unitarias y de integración con JUnit y MockWebServer. La cobertura global de código de las pruebas JVM es baja (7,48 % de líneas). Las pruebas Espresso (TC-UI-01, 02 y 03) siguen en progreso.
5. **Limitaciones.** No se pudieron simular errores HTTP 500 ni timeout desde el dispositivo (TC-AUTH-39 y TC-CAMP-45), y falta una campaña con centro de salud o cupo vacío (TC-CAMP-47 y TC-HEALTH-05).

### Pendientes

- Sin ejecutar: TC-UI-01, 02 y 03, TC-CAMP-48 y 60, TC-PERF-20 y 21, TC-ACC-01, 05, 06 y 07.
- Bloqueados: TC-HEALTH-05 (falta dato de prueba) y TC-DASH-05 (requiere base vacía).

### Cumplimiento del plan de pruebas

- Al menos 90 % de casos ejecutados: **se cumple** (94 %).
- 100 % de los casos críticos ejecutados: **todavía no** (quedan casos de prioridad alta sin ejecutar).
- Sin defectos altos sin resolver: **todavía no** (BUG-034 y BUG-030 siguen abiertos).




