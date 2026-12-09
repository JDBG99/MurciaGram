# MurciaGram

MurciaGram es una plataforma web de inspiración visual destinada a promocionar el patrimonio histórico, natural y gastronómico de los municipios de la Región de Murcia.

## Tecnologías utilizadas

- HTML5
- CSS3
- Flexbox
- CSS Grid
- Media Queries modernas
- ImageMagick

## Características

- Diseño adaptable Mobile First.
- Galería visual de municipios.
- Tarjetas con efectos hover y focus.
- Overlay interactivo.
- Imágenes optimizadas mediante picture.
- Carga diferida con loading="lazy".
- Diseño específico para impresión.
- Preparación para futuras funcionalidades JavaScript.

## Automatización

Se ha creado una tarea de VS Code en `.vscode/tasks.json` que utiliza ImageMagick para generar automáticamente dos versiones de cada fotografía:

- Móvil: 400px de ancho.
- Escritorio: 1000px de ancho.

Las imágenes originales se almacenan en `assets/raw` y las optimizadas en `assets/img`.

## Autor

Proyecto académico MurciaGram.
