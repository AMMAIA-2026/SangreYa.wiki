# Ciberseguridad — Sprint 2

## 1. Alcance y documento principal

Esta página resume las políticas, implementaciones y pruebas de seguridad de SangreYa para el Sprint 2. La fundamentación, las capturas de código y las evidencias detalladas se encuentran en el [Documento de Ciberseguridad](https://docs.google.com/document/d/11C92b9rvypv5KWIrl0TpGI4R-PRufRwW/edit?usp=sharing&ouid=110994530837453167663&rtpof=true&sd=true), que es la referencia de esta publicación.

Se recuperan las políticas del Sprint 1 y se documentan los controles del backend y su integración con la aplicación móvil en el contexto académico del proyecto.

La planificación de calidad se consulta en el [Plan de Pruebas de Sprint 2](https://docs.google.com/document/d/1nX0RaEZ0iS97L5eH-PgFRqjsaJ-ULC8T/edit) y en la [Planilla de TestCases](https://docs.google.com/spreadsheets/d/1ETlAcJX5BrIeJKuUAGbDvT1rjc6S3TO7/edit?gid=1419516657#gid=1419516657). El documento de Ciberseguridad y el Plan de Pruebas son referencias distintas y complementarias.

## 2. Políticas, responsables y frecuencias

| Política | Control documentado | Responsables de revisión | Frecuencia |
| --- | --- | --- | --- |
| Contraseñas y almacenamiento de credenciales | Mínimo 10 caracteres, mayúscula, minúscula, número y símbolo; hash de Django; contraseñas excluidas de respuestas y logs. | Irina Pirles; revisión cruzada de Vanessa Marcela Villanueva Casini; monitoreo de login con Melina Belén Bruvera. | Cada sprint/release y ante cambios de validación; monitoreo semanal de fallos de login. |
| Identidad, roles y propiedad de recursos | Identidad válida por defecto, funciones administrativas por rol y acceso del usuario estándar a sus propios datos e inscripciones. | Astrid Ana Luppi y Melina Belén Bruvera; Abigail Yazmin Picone Ambrosioni revisa contactos/datos. | Cada PR de endpoints/permisos, cada sprint y antes de release; muestreo semanal de denegaciones. |
| Sesiones y tokens | Access JWT de 60 minutos, refresh de un día, rotación y blacklist; token_version ante cambio de contraseña; access en memoria y refresh cifrado en Android. El resultado de revocación se informa por caso según la última corrida. | Melina Belén Bruvera y Vanessa Marcela Villanueva Casini; Guillermo Mauricio Diván revisa el almacenamiento Android. | Cada sprint/release y modificación de autenticación/sesión; revisión mensual del almacenamiento Android. |
| Recuperación y limitación de intentos | Recuperación académica por email con respuesta genérica; throttling de login y recuperación. La comprobación de posesión del correo mediante token se contempla para futuros sprints. | Guillermo Mauricio Diván realiza la corrección backend y Astrid Ana Luppi revisa la integración; el equipo completo conoce el riesgo académico documentado. | Antes de cada release y cambio de recuperación; monitoreo semanal de 429 y reacción ante ráfagas. |
| Datos personales, integridad y minimización | Datos necesarios según el rol, validación de formatos y unicidad, inscripción propia y prevención de duplicados; sin grupo sanguíneo en esta versión. | Abigail Yazmin Picone Ambrosioni y Astrid Ana Luppi. | Cada campo/endpoint nuevo, cada sprint y release; muestreo semanal de respuestas/logs. |
| Secretos, configuración y canal seguro | Secretos fuera del código, DEBUG desactivado en hosting, hosts/orígenes explícitos y HTTPS para la app móvil. | Guillermo Mauricio Diván y Melina Belén Bruvera. | Cada PR de configuración, cada despliegue y mensualmente; verificación TLS/hosts/DEBUG antes de release. |
| Logs, monitoreo, auditoría y disponibilidad | Registro de eventos de seguridad, exclusión de contraseñas y tokens, revisión de registros y documentación de incidentes. | Melina Belén Bruvera y Abigail Yazmin Picone Ambrosioni realizan monitoreo; Astrid Ana Luppi coordina auditoría; Guillermo Mauricio Diván consolida evidencias. | Monitoreo semanal; auditoría mensual y previa a release. |

La gestión informada de dependencias se recoge en el Documento de Ciberseguridad mediante la revisión e identificación de la función de las librerías del backend.

Los responsables de política coordinan revisión, monitoreo o auditoría con la frecuencia asignada. El responsable de un caso de seguridad organiza su prueba periódica y seguimiento; el ejecutor de la última corrida se registra por separado en la columna **M** de TestCases. Las frecuencias expresan la programación de revisión, mientras que fechas, resultados y evidencias describen las actividades efectivamente documentadas.

**Limitación académica de recuperación:** se conserva el recorrido por email para la instancia piloto, según lo documentado por el equipo. La implementación de un token temporal de un solo uso enviado al correo se plantea para futuros sprints. El throttling está implementado; el cache compartido y la IP confiable del proxy requieren comprobación en hosting.

**Throttling implementado:** login, 5 solicitudes cada 15 minutos; recuperación, 3 solicitudes por hora. Se mantienen contadores separados por IP y huella de cuenta normalizada; se deniega cuando cualquiera alcanza el límite y se responde **HTTP 429**. Se cuentan solicitudes, incluso exitosas. Las pruebas asociadas son **TC-AUTH-42** y **TC-AUTH-43**.

## 3. Requerimientos protegidos

| Requerimiento | Política aplicada | Implementación que demuestra la protección |
| --- | --- | --- |
| RF-01: registro | Contraseñas y roles | Validación de complejidad, hash y asignación del rol estándar en el backend. |
| RF-02 y RF-03: login y sesión | Autenticación y control de sesiones | Emisión de access/refresh JWT, validación del access y renovación con rotación. |
| RF-04: recuperación | Recuperación y limitación de intentos | Respuesta genérica y límite de solicitudes; alcance académico descrito en el documento. |
| RF-15: perfil de usuario | Roles y propiedad | Permisos de objeto para administrador o titular y filtrado del listado para el usuario estándar. |
| RF-10, RF-11 y RF-12: inscripciones | Propiedad e integridad | Usuario obtenido de la identidad autenticada, historial propio y validación de edad, cupo y duplicados. |
| RF-06, RF-07 y RF-08: campañas | Acceso administrativo | Creación, modificación y eliminación restringidas al administrador. |
| RF-13 y RF-14: contacto | Privacidad y acceso por rol | Envío público; lectura y seguimiento reservados a administración. |
| RF-16 y RF-19: dashboard e inscripciones administrativas | Mínimo privilegio | Acceso administrativo al dashboard y al listado de inscriptos; cobertura parcial de RF-19 según el documento. |
| RF-18: cierre de sesión | Control de sesiones | Eliminación de las credenciales locales de la aplicación. |

La matriz completa RF/RNF, las medidas transversales de secretos, configuración, HTTPS y logs, y sus evidencias se encuentran en el Documento de Ciberseguridad.

## 4. Autenticación, autorización e integración móvil

### Autenticación y autorización

Riesgos: acceso no autorizado a endpoints, tokens de larga duración, reutilización de tokens tras logout.

Controles: VersionedJWTAuthentication, IsAuthenticated por default, SIMPLE_JWT con rotación y blacklist de refresh tokens. Evidencia: settings.py líneas 157-173.

**Resultado vigente de sesiones:** TC-AUTH-26 documenta limpieza local al cerrar sesión y TC-AUTH-27/29 la renovación/rotación. En Newman del 07/10/2026, **TC-AUTH-44 y TC-PERF-12 mantienen FAIL de severidad Media** porque el refresh anterior al cambio de contraseña recibió HTTP 200. La implementación del control y su resultado comprobado se documentan por separado; la revocación completa tras el cambio no se presenta como aprobada.

La app utiliza JWT con SimpleJWT y envía `Authorization: Bearer <access>` en solicitudes protegidas. El backend obtiene el usuario autenticado y aplica permisos por rol y por propiedad del recurso.

Los perfiles documentados son **Usuario Estándar** y **Administrador**; el visitante es una situación sin autenticación. El usuario estándar gestiona su perfil e inscripciones propias, y el administrador accede a las funciones de gestión correspondientes.

### Integración móvil

El recorrido comprende registro, login y acceso a funcionalidades protegidas. El cliente incorpora la credencial en las solicitudes, mantiene el access en memoria y el refresh cifrado, y utiliza HTTPS para comunicarse con el backend. La fundamentación y las evidencias de implementación se desarrollan en el Documento de Ciberseguridad.

## 5. Logs, monitoreo y auditoría

### Eventos implementados

- **LOGIN_FAILED:** intentos de inicio de sesión con credenciales incorrectas.
- **ACCESS_DENIED:** acceso denegado por autenticación ausente/inválida o por falta de permiso de lectura.
- **OPERATION_BLOCKED:** operaciones de escritura bloqueadas por falta de permisos.

Cada registro contiene fecha y hora, usuario autenticado o identificador anónimo, acción, recurso —método y ruta—, resultado e IP. Los logs **no guardan contraseñas ni tokens** y los emails de intentos fallidos se enmascaran.

### Monitoreo y auditoría

- **Monitoreo semanal:** Melina Belén Bruvera y Abigail Yazmin Picone Ambrosioni revisan fallos de login y denegaciones; complementan con los access logs del hosting para 429 y 5xx.
- **Ante anomalías:** se abre una incidencia, se conserva un extracto mínimo y se revisan patrón y alcance. Se documenta la corrección y se programa su verificación según prioridad, tiempo y recursos; si queda sin retest, se conserva el último resultado registrado.
- **Auditoría mensual y antes de release:** Astrid Ana Luppi coordina la revisión; Guillermo Mauricio Diván consolida resultados e Irina Pirles revisa la conclusión.
- **Conservación:** los archivos rotan por tamaño, con cinco backups. La retención de hasta 30 días se documenta como propuesta para el piloto.

Las capturas y los ejemplos de eventos se conservan en el Documento de Ciberseguridad.

## 6. Testing de seguridad

Los casos de seguridad se identifican en la **Planilla de TestCases** con el tag `#Ciberseguridad`. Las siguientes asignaciones y frecuencias coinciden con el documento de Ciberseguridad y con la columna **AC** de la planilla:

| Responsable de prueba | Caso | Política relacionada | Frecuencia |
| --- | --- | --- | --- |
| Irina Pirles | TC-AUTH-04 | Contraseñas | Cada Sprint/release y cada cambio de autenticación/validadores. |
| Guillermo Mauricio Diván | TC-AUTH-32 | Validación ante entradas maliciosas | Cada Sprint/release y cambio de endpoints/validación. |
| Vanessa Marcela Villanueva Casini | TC-AUTH-45 | Recuperación email-only | Cada Sprint/release y cambio de recuperación/sesión. |
| Melina Belén Bruvera | TC-CAMP-05 | Permisos administrativos | Cada Sprint/release y cambio de roles/CRUD. |
| Abigail Yazmin Picone Ambrosioni | TC-CONTACT-06 | Privacidad y acceso a contactos | Cada Sprint/release y cambio de permisos o datos sensibles. |
| Astrid Ana Luppi | TC-PERF-05 | Propiedad del perfil / IDOR | Cada Sprint/release y cambio de autorización/ID de recurso. |

La planilla reúne pasos, datos, resultados, responsables y frecuencias. Las ejecuciones automatizadas se respaldan con los **reportes Newman**, **JUnit** y **MockWebServer**, asociados a sus casos de prueba.

Se conservan los últimos estados registrados: TC-AUTH-04, TC-AUTH-32, TC-CAMP-05, TC-CONTACT-06 y TC-PERF-05 están PASS. TC-AUTH-45 corresponde al alcance académico aceptado y conserva su resultado documentado. Su seguimiento se registra en [BUG-035 / Issue #72](https://github.com/AMMAIA-2026/AplicacionMovil/issues/72), en Backlog. La revocación de refresh de TC-AUTH-44 y TC-PERF-12 se vincula a [BUG-034 / Issue #71](https://github.com/AMMAIA-2026/AplicacionMovil/issues/71), también en Backlog. La auditoría periódica de seguridad es distinta de la auditoría de accesibilidad descrita en [Testing](https://github.com/AMMAIA-2026/SangreYa/wiki/Testing).

## 7. Aportes verificables en el backend

Se recuperan implementaciones del backend y cambios de seguridad que sustentan el trabajo documentado.

| Integrante | Aporte verificable | Fecha | Commit |
| --- | --- | --- | --- |
| Irina Pirles | Implementación del CRUD de usuarios y ajuste de su serializer. | 31/05/2026 | [09027f6](https://github.com/AMMAIA-2026/Proyecto2026/commit/09027f69168814809742e45a0239fa4b73e925a4) |
| Vanessa Marcela Villanueva Casini | Implementación de la vista de usuarios registrados y ajustes de consulta de usuarios en el backend. | 30/05/2026 | [471665a](https://github.com/AMMAIA-2026/Proyecto2026/commit/471665aa0ec20b35f520ccbee6b5790938e25835) |
| Astrid Ana Luppi | Revisión de permisos y ruta de recuperación en el piloto; modificación posteriormente revertida para conservar el recorrido académico documentado. | 05/10/2026 | [5ac80d3](https://github.com/AMMAIA-2026/Proyecto2026/commit/5ac80d31591b072815b1e857dfa6b0d39acd0823) y [dae1d05](https://github.com/AMMAIA-2026/Proyecto2026/commit/dae1d05a66c972b342f1402a91c7d8eff5387008) |
| Abigail Yazmin Picone Ambrosioni | Integración de autenticación JWT y permisos en endpoints del backend. | 29/05/2026 | [f9b55fc](https://github.com/AMMAIA-2026/Proyecto2026/commit/f9b55fccbe6af7fc1f322dbb5efb827a3b5fc6e6) |
| Melina Belén Bruvera | Implementación de registros de seguridad del backend. | 30/09/2026 | [71c619b](https://github.com/AMMAIA-2026/Proyecto2026/commit/71c619b025bf2ed2e56cf5c9038ca01a80d3863c) |
| Guillermo Mauricio Diván | Implementación de throttling para login y recuperación de contraseña. | 03/10/2026 | [a28ed66](https://github.com/AMMAIA-2026/Proyecto2026/commit/a28ed66280378cfe606222f33f650e0190d4784c) |

## 8. Video explicativo

Presentación de la elección, fundamentación y desarrollo de la autenticación y autorización, y de su utilización desde la aplicación móvil.

[Link al video explicativo](https://drive.google.com/file/d/1vTYDOogKuKMu6-whr_sas_hBbZr8Y1b_/view?usp=drive_link)
