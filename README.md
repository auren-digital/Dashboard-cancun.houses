# Bienvenido a casa, bienvenido a Cancún — Panel de administración

Panel administrativo de la plataforma **Bienvenido a casa, bienvenido a Cancún**, con acceso mediante API, resumen de reservaciones, cambio de estados y gestión de propiedades.

## Configuración
Define `window.CANCUN_HOUSES_API` antes de cargar `app.js`, o configura el origen HTTPS definitivo de la API. El panel no debe contener credenciales ni secretos.

## Seguridad y despliegue
- Requiere API desplegada y cuenta owner creada mediante el script del backend.
- HTTPS obligatorio.
- La versión actual conserva token en almacenamiento local; para producción se recomienda migrar a cookies HttpOnly/SameSite.
- Los permisos y validaciones se aplican en la API.
- Los secretos solo viven en el entorno del servidor.