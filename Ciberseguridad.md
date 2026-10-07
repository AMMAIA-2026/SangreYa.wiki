


----



Los aspectos a considerar en este área se encuentran en el siguiente [documento](https://docs.google.com/document/d/1DOudGQ9sYOEkfbP26PhJ34oJs4rLzlL1/edit?usp=sharing&ouid=110994530837453167663&rtpof=true&sd=true).

----

# Registros de seguridad (logs)

**Responsable:** Melina Bruvera

### settings.py (líneas 175-208)
https://drive.google.com/file/d/1bmWRZ9CpTbJrsKSvnOzsNUvgBOjOqAoE/view?usp=drive_link

### security_log.py (líneas 11-39)
https://drive.google.com/file/d/17Lc6XY5bPc57OgYKx3b3-aAffKtXDrJT/view?usp=drive_link

### Eventos que se registran
- Intentos de inicio de sesión fallidos
- Accesos denegados
- Cambios de rol
- Modificaciones administrativas

Los registros **no guardan contraseñas ni tokens**.

POLÍTICA A — Gestión de secretos y configuración
Riesgos: exposición de SECRET_KEY, DEBUG=True en producción, hosts no restringidos.
Controles: SECRET_KEY vía variable de entorno con RuntimeError si falta; DEBUG y ALLOWED_HOSTS leídos desde .env, con default seguro. Evidencia: settings.py líneas 27-40.
Frecuencia: revisión antes de cada deploy.
Responsables: Astrid, Marcela.

POLÍTICA B — Autenticación y autorización
Riesgos: acceso no autorizado a endpoints, tokens de larga duración, reutilización de tokens tras logout.
Controles: VersionedJWTAuthentication, IsAuthenticated por default, SIMPLE_JWT con rotación y blacklist de refresh tokens. Evidencia: settings.py líneas 157-173.
Frecuencia: una vez por sprint.
Responsables: Irina, Guillermo.

POLÍTICA C — Recuperación de contraseña y anti fuerza bruta
Riesgos: enumeración de usuarios válidos, intentos ilimitados de login/recuperación.
Controles: respuesta genérica idéntica exista o no el email (RNF-06); pendiente throttling/rate limiting según devolución del profesor. Evidencia: caso de prueba TK-65.
Frecuencia: una vez por sprint y antes de cada release.
Responsables: Marcela, Abigail.

POLÍTICA D — Privacidad y minimización de datos
Riesgos: exposición de datos personales de donantes en logs o respuestas de la API.
Controles: los logs de seguridad registran evento y usuario, sin contraseñas ni datos sensibles. Evidencia: security_log.py.
Frecuencia: una vez por sprint.
Responsables: Melina, Irina.

POLÍTICA E — Dependencias y cadena de suministro
Riesgos: librerías con vulnerabilidades conocidas, dependencias sin actualizar.
Controles: revisión periódica de requirements.txt / build.gradle; actualización de versiones con vulnerabilidades reportadas.
Frecuencia: una vez por sprint.
Responsables: Abigail, Guillermo.

POLÍTICA F — Logs, incidentes y disponibilidad
Riesgos: falta de trazabilidad ante accesos denegados o fallas de login; pérdida de logs.
Controles: settings.py 175-208; security_log.py 11-39 (ver sección "Registros de seguridad" de Melina más arriba).
Frecuencia: revisión semanal de logs.
Responsables: Melina, Marcela (seguimiento).

Nota: se propone a Marcela como responsable de seguimiento general de esta matriz en los próximos sprints.