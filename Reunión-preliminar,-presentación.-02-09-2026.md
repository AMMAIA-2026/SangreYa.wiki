## 02/09/2026 - Sprint 0 - Equipo completo.
## Reunión de presentación.
## Temas tratados: 
**Presentación de integrantes, puesta a punto sobre problemática y producto.**
- Dada la reagrupación institucional, se incorporaron al equipo dos nuevos miembros y los 6 vigentes se presentaron.
- Se les otorgó a los nuevos miembros permisos de admin correspondiente a la organización de github, el repositorio y otros espacios de trabajo colaborativo. 
- Se interiorizó a los nuevos miembros sobre la problemática del proyecto. Ellos presentaron sus consultas respecto al modelo de negocio y las implementaciones ya realizadas.

En base a la conversación dada, se modificaron ciertas cuestiones de implementación teniendo en cuenta las reglas de negocio. Pueden destacarse:
→ Transformación de categorías almacenadas en base de datos a enums, para evitar complejidad extra en el sistema de datos y facilitar la velocidad y modo de respuesta de la aplicación. Grupo sanguíneo, rol de usuario y estado de campaña fueron los candidatos de este cambio. Este cambio incluye la eliminación del rol “invitado”, ya que al no estar registrado, no tiene mayor uso para el backend (se puede definir como no autenticado tanto en backend como frontend).
→ Posibilidad de sacar Superadmin Django (DRF) para acotar el margen de vulnerabilidad de la API. Que toda acción sobre db sea realizada por personal capacitado y autorizado, y no se disponga de un tablero más “amigable” para que con solo una contraseña y un usuario se pueda ver y modificar la base de datos.
→ Agregar validaciones básicas y longitudes en registros y ediciones de usuario: nombres y apellidos sólo alfabéticos con máximo en 25 caracteres; dni sólo numérico de 7 u 8 caracteres; contraseña con mínimo una mayúscula, una minúscula, un número, un caracter especial y largo mínimo 10 caracteres
→ Agregar validaciones y corregir longitudes en registros y ediciones de campañas. 
→ Corrección de JWT y seguridad de la app. Evitar que los roles sean modificados por fuerza (admin es sólo posible vía base de datos; si el cliente solicitara una forma más autónoma, la misma debería hacerse cuidando de no habilitar esta función a usuarios no autorizados). Utilización apropiada de JWT para definir permisos. Arreglo del refresco de JWT. Ocultar Secret_Key de JWT en .env y no dejarlo visible en el código.
→ Necesidad de integración de geolocalización, al tratarse de una aplicación mobile que debe señalizar claramente la ubicación de los nosocomios.
→ Necesidad de incluir centros de salud reales en db para efectivizar geolocalización.
→ Necesidad de agregar método de recuperación de contraseña.

## Tareas:
- Creación del repositorio y asignación de permisos.
- Incorporación de nuevos miembros y presentación.
- Puesta al día del estado del proyecto y preguntas sobre el mismo.

## Acuerdos:
- Avanzar en las correcciones backend.
- Comenzar con mocks de maquetación mobile.
- Revisar exhaustivamente el código backend, con el fin de encontrar otras oportunidades de mejora.
- Revisión de RF, RNF, HU e issues anteriores; puesta a punto de las mismas para llevar a cabo la planning oficial el 07/09/2026.