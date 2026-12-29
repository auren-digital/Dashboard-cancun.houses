# Cancún Houses Dashboard

Panel administrativo estático con inicio de sesión contra la API, resumen, listado de reservaciones, cambio de estado y propiedades activas.

## Configuración
Antes de publicar, define `window.CANCUN_HOUSES_API` antes de cargar `app.js`, o reemplaza el origen de ejemplo en ese archivo por la URL HTTPS final de la API. El panel no contiene credenciales ni datos de huéspedes ficticios.

## Seguridad y despliegue
- Requiere API desplegada y una cuenta owner creada mediante el script seguro del backend.
- HTTPS obligatorio.
- El token se conserva en localStorage en esta primera versión; para endurecimiento de producción se recomienda migrar a cookies HttpOnly/SameSite.
- Los permisos y validaciones se aplican en la API, no en la interfaz.
- Los secretos pertenecen únicamente al entorno del servidor; nunca deben añadirse al frontend ni al repositorio.
