# Pliegue · pantallas de consulta

Web del archivo Pliegue: catálogo de piezas de diseño, visor 3D (Silla BKF, Silla W y vestido de Mary Tapia), pantalla simple y pantalla triple, y control con las manos usando la cámara.

## Qué hay en esta carpeta

- `index.html`: la página completa. Es un solo archivo e incluye todo: fotos, modelos 3D, tipografías y la pantalla triple. Es lo único que hace falta para que la web funcione.
- `fotos/`: copia de las fotos del catálogo como archivos sueltos, por si las necesitás aparte. La página no las usa: ya están dentro de `index.html`.
- `.nojekyll`: le indica a GitHub Pages que publique los archivos tal cual.

## Publicar en GitHub Pages

1. Creá un repositorio nuevo en GitHub (por ejemplo `pliegue`).
2. Subí el contenido de esta carpeta: **Add file → Upload files**, arrastrá `index.html`, `README.md`, `.nojekyll` y la carpeta `fotos`, y tocá **Commit changes**.
3. Andá a **Settings → Pages**. En "Branch" elegí `main` y la carpeta `/ (root)`, y tocá **Save**.
4. En uno o dos minutos la web queda en `https://TU-USUARIO.github.io/pliegue/`.

Para actualizarla, subí el `index.html` nuevo al mismo repositorio. El link sigue siendo el mismo.

## Cámara y sensor de manos

- Funciona en Chrome o Edge desde el link `https://` de GitHub Pages. La primera vez el navegador pide permiso para usar la cámara.
- El detector de manos (MediaPipe) se descarga de internet la primera vez que se activa el sensor, así que hace falta conexión.
- Tecla **C**: prende o apaga el sensor. **Esc**: cierra guías y tutoriales.
