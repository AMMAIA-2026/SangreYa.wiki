
# Recuperación de contraseña deshabilitada (prueba piloto)

**Responsable:** Astrid Luppi

### views.py (clase RecuperarPasswordView)
[Captura antes de la modificación: https://drive.google.com/file/d/1Mpr57_EAZu-Py61jsrh-ON8Yq1MQOLs4/view?usp=drive_link ]
[captura después de la modificación: https://drive.google.com/file/d/1Y760O1Cfb5cMjC3hbdJtsCVM4ykuaVAq/view?usp=drive_link
https://drive.google.com/file/d/1zx9hvinKLH8TCoRQ9kQYxE7MVTAb-sf5/view?usp=drive_link]

### urls.py (ruta recuperar-password/)
[captura antes]
[captura después]

### Qué se hizo
- El endpoint público permitía cambiar la contraseña de cualquier usuario solo con su email.
- Quedó momentáneamente deshabilitado: es una prueba piloto.
- En views.py se cambió AllowAny por IsAdminUser.
- En urls.py se comentó la ruta recuperar-password/.
- A futuro se usará un token temporal enviado al correo.

### Pull Request
[https://github.com/AMMAIA-2026/Proyecto2026/pull/150]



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

