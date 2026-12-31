# Bienvenido a casa, bienvenido a Cancún — Dashboard

Panel administrativo estático de páginas independientes para gestionar exclusivamente Hornos y Lima.

## Módulos
- `index.html`: inicio y resumen operativo.
- `reservaciones.html`: búsqueda, filtros y actualización de estado.
- `calendario.html`: estancias por rango de fechas y propiedad.
- `propiedades.html`: edición de nombre, descripción, capacidad, habitaciones, baños, tarifa base e imagen.
- `huespedes.html`: directorio agrupado por correo.
- `pagos.html`: consulta de pagos registrados y captura manual de efectivo/transferencia/otros.
- `contenido.html`: índice editorial del sitio público. La edición CMS aún no está habilitada.
- `configuracion.html`: conexión API, sesión y notas de seguridad.

## Conexión API
Edita `config.js` y define la URL base que termina en `/api/v1`:
```js
window.CANCUN_HOUSES_API = 'https://TU-API-PUBLICA/api/v1';
```
No coloques aquí JWT, contraseñas, credenciales de MySQL ni secretos. El inicio de sesión usa `POST /admin/auth/login`; la sesión se conserva en almacenamiento local del navegador y las peticiones administrativas usan Bearer token.

## Endpoints administrativos consumidos
- `GET /admin/me`
- `GET /admin/bookings`
- `PATCH /admin/bookings/:id/status`
- `GET /admin/calendar?from=YYYY-MM-DD&to=YYYY-MM-DD&propertyId=UUID`
- `GET /admin/guests`
- `GET /admin/payments`
- `POST /admin/payments/manual`
- `PATCH /admin/properties/:id`
- `GET /properties`

Los endpoints de calendario, huéspedes y pagos se añadieron a la API. Los pagos manuales registran un pago ya recibido; no cobran ni sustituyen una pasarela. El contenido editorial requiere un módulo CMS/API independiente.

## Despliegue automático en Hostinger
El workflow `.github/workflows/deploy-hostinger.yml` valida los ocho documentos HTML y los recursos comunes en cada push a `main`. Para habilitar la publicación configura estos Repository Secrets en Settings → Secrets and variables → Actions:

| Secret | Valor |
|---|---|
| `HOSTINGER_FTP_SERVER` | Host FTP de Hostinger, sin protocolo |
| `HOSTINGER_FTP_USERNAME` | Usuario FTP |
| `HOSTINGER_FTP_PASSWORD` | Contraseña FTP |
| `HOSTINGER_DASHBOARD_FTP_SERVER_DIR` | Directorio remoto exclusivo del dashboard, con barra final |

Usa una carpeta independiente de la web pública y de la API. Si falta un secreto, la validación termina correctamente y el paso de publicación se omite; no se intenta subir archivos a una ruta desconocida.
