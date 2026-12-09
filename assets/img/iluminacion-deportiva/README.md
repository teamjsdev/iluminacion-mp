# Iluminación deportiva – material visual

La sección de iluminación deportiva de `index.html` tiene espacios temporales para incorporar las fotografías y videos reales del cliente.

## Fotografías

| Archivo | Material que debe reemplazarlo |
|---|---|
| `columna-octogonal-cancha.svg` | Foto principal de la columna octogonal completa con sus ocho reflectores. Preferentemente horizontal y con la columna completa visible. |
| `detalle-ocho-reflectores.svg` | Foto cercana del conjunto de ocho reflectores y su disposición. |
| `columna-en-predio.svg` | Foto de una columna instalada en cancha, club o predio deportivo. |

## Video de YouTube Shorts

La sección ya incluye un reproductor responsive vertical (9:16), preparado para insertar un YouTube Short con carga diferida y el dominio de privacidad mejorada de YouTube.

Cuando el Short esté publicado:
1. Copiar su URL completa, por ejemplo: `https://www.youtube.com/shorts/XXXXXXXXXXX`.
2. Abrir `index.html` y buscar el atributo `data-youtube-url` dentro del bloque `sports-lighting-video`.
3. Reemplazar únicamente `PEGAR_URL_DEL_SHORT_AQUI` por la URL copiada.

El sitio extrae automáticamente el ID del video, genera el embed vertical y habilita un enlace para abrir el Short directamente en YouTube. No hace falta modificar el CSS ni construir manualmente una URL `/embed/`.

Se aceptan enlaces de YouTube Shorts, enlaces estándar `watch?v=` y enlaces cortos `youtu.be`.

## Reemplazo y optimización

- Recortar las capturas de pantalla para quitar barras, controles y elementos de la galería del teléfono.
- Exportar fotografías a WebP, calidad aproximada 78–82, conservando proporción y sin ampliar el original.
- Mantener los nombres base y actualizar las referencias de `index.html` a `.webp` cuando se reemplacen.
- No agregar datos de altura, espesor, potencia, distribución fotométrica ni certificaciones sin confirmación técnica del fabricante.

Los SVG actuales son marcadores temporales ilustrativos, no fotografías del producto.
