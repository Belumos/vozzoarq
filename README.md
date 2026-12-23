# VOZZO Arquitectura — sitio web

Sitio estático de una sola página: `index.html` + carpeta `assets/`.

## Publicar en GitHub Pages
1. Crear un repositorio nuevo en GitHub y subir **todo el contenido de esta carpeta** (no la carpeta en sí): `index.html`, `assets/`, `favicon.png`, `apple-touch-icon.png`, `.nojekyll`.
2. En el repositorio: **Settings → Pages → Build and deployment → Source: Deploy from a branch**, rama `main`, carpeta `/ (root)`. Guardar.
3. En **Custom domain** escribir el dominio (por ejemplo `vozzoarq.com.ar`) y guardar. GitHub crea solo el archivo `CNAME`.
4. Cuando el DNS ya apunte, activar **Enforce HTTPS**.

## DNS (en el proveedor del dominio, p. ej. NIC Argentina / el hosting de DNS)
Para el dominio raíz (`vozzoarq.com.ar`), cuatro registros **A**:
- 185.199.108.153
- 185.199.109.153
- 185.199.110.153
- 185.199.111.153

Para `www`, un registro **CNAME** apuntando a `USUARIO.github.io` (el usuario u organización de GitHub).

Los cambios de DNS pueden tardar unas horas en propagarse.

## Notas
- La tipografía Outfit se carga desde Google Fonts.
- El formulario de contacto no usa servidor: arma el mensaje y lo abre en WhatsApp, Gmail, Outlook o la app de correo.
