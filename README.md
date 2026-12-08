# Catalunya Roleplay · web

Web del servidor de ER:LC **Catalunya Roleplay**. Es una página estática (se publica con GitHub Pages)
que usa **Google Apps Script** como servidor: ahí se guardan anuncios, agenda, galería, normativa, redes, tráiler y las cuentas del staff
(en una hoja de cálculo de Google Drive).

## Archivos

| Archivo | Para qué sirve |
|---|---|
| `index.html` | Toda la web (diseño, tema claro/oscuro, panel de staff, edición con tarjetas «+»). |
| `favicon.png` | Icono de la pestaña. |
| `apps-script/Code.gs` | Código del servidor. Se pega en un proyecto de Google Apps Script, no se ejecuta en GitHub. |

## Puesta en marcha

### 1. Servidor (Apps Script)
1. Entra en [script.google.com](https://script.google.com) > **Nuevo proyecto**.
2. Pega el contenido de `apps-script/Code.gs` en `Code.gs` y guarda.
3. Ejecuta la función **setup** y acepta los permisos. En el *Registro de ejecución* aparecerá la
   **contraseña inicial** de la cuenta `ADMIN`. Anótala y cámbiala al entrar.
4. **Implementar > Nueva implementación > Aplicación web**: *Ejecutar como:* **Yo** · *Quién tiene acceso:* **Cualquier persona**.
5. Copia la URL que termina en `/exec`.

### 2. Conectar la web
En `index.html`, al principio del script, sustituye:

```js
const API_URL = 'PEGA_AQUI_LA_URL_DE_APPS_SCRIPT';
```

por tu URL `/exec`.

### 3. Publicar en GitHub Pages
1. Sube estos archivos a un repositorio.
2. **Settings > Pages > Build and deployment**: *Deploy from a branch* · rama `main` · carpeta `/ (root)` > **Save**.
3. En un minuto tendrás la web en `https://TU_USUARIO.github.io/NOMBRE_DEL_REPOSITORIO/`.

## Seguridad (léelo antes de hacer público el repositorio)

- La URL `/exec` de Apps Script es pública (cualquiera que abra la web la ve). No es un secreto: la protección real son las cuentas del staff.
- Fija una **sal** propia: en Apps Script, *Configuración del proyecto > Propiedades de la secuencia de comandos*, añade `SALT` con una frase larga.
  Hazlo **antes** de crear cuentas reales: si la cambias después, las contraseñas guardadas dejan de valer.
- No subas a GitHub contraseñas, ni el ID de tu hoja de cálculo (`SS`), ni capturas de la hoja de datos.
- Solo CEO, Co-fundador y Fundador pueden editar contenido y cuentas. El servidor acepta únicamente una lista cerrada de funciones.

## Notas

- Los datos se guardan 5 minutos en la caché del servidor; los cambios pueden tardar un momento en verse para todos.
- Las imágenes que se suben desde el panel van a una carpeta de tu Google Drive («Catalunya Roleplay - Imágenes»).
- Para el tráiler se pega un enlace de YouTube, Vimeo, Google Drive o un `.mp4` directo.
