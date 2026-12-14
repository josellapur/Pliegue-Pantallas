# PLIEGUE

Archivo de objetos del diseño argentino: una red 3D de piezas de distintos archivos e instituciones de Buenos Aires, con sus relaciones, un mapa de los archivos y el espacio de consulta des-pliegue.

## Archivos

- `index.html` — la web completa (modelos, fotos del catálogo, textos, relaciones y mapa van dentro del archivo).
- `fanzine-silla-w.mp4` — el video de la editorial digital de des-pliegue.
- `fotos/` — las fotos de las piezas cargadas desde "soy un archivo".

## Publicar

En GitHub: Settings → Pages → Branch `main`, carpeta `/ (root)`. La web queda en `https://<usuario>.github.io/<repositorio>/`.

Para verla en la computadora, conviene abrirla con un servidor local (por ejemplo `python3 -m http.server` dentro de esta carpeta) en lugar de hacer doble clic en `index.html`: algunos navegadores no dejan dibujar la versión en línea de las fotos cuando la página se abre como archivo.

La web necesita internet para cargar la librería 3D y las tipografías.

## Datos

Las piezas y las fichas de instituciones cargadas desde "soy un archivo" están incluidas tal como estaban guardadas. Fuera de Claude la web no tiene base de datos compartida: lo que se cargue o edite en "soy un archivo" queda guardado solo en el navegador de quien lo hace.
