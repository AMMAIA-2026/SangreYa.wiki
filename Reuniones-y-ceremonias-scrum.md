# Reuniones y ceremonias Scrum

Registro centralizado de las **21 actas** de presentación, Planning, Daily, Review y Retrospective del proyecto. Se conserva el contenido histórico de temas tratados, tareas y acuerdos, organizado por sprint y fecha. Las decisiones de cada acta corresponden a su momento; la documentación funcional vigente se consulta desde [Home](Home).

**Índice:** [Sprint 0](#sprint-0) · [Sprint 1](#sprint-1) · [Sprint 2](#sprint-2)

[Planning Poker y bitácora](Bitacora) · [Testing](Testing) · [Ciberseguridad](Ciberseguridad)

---

## Sprint 0

- [2026-09-02 — Presentación del equipo](#acta-2026-09-02)
- [2026-09-03 — Daily 1](#acta-2026-09-03)
- [2026-09-04 — Daily 2](#acta-2026-09-04)
- [2026-09-05 — Daily 3](#acta-2026-09-05)
- [2026-09-06 — Daily 4](#acta-2026-09-06)

<a id="acta-2026-09-02"></a>

### 2026-09-02 — Presentación del equipo

**Participantes:** Equipo completo

**Temas tratados:** **Presentación de integrantes, puesta a punto sobre problemática y producto.**

**Tareas:**
* Dada la reagrupación institucional, se incorporaron al equipo dos nuevos miembros y los 6 vigentes se presentaron.
* Se les otorgó a los nuevos miembros permisos de admin correspondiente a la organización de github, el repositorio y otros espacios de trabajo colaborativo.
* Se interiorizó a los nuevos miembros sobre la problemática del proyecto. Ellos presentaron sus consultas respecto al modelo de negocio y las implementaciones ya realizadas.

En base a la conversación dada, se modificaron ciertas cuestiones de implementación teniendo en cuenta las reglas de negocio. Pueden destacarse:
* Transformación de categorías almacenadas en base de datos a enums, para evitar complejidad extra en el sistema de datos y facilitar la velocidad y modo de respuesta de la aplicación. Grupo sanguíneo, rol de usuario y estado de campaña fueron los candidatos de este cambio. Este cambio incluye la eliminación del rol “invitado”, ya que al no estar registrado, no tiene mayor uso para el backend (se puede definir como no autenticado tanto en backend como frontend).
* Posibilidad de sacar Superadmin Django (DRF) para acotar el margen de vulnerabilidad de la API. Que toda acción sobre db sea realizada por personal capacitado y autorizado, y no se disponga de un tablero más “amigable” para que con solo una contraseña y un usuario se pueda ver y modificar la base de datos.
* Agregar validaciones básicas y longitudes en registros y ediciones de usuario: nombres y apellidos sólo alfabéticos con máximo en 25 caracteres; dni sólo numérico de 7 u 8 caracteres; contraseña con mínimo una mayúscula, una minúscula, un número, un caracter especial y largo mínimo 10 caracteres.
* Agregar validaciones y corregir longitudes en registros y ediciones de campañas.
* Corrección de JWT y seguridad de la app. Evitar que los roles sean modificados por fuerza (admin es sólo posible vía base de datos; si el cliente solicitara una forma más autónoma, la misma debería hacerse cuidando de no habilitar esta función a usuarios no autorizados). Utilización apropiada de JWT para definir permisos. Arreglo del refresco de JWT. Ocultar Secret_Key de JWT en .env y no dejarlo visible en el código.
* Necesidad de integración de geolocalización, al tratarse de una aplicación mobile que debe señalizar claramente la ubicación de los nosocomios.
* Necesidad de incluir centros de salud reales en db para efectivizar geolocalización.
* Necesidad de agregar método de recuperación de contraseña.

**Acuerdos:**
* Avanzar en las correcciones backend.
* Comenzar con mocks de maquetación mobile.
* Revisar exhaustivamente el código backend, con el fin de encontrar otras oportunidades de mejora.
* Revisión de RF, RNF, HU e issues anteriores; puesta a punto de las mismas para llevar a cabo la planning oficial el 07/09/2026 (siguiente fecha donde todo el equipo pudiera estar presente).

<a id="acta-2026-09-03"></a>

### 2026-09-03 — Daily 1

**Participantes:** Equipo completo

**Temas tratados:** **Revisión de avance en correcciones backend, diseño de bosquejos mobile.**

**Tareas:**
* Se presentaron los primeros bosquejos de las pantallas necesarias en Mobile.
* Presentación de avances en corrección de enums (rol user, grupo sanguíneo y estado campaña), corrección de longitudes y validaciones en registro y edición de user y campaña. (HU-901)
* Presentación de correcciones sobre JWT, roles y permisos (admin y propio usuario, para evitar que un user estándar acceda/altere datos de otro usuario que no sea el propio usuario) y otras cuestiones de seguridad ya enumeradas en la reunión planning. Eliminación de un endpoint “login” duplicado, sin uso real. (HU-902)

* Se advirtió falta de funcionalidad necesaria para el dashboard de administrador (los gráficos no estaban cargando apropiadamente la información necesaria).
* Se reportaron bugs de creación/edición de campañas con estados imposibles: dadas de alta como “finalizadas”, con fecha pasada como “activas” o “proximamente”.
* Se reportó un bug en el conteo de donantes activos, donde desde la api (no desde frontend) se podía establecer a un Admin como donante, cuando esto va contra las reglas del negocio (la ley entiende como donante a la persona que accede al nosocomio con intención de donar, aunque la extracción no llegue a realizarse; de todos modos, esto sólo ocupa a usuarios estándar, no a administradores de la app). Se estableció tomar como donante al usuario que se inscribe exitosamente en una donación. Se conversó sobre la posibilidad ulterior de validar la presencia física en el nosocomio vía escaneo de QR.
* Se notificó de endpoints de inscripción a donaciones repetidos, con datos enviados por frontend que el backend no estaba utilizando (aunque el funcionamiento del flujo fuera correcto, código residual).
* Durante la reunión se registró un bug al inscribir a un usuario a la campaña, el mismo podía inscribirse repetidas veces a la misma campaña (incorrecto en regla de negocio, da información errónea sobre inscriptos y otras métricas).

**Acuerdos:**
* Revisar correcta relación entre pantallas mobile y los endpoints existentes en backend para detectar faltantes, así como una evaluación exhaustiva de la necesidad real de cada una de las pantallas (revisión flujo user y admin en distintas acciones), para codear las necesarias y sólo esas.
* Realizar el cálculo del estado de campañas en backend, permitiendo al admin modificar fechas pero no asignar estado manualmente.
* Revisar a futuro la posibilidad de inclusión de QR en el proceso, por ahora solamente limitar el cálculo para que el resultado sea más acertado; evitando en el proceso el bug de múltiples inscripciones de un user a una misma campaña.
* Revisar la repetición de endpoints y simplificar el proceso de ser necesario.

<a id="acta-2026-09-04"></a>

### 2026-09-04 — Daily 2

**Participantes:** Equipo completo

**Temas tratados:** **Reivisión de avance en correcciones backend. Revisión de legislación específica actualizada (donaciones de sangre)**

**Tareas:**
* Se conversó sobre la necesidad de búsqueda de campaña por grupo sanguíneo.
* Se resolvieron dudas respecto al proceso de donación, necesarias para entender mejor el negocio.
* Presentación de endpoint nuevo para cargar correctamente información al dashboard administrador: campañas por estado, cantidad de donantes por mes, campañas recientes activas y próximas. (HU: 903)
* Presentación del cálculo automático del estado de campaña ante creación/modificación de fechas de inicio y fin (comparadas con la presente). (HU: 903)

**Acuerdos:**
* Se definió que es aceptable como regla de negocio permitir campañas de un solo día.
* Se definió que no pudieran editarse campañas finalizadas para no alterar en caso de auditorías.
* Se pautó seguir trabajando en los bugs/funcionalidades faltantes en backend.

<a id="acta-2026-09-05"></a>

### 2026-09-05 — Daily 3

**Participantes:** Equipo completo

**Temas tratados:** **Revisión de avance en correcciones backend.**

**Tareas:**
* Se presentó la inclusión de 25 centros médicos oficiales de la provincia de Córdoba. Los mismos se encuentran presentes en base de datos y se asocian a una campaña (creación, editable; ambos endpoint solo de admin). El proyecto incluye una visibilización (sólo webapp, todavía no mobile) de las coordenadas recuperadas, así como un link a la página respectiva de cada centro médico. El endpoint quedó público, a fin de ser informativo aún para usuarios no logueados. (HU: 904)
* Se identificó la necesidad de incluir “ver contraseña” en formularios de registro, login (y futuro recuperar contraseña) para cumplir con buenas prácticas y facilitar la experiencia de usuario.
* Se planteó la necesidad de que el usuario estándar pueda ver las campañas a las que se inscribió, o informarle a través de notificación push desde el móvil. Quedará para implementación futura.
* Se reconocieron oportunidades de refactorización tanto en backend como en frontend (webapp).

**Acuerdos:**
* Pendiente revisión exhaustiva de direcciones y coordenadas de los centros médicos, a fin de evitar proveer información incorrecta/desactualizada en la app.
* Pendiente investigar más sobre los modos posibles de informar al user sobre sus inscripciones presentes, pasadas y futuras, a fin de decidir el más conveniente para dispositivo móvil.
* No se halló necesario (al menos de momento) la creación de endpoints de carga, edición ni eliminación de centros médicos, dado que no es un dato que varíe. En futuras iteraciones, podrían ser incluidos estos endpoints para perfil admin, así facilitar la gestión de los mismos por fuera de la base de datos, por personal autorizado pero no necesariamente capacitado en programación. La decisión antedicha supone, de momento, evitar cualquier tipo de campaña de donación de sangre que NO sea llevada a cabo en un centro médico específico, como las móviles que pueden realizarse en plazas o parques, ya que no se dispone de dicha información en db, por lo que sería imposible asignarlas a la hora de crear la campaña. Tales decisiones podrían ser revisadas a posteriori.
* Dado que el eje del trabajo de estas sprints será testing, ciberseguridad y aplicación mobile, se definió NO priorizar la refactorización de front webapp, y limitar la de backend solamente a los puntos que fueran necesarios para mejor comprensión y debug durante las siguientes sprints.

<a id="acta-2026-09-06"></a>

### 2026-09-06 — Daily 4

**Participantes:** Equipo completo

**Temas tratados:** **Revisión de avance en correcciones backend. Revisión de flujo de usuario. Redefinición de pantallas front**

**Tareas:**
* Se presentó la unificación del endpoint de inscripción a donaciones. Se eliminó una view con dicho propósito que había quedado ajena al flujo de usuario y no estaba siendo visible a pesar de que la funcionalidad ya se hallaba correctamente implementada. Se eliminó el endpoint relacionado a esa view, simplificando a su vez el realmente implementado. Se revisó la pertinencia de las validaciones establecidas. (HU: 905)
* Se debatió sobre la eliminación de inscripciones en cascada cuando se elimina un usuario o una campaña en base de datos. Dichas eliminaciones son sólo posibles para admin. Se postuló que podría ser necesario realizar eliminación lógica (ocultar la información) en lugar de física, para potenciales auditorías.
* Se presentó la funcionalidad de recuperar contraseña. La misma consta de views en webapp codeadas de modo muy simple para demostración y testeo. Se conversó sobre los mensajes de validación (buscar el punto justo para avisarle al usuario que se procesó la consulta y puede probar su nueva contraseña SIN expresar casos en que el email puede no existir en base de datos, para no dar información sensible a usuarios no autorizados). El endpoint recibe email y nueva contraseña, el proceso en backend permite actualización (hasheada) de la misma solamente si el email existe en base de datos. Se reconoció explícitamente que este sistema presenta vulnerabilidades: basta con conocer el email de un usuario para modificar su contraseña. Se conversó sobre posibilidad de incluir otro factor de autenticación. (HU: 906)
* Se presentó formulario de contacto para usuarios sin registrar y views dashboard admin (webapp, hechas a modo de muestra y para testeo manual). Campos necesarios: email, asunto y texto; hay booleano de seguimiento para admin. Si el form es persistido exitosamente, puede recuperarse en una view particular de Admin, para verlos todos, ver detalles y marcar cuáles han sido revisados. Permite búsqueda según estado y ordenamiento según fecha. (HU: 907)
* Se conversó sobre el uso de ids autoincrementales en la app (en lugar de UUID). Se argumentó la posible necesidad de cambiar a UUID para brindar la menor información posible sobre los registros en base de datos.
* Se presentó modificación al registro/update del perfil del usuario validando fecha de nacimiento. Una donación (salvando casos puntuales que exceden al alcance actual del proyecto) sólo puede realizarse por mayores de 18 y menores de 65 años. Sin embargo, dado que el formulario de registro es necesario también para administradores (que podrían ser mayores de 65 años), la validación se presenta como una advertencia en el formulario y se corrobora fehacientemente bloqueando la inscripción a la campaña, si el usuario estándar no posee la edad permitida. (HU: 908)
* Se presentaron nuevos campos en edición de perfil de user (endpoint sólo para admin actualmente), donde puede editarse correctamente fecha de nacimiento y tipo de sangre. Se conversó sobre la posibilidad de realizar un endpoint para que el user pueda ver y editar sus propios datos, de hecho tal validación ya existe en backend. (HU: 908)
* Se presentó la feature de cupo de campaña, capaz de ser configurada en creación/edición de campaña por el admin (admite nulo para no mostrar límite; no admite decimales, negativos o 0). Una vez alcanzado el cupo, la campaña pasa automáticamente a estado finalizada y no permite nuevas inscripciones. Se realizaron validaciones para cerrar campañas cuando se disminuye el cupo a menos de los donantes inscriptos (no se pierden donantes, simplemente se evita registrar nuevas inscripciones), así como para procesar las inscripciones de una en una, corroborando la última para que ya bloquee las siguientes y avise al usuario si llega a presentarse el caso. El campo “cupo máximo” se actualiza en todas las views (frontend web app, a modo de testeo para backend), dado que es información útil tanto para potenciales donantes como para admin. Se trabajó con transaccionalidad en base de datos, ya que específicamente en este caso hubo que asegurarse que todas las modificaciones y creaciones se hicieran de modo correcto en las tablas pertinentes, para evitar inconsistencias. (HU: 908)
* Se repasaron los distintos flujos de usuario con las pantallas de mobile mock iniciales. Se definió en el proceso un flujo corregido, con un total tentativo de 15 pantallas. Se definió, asimismo, la asignación de pantallas por estudiante, para que fuera equitativo y permitiese que todxs trabajasen todo el contenido sin resultar bloqueante para otrxs compañerxs.
* Atendiendo a la necesidad posterior de auditorías, se identificaron las pantallas (y sus endpoints) que son principales candidatas a auditar: lectura y edición de usuarios (sólo admin, ahí se dispone información sensible sobre datos de los usuarios); inscripciones a donaciones, creación y edición de campaña, dada la posibilidad de ataque DDoS por altas/modificaciones reiteradas en corto lapso (aunque los últimos dos son de admin).

**Acuerdos:**
* Dado que el escenario de eliminación no fue considerado el más inmediato y probable, se descartó generar eliminaciones lógicas hasta nuevo aviso o solicitud del cliente.
* Se resolvió, al menos temporalmente, mantener solo la recuperación de contraseña básica, aún con la vulnerabilidad ya comentada. Razones: 1. no incluir complejidad extra en backend (un template y service de mail sending para realizar el aviso al user en su email asignado), 2. potencial validación desde mobile por otros factores de autenticación específicos de tales dispositivos. El proceso (y el endpoint) quedan sujetos a solicitud del cliente y posibilidades técnicas.
* Si bien los endpoints de contacto son suficientes para el post del mensaje del invitado y la lectura (y trackeo) por parte del administrador, se resolvió que, a menos que el cliente solicite lo opuesto, la respuesta al mensaje deberá hacerse vía email (por fuera de la app), para evitar agregar complejidad en la plataforma. Nuevos endpoints de respuesta y lectura de la misma deberían reflejarse en un sistema de comunicación asincrónico dentro de la plataforma, algo que excede el alcance actual del producto.
* Se resolvió, al menos de momento y con posibilidad de modificación según necesidad del cliente, permanecer con ids autoincrementales, dado que la información no reviste extremo carácter sensible. Sin minimizar su importancia, la información más sensible son los datos de contacto del usuario; la única información de salud es su tipo de sangre (no fehaciente) y a las campañas a las que tuvo intención de ir a donar, lo cual tampoco implica necesaria asistencia, ni permite ubicarle en tiempo y espacio. Por parte de los hospitales, la información es totalmente pública: direcciones, teléfonos, campañas de donación. La modificación y la lectura indebida han sido controladas por otros medios: rigurosa asignación de roles e imposibilidad de elevación de permisos.
* Evaluado el flujo de usuario, la cantidad de pantallas vigentes y pertinencia de los endpoints ya desarrollados, se consideró posible reutilizar la futura activity de register para realizar la vista detalle/edición de usuario. Cabe la posibilidad de que, en dicho caso, sea necesario realizar un endpoint más específico, algo que se analizará exhaustivamente más adelante.
* Indagar sobre el mejor modo de proteger los endpoints posiblemente vulnerables ante ataques DDoS, generando a su vez logs para auditoría.

---

## Sprint 1

- [2026-09-07 — Planning](#acta-2026-09-07)
- [2026-09-09 — Daily 1](#acta-2026-09-09)
- [2026-09-11 — Daily 2](#acta-2026-09-11)
- [2026-09-14 — Review](#acta-2026-09-14)
- [2026-09-15 — Retrospective](#acta-2026-09-15)

<a id="acta-2026-09-07"></a>

### 2026-09-07 — Planning

**Participantes:** Equipo completo

**Temas tratados:**
* Definir el Sprint Goal.
* Lectura y refinamiento de Product Backlog.
* Construcción de Sprint Backlog.
* [Poker planning](https://github.com/AMMAIA-2026/SangreYa/wiki/Bitacora).
* Pasaje de US a Kanban.

**Tareas:**
* Revisar y refinar las US priorizadas del Product Backlog.
* Seleccionar para el Sprint 1 las US de registro, inicio de sesión, recuperación de contraseña, crud de campañas, consulta de centros, administración de usuarios, contacto, dashboard y contenido institucional.
* Descomponer las US en TK y cargarlas en el Kanban.
* Estimar las tareas mediante Poker Planning y agregar valores escala Fibonacci a las US.
* Asignar tareas de codificación y testeo atendiendo disponibilidad del equipo.
* Asignar segmentos de las tareas de documentación, priorizando que todos los miembros intervengan en cada documento.

**Acuerdos:**
* **Definir el Sprint Goal: Finalizar las pantallas mobile necesarias para ofrecer flujos de usuario claros y funcionales.**
* División de tareas según responsable.
* No conectar la aplicación Mobile a Backend en esta primera instancia.
* Priorizar las funcionalidades necesarias para el registro, login y flujo según usuario.
* Mantener flexible el diseño de las plantillas figma, ante la posible necesidad de modificar el flujo de usuario (o la falta de pantallas intermedias necesarias).
* Centrarse test cases en Registro, Login, y si hubiera tiempo, Recuperar contraseña.
* Centrarse test cases mobile, de validaciones y navegación frontend, dejando como secundarios los de backend.
*  Mantener las consultas públicas de campañas, centros e información institucional.
* Registrar cada avance y pendiente en el tablero del proyecto de modo autónomo y expedito.
* Dejar para el siguiente sprint las funcionalidades que no alcanzaran a integrarse o probarse completamente.

<a id="acta-2026-09-09"></a>

### 2026-09-09 — Daily 1

**Participantes:** Equipo completo

**Temas tratados:**
* Correcciones menores a plantillas.
* Presentación de borrador IEEE-830.
* Presentación de avances mobile.

**Tareas:**
* El desarrollo de las primeras activities dejó patente la necesidad de incluir un menú hamburguesa, hasta ahora no contemplado en las plantillas Figma.
* El borrador IEEE-830 sirvió de base para la correcta elaboración de la documentación relacionada a testing y cibersecurity.
* Se notificaron los diversos avances mobile.
* Los miembros que habían finalizado sus tareas asignadas se abocaron a trabajar con quienes aún las tenían pendientes (pair programming) o tomaron nuevas tareas prioritarias para este sprint.

**Acuerdos:**
* Realizar actualización a postiriori de las plantillas Figma.
* Tener listas para la próxima daily los borradores de los documentos de ciberseguridad y testing (basándose en IEEE830 y en documentaciones específicas aportadas por los módulos).
* Continuar utilizando pair programming cuando un integrante requiera apoyo para finalizar una tarea.
* Realizar cada integración de activities pendientes a los flujos de usuario necesarios.
* Notificar a todo el equipo ante cualquier bloqueo percibido.

<a id="acta-2026-09-11"></a>

### 2026-09-11 — Daily 2

**Participantes:** Equipo completo

**Temas tratados:**
* Presentación de borradores de Plan de Pruebas, Planilla Test Cases, Plan de Seguridad.
* Presentación de avances mobile.
* Corroboración de flujos de usuario.

**Tareas:**
* Se analizaron los flujos de usuario, específicamente diferenciando Admin (datos hardcodeados) para posibilitar acceso a dashboard y parte de la aplicación relacionada a gestión (ABM de Campañas, lectura de Mensajes enviados, vista de usuarios).
* Asignación de los casos de prueba de la Plantilla Test Cases, priorizando mobile.
* Se notificaron los diversos avances mobile.

**Acuerdos:**
* Priorizar la finalización de pantallas Register, Login y Recuperar contraseña, que son parte del módulo a testear.
* Continuar utilizando pair programming cuando un integrante requiera apoyo para finalizar una tarea.
* Realizar cada integración de activities pendientes a los flujos de usuario necesarios.
* Notificar a todo el equipo ante cualquier bloqueo percibido.

<a id="acta-2026-09-14"></a>

### 2026-09-14 — Review

**Participantes:** Equipo completo

**Temas tratados:**
* Presentación del desarrollo a Stakeholder.

**Tareas:**
* Realización de un video de 5 minutos donde se ven todas las pantallas entregadas y principales flujos.
* Recepción de correcciones posibles.
* El video Review puede verse en [el siguiente link](https://drive.google.com/file/d/1c3HokjB2sjgMhZpe_izRJyHWojE5q-rJ/view)

**Acuerdos:**
* Asignación de integrante para la realización del video y, de ser necesaria, su edición.

<a id="acta-2026-09-15"></a>

### 2026-09-15 — Retrospective

**Participantes:** Equipo completo

**Temas tratados:**
* Puesta en común sobre el funcionamiento durante sprint.
* Revisión de modos de trabajo.
* Revisión de acuerdos.

**Tareas:**
* Conversación sobre modos de trabajo y su efectividad.
* Evaluación de la distribución y seguimiento de las tareas.
* Análisis de las dificultades y bloqueos encontrados durante el desarrollo mobile.
* Revisión de la coordinación necesaria entre mobile, backend, testing y documentación.
* Revisión de los acuerdos establecidos en retrospectivas anteriores.
* Identificación de aspectos positivos y dificultades surgidas durante el Sprint.

**Acuerdos:**
* Priorizar la conexión a backend, fundamental para el correcto funcionamiento de la aplicación.
* Revisar la necesidad de otras pantallas Figma no realizadas hasta la fecha.
* Priorizar la redacción de nuevos test cases.
* Continuar utilizando pair programming cuando un integrante requiera apoyo para finalizar una tarea.
* Luego de la asignación específica y equitativa de tareas, dejar vía libre a poder tomar otras según disponibilidad.
* Notificar a todo el equipo ante cualquier bloqueo percibido.

---

## Sprint 2

- [2026-09-16 — Planning](#acta-2026-09-16)
- [2026-09-22 — Daily 1](#acta-2026-09-22)
- [2026-09-29 — Daily 2](#acta-2026-09-29)
- [2026-09-30 — Daily 3](#acta-2026-09-30)
- [2026-10-02 — Daily 4](#acta-2026-10-02)
- [2026-10-05 — Daily 5](#acta-2026-10-05)
- [2026-10-07 — Daily 6](#acta-2026-10-07)
- [2026-10-09 — Daily 7](#acta-2026-10-09)
- [2026-10-12 — Daily 8](#acta-2026-10-12)
- [2026-10-13 — Review](#acta-2026-10-13-review)
- [2026-10-13 — Retrospective](#acta-2026-10-13-retrospective)

<a id="acta-2026-09-16"></a>

### 2026-09-16 — Planning

**Participantes:** Equipo completo

**Temas tratados:**
* Definir el Sprint Goal.
* Lectura y refinamiento de Product Backlog.
* Construcción de Sprint Backlog.
* [Poker planning](https://github.com/AMMAIA-2026/SangreYa/wiki/Bitacora).
* Pasaje de US a Kanban.

**Tareas:**
* Revisar y refinar las US priorizadas del Product Backlog.
* Seleccionar para el Sprint 2 las US de conexión entre la API y registro, inicio de sesión, recuperación de contraseña, crud de campañas, consulta de centros, administración de usuarios, contacto y dashboard administrativo.
* Descomponer las US en TK y cargarlas en el Kanban.
* Estimar las tareas mediante Poker Planning y agregar valores escala Fibonacci a las US.
* Asignar tareas de codificación y testeo atendiendo disponibilidad del equipo.
* Asignar segmentos de las tareas de documentación, priorizando que todos los miembros intervengan en cada documento.

**Acuerdos:**
* **Definir el Sprint Goal: Finalizar las conexiones correspondientes entre backend y pantallas mobile necesarias para ofrecer flujos de usuario claros y funcionales.**
* División de tareas según responsable.
* Centrarse test cases en Registro, Login y Recuperar contraseña.
* Centrarse test cases mobile, de validaciones y navegación frontend, dejando como secundarios los de backend.
* Registrar cada avance y pendiente en el tablero del proyecto de modo autónomo y expedito.
* Dejar la aplicación mobile andando y conectada, lista para la entrega final.

<a id="acta-2026-09-22"></a>

### 2026-09-22 — Daily 1

**Participantes:** Equipo completo

**Temas tratados:**
* Catch-up de TKs ya realizadas.

**Tareas:**
* Comenzar con las conexiones que se encontraban bloqueadas por las TKs de Melina y el deploy de backend.
* Se notificaron los diversos avances mobile.
* Se despejaron dudas que surgieron durante el desarrollo.
* Los miembros que habían finalizado sus tareas asignadas se abocaron a trabajar con quienes aún las tenían pendientes (pair programming) o con la documentación.

**Acuerdos:**
* Tener casi todo terminado o a casi terminar para revisar en la próxima daily.
* Tener listas para la próxima daily los borradores de los documentos de ciberseguridad y testing (basándose en IEEE830 y en documentaciones específicas aportadas por los módulos).
* Continuar utilizando pair programming cuando un integrante requiera apoyo para finalizar una tarea.
* Realizar conexión de activities pendientes al backend.
* Notificar a todo el equipo ante cualquier bloqueo percibido.

<a id="acta-2026-09-29"></a>

### 2026-09-29 — Daily 2

**Participantes:** Equipo completo

**Temas tratados:**
* Revisión de lo realizado hasta el momento.
* Revisión de consignas dadas por los profesores.

**Tareas:**
* La revisión realizada sirvió para ayudar al equipo a identificar qué está en condiciones de ser entregado, qué queda por mejorar y qué queda por hacer.
* Se presentó planilla de Test Cases.
* Se notificaron los diversos avances mobile.
* Los miembros que ya finalizaron sus tareas asignadas se abocaron a trabajar con la documentación.

**Acuerdos:**
* Completar planilla de Test Cases. Utilizar tag #Ciberseguridad para aquellos casos que pertenezcan a esa materia.
* Continuar utilizando pair programming cuando un integrante requiera apoyo para finalizar una tarea.
* Reunirse para hacer escaneo al proyecto y sacarse dudas.
* Notificar a todo el equipo ante cualquier bloqueo percibido.
* Actualizar README.md.
* Actualizar wiki.

<a id="acta-2026-09-30"></a>

### 2026-09-30 — Daily 3

**Participantes:** Equipo completo + profesor Alejandro Santangelo

**Temas tratados:**
* Primera sesión: Explicación y revisión del proyecto (backend + mobile).
* Segunda sesión: Reunión con el profesor de Proyecto Integrador II para despejar dudas con respecto a las correcciones recibidas.

**Tareas:**
* La breve explicación que dio Guillermo sirvió para entender un poco los cambios que se realizaron en el backend.
* Se resolvieron dudas con respecto a la materia Proyecto Integrador II.
* Los miembros del equipo lograron entender qué se evalúa, qué hace falta mejorar y qué ya esta hecho correctamente.

**Acuerdos:**
* Continuar la explicación y revisión del proyecto en una segunda reunión.
* Contactar al profesor ante cualquier inconveniente que se presente (que lo involucre).
* Continuar utilizando pair programming cuando un integrante requiera apoyo para finalizar una tarea.
* Actualizar README.md.
* Actualizar wiki.

<a id="acta-2026-10-02"></a>

### 2026-10-02 — Daily 4

**Participantes:** Equipo completo

**Temas tratados:**
- Elaboración y completado parcial de las planillas de testing manual.

**Tareas:**
- Se completaron parcialmente las planillas de casos de prueba manuales.
- Se avanzó en la documentación de las pruebas realizadas sobre la aplicación.

**Acuerdos:**
- Continuar completando las planillas de testing manual.
- Registrar los casos de prueba correspondientes y actualizar su estado según los resultados obtenidos.

<a id="acta-2026-10-05"></a>

### 2026-10-05 — Daily 5

**Temas tratados:**
* Avances en las pruebas automatizadas de API e integración del login.
* Ajustes del registro y la recuperación de contraseña.

**Tareas:**
* Se presentaron al resto del equipo la colección de pruebas con Newman y las primeras pruebas del login con MockWebServer.
* Se comentaron los ajustes para enviar la confirmación de contraseña en la recuperación y unificar las validaciones de contraseña entre los formularios.

**Acuerdos:**
* Continuar ampliando las pruebas automatizadas a los demás módulos de la aplicación.
* Registrar resultados y hallazgos en la planilla de Test Cases para orientar las correcciones.

<a id="acta-2026-10-07"></a>

### 2026-10-07 — Daily 6

**Temas tratados:**
* Resultados de las pruebas de API y avances en las pruebas unitarias.
* Correcciones de validación en el registro.

**Tareas:**
* Se compartieron con el equipo los resultados de la ejecución de Newman sobre los módulos de la API y su registro en la planilla de Test Cases.
* Se presentaron avances de pruebas unitarias de contacto, perfil y login, junto con la corrección que limita el DNI a 7 u 8 dígitos numéricos.

**Acuerdos:**
* Consolidar los reportes y las evidencias de las pruebas realizadas.
* Priorizar las correcciones de los hallazgos de registro, sesión y permisos, manteniendo actualizada la planilla.

<a id="acta-2026-10-09"></a>

### 2026-10-09 — Daily 7

**Temas tratados:**
* Resultados de las pruebas JVM y revisión de accesibilidad.
* Corrección del filtro de campañas activas.

**Tareas:**
* Se presentaron al equipo los reportes de las 24 pruebas unitarias y 5 de integración aprobadas en debug y release, junto con la cobertura JaCoCo y la actualización de Test Cases.
* Se comentaron la corrección del filtro de campañas activas y los hallazgos de la revisión con TalkBack y Accessibility Scanner.

**Acuerdos:**
* Avanzar con las correcciones de etiquetas, contraste y controles táctiles detectadas en accesibilidad.
* Preparar la automatización de los flujos críticos de la interfaz y consolidar las evidencias de cada caso.

<a id="acta-2026-10-12"></a>

### 2026-10-12 — Daily 8

**Temas tratados:**
* Automatización de los flujos críticos con Espresso.
* Avances del reproductor de video y preparación del APK.

**Tareas:**
* Se presentaron al resto del equipo los tres flujos Espresso de registro/login, gestión de campañas y consulta/inscripción, con resultados aprobados registrados en Test Cases.
* Se compartieron los avances del reproductor de video, las correcciones de avisos de listas vacías y del Dashboard, y los ajustes de compilación para preparar el APK.

**Acuerdos:**
* Consolidar las evidencias y la documentación para la entrega final del Sprint 2.
* Corroborar la instalación del artefacto y los recorridos principales de la aplicación integrada.

<a id="acta-2026-10-13-review"></a>

### 2026-10-13 — Review

**Participantes:** Equipo completo

**Temas tratados:**
- Presentación del desarrollo realizado durante el Sprint 2 al Stakeholder.
- Puesta en funcionamiento del apartado **Contáctanos**, permitiendo que los usuarios puedan enviar consultas, dudas o mensajes al administrador.
- Incorporación de la opción para mostrar u ocultar las contraseñas ingresadas mediante el ícono del ojo, facilitando su visualización durante el registro y el inicio de sesión.
- Implementación de flechas de regreso para mejorar la navegación entre las distintas pantallas de la aplicación.
- Unificación de la estética de las páginas, buscando mantener una interfaz visual coherente y una experiencia de usuario más uniforme.
- Revisión de los avances realizados durante las reuniones anteriores.

**Tareas:**
- Continuar con las tareas pendientes y opcionales correspondientes al Sprint 2.
- Revisar y corregir posibles errores de funcionamiento y detalles visuales en las distintas pantallas.
- Verificar que las funcionalidades implementadas respondan correctamente a los requisitos establecidos.
- Mantener una comunicación constante entre los integrantes para compartir avances, resolver dudas y evitar superposiciones de tareas.
- Identificar las tareas restantes y reorganizarlas cuando sea necesario para favorecer la participación de todos los integrantes.

**Acuerdos:**
- Se cumplió con los acuerdos establecidos previamente, procurando mantener el trabajo organizado y avanzar de acuerdo con los objetivos del Sprint 2.
- Se acordó evitar realizar funcionalidades o modificaciones que excedan lo solicitado en la consigna, priorizando el cumplimiento de los requisitos establecidos y la correcta implementación de lo necesario.
- En retrospective se renovarán los acuerdos de trabajo para la siguiente etapa, manteniendo una comunicación clara y una organización que permita realizar un seguimiento de las tareas pendientes.
- Se acordó priorizar el trabajo en equipo, compartir los conocimientos adquiridos y colaborar ante las dificultades que puedan surgir durante el desarrollo.

<a id="acta-2026-10-13-retrospective"></a>

### 2026-10-13 — Retrospective

**Participantes:** Equipo completo

**Temas tratados:**
- Puesta en común sobre el funcionamiento del equipo durante el Sprint 2.
- Evaluación de la coordinación y la comunicación entre los integrantes, teniendo en cuenta los acuerdos establecidos en la Retrospective 1.
- Revisión de la distribución de tareas y de la participación de los integrantes durante el desarrollo.
- Identificación de dificultades relacionadas con la interpretación de las consignas y la planificación del trabajo.
- Evaluación general del estado del proyecto antes de su entrega y revisión de los aspectos que podrían requerir modificaciones.
- Identificación de posibles mejoras futuras relacionadas con la ciberseguridad y la recuperación de contraseñas.

**Tareas:**
- Esperar la corrección y las devoluciones docentes para identificar posibles errores, aspectos incompletos o modificaciones necesarias.
- Realizar los ajustes correspondientes a partir de las observaciones recibidas, priorizando los requisitos solicitados por la cátedra.
- Revisar y mejorar el mecanismo de recuperación de contraseñas para reforzar la seguridad y evitar que una persona pueda cambiar la contraseña de otra utilizando únicamente su dirección de correo electrónico.
- Identificar posibles mejoras de ciberseguridad que puedan incorporarse en futuras etapas del proyecto.
- Aplicar los nuevos acuerdos de organización y distribución de tareas durante el próximo Sprint.

**Acuerdos:**
- Se destacó que el equipo logró trabajar de manera coordinada y mantener una buena comunicación, cumpliendo con lo planteado en la Retrospective 1. El entendimiento entre los integrantes permitió que las actividades fluyeran correctamente y que se pudiera avanzar de manera conjunta en el desarrollo del proyecto.
- Se acordó continuar fortaleciendo la distribución equitativa de las tareas, mejorando la organización y aprendiendo a ceder espacio a otros integrantes para que todos puedan participar y aportar sus conocimientos.
- Se estableció la importancia de esperar las consignas y los lineamientos de la cátedra antes de comenzar determinadas tareas, evitando adelantar trabajo sobre requisitos que todavía no están definidos. Esto permitirá reducir errores, retrabajos y demoras innecesarias.
- Se acordó priorizar soluciones acordes con el nivel de formación del equipo y los objetivos académicos del proyecto. Se buscará resolver los requisitos de manera sencilla y efectiva, evitando agregar complejidad o funcionalidades que no sean necesarias para cumplir con la consigna.
- Se reconoció que el proyecto tiene un grado de avance importante y que se realizó una revisión general consciente de las funcionalidades implementadas. Sin embargo, debido a la amplitud del proyecto, se esperará la corrección docente para confirmar si es necesario realizar ajustes adicionales.
- Se acordó tomar las observaciones y los errores que puedan surgir como oportunidades de aprendizaje, manteniendo una actitud abierta a las correcciones y priorizando la mejora continua del proyecto.
- Se estableció que los acuerdos de trabajo se revisarán y renovarán para el siguiente Sprint, haciendo especial hincapié en la planificación, la comunicación, la distribución de tareas y el respeto por los requisitos establecidos.
- Se identificó la ciberseguridad como un aspecto a seguir fortaleciendo, especialmente en el proceso de recuperación de contraseñas, con el objetivo de mejorar la protección de las cuentas y la información de los usuarios.
