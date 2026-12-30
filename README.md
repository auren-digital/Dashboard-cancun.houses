# Bienvenido a casa, bienvenido a Cancún — Dashboard

Panel administrativo estático. La conexión con la API se configura por separado mediante
`window.CANCUN_HOUSES_API` o el valor de respaldo definido en `app.js`.

## Despliegue automático en Hostinger

El workflow `.github/workflows/deploy-hostinger.yml` publica el contenido del repositorio
en cada push a `main` y también permite ejecución manual desde GitHub Actions.

Antes de que el primer despliegue pueda ejecutarse, configura estos **GitHub Actions
Repository Secrets** en Settings → Secrets and variables → Actions → New repository secret:

| Secret | Valor |
|---|---|
| `HOSTINGER_FTP_SERVER` | Host FTP de Hostinger, sin `ftp://` |
| `HOSTINGER_FTP_USERNAME` | Usuario FTP creado en Hostinger |
| `HOSTINGER_FTP_PASSWORD` | Contraseña de ese usuario FTP |
| `HOSTINGER_FTP_SERVER_DIR` | Directorio remoto de publicación, con barra final |

Ejemplo de formato de directorio: `/public_html/`. Usa la ruta real asignada al dominio
del dashboard; no publiques sobre el directorio de otro sitio.

El workflow valida que existan `index.html`, `styles.css` y `app.js` antes de publicar.
No contiene credenciales ni valores de producción. El despliegue requiere que los cuatro
secrets estén configurados y que el usuario FTP tenga permisos de escritura en el directorio.
