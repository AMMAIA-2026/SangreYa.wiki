Los aspectos a considerar en este área se encuentran en el siguiente [documento](https://docs.google.com/document/d/1DOudGQ9sYOEkfbP26PhJ34oJs4rLzlL1/edit?usp=sharing&ouid=110994530837453167663&rtpof=true&sd=true).

----

# Registros de seguridad (logs)

**Responsable:** Melina Bruvera

### settings.py (líneas 175-208)

![settings.py líneas 175-208](https://drive.google.com/file/d/1bmWRZ9CpTbJrsKSvnOzsNUvgBOjOqAoE/view?usp=drive_link)

### security_log.py (líneas 11-39)

![security_log.py líneas 11-39](https://drive.google.com/file/d/17Lc6XY5bPc57OgYKx3b3-aAffKtXDrJT/view?usp=drive_link)

### Eventos que se registran

- Intentos de inicio de sesión fallidos
- Accesos denegados
- Cambios de rol
- Modificaciones administrativas

Los registros **no guardan contraseñas ni tokens**.
