# PassGO! ELE · Español A2

Versión en español como lengua extranjera (ELE) de [PassGO!](https://github.com/rischoker/PassGo): la misma aventura por la ciudad, con pasaporte, sellos, niveles y retos 3D, pero con contenido y voces en español.

## Cómo publicarlo
Sube **todo el contenido de esta carpeta** a la raíz de un repositorio y activa GitHub Pages (Settings → Pages → Deploy from a branch → `main` / root). No hay que compilar nada.

## Archivos
- `index.html` — el sitio completo: intro con pasaporte, elección de equipo, mapa de la ciudad, sellos y panel del profesor. Es el archivo real; ya trae el código y las imágenes incrustados.
- `challenge.html` — los retos 3D de las 6 unidades (se abre dentro del mapa con `challenge.html?unit=N`).
- `assets/` — imágenes y audio de respaldo. `tools/` — scripts opcionales con los que se generaron los personajes y el mapa.
- `.nojekyll` — evita que GitHub Pages procese los archivos.

## Las 6 unidades (nivel A2)
1. Hotel · 2. Restaurante · 3. Transporte (aeropuerto) · 4. Compras · 5. Lugares turísticos · 6. Reto final (Gran Tour).
Cada unidad tiene tres misiones (quiz, etiquetas/pedidos/pagos/indicaciones y una charla). Se aprueba con **80 %**; al aprobar se consigue el sello y se abre la siguiente unidad. El progreso se guarda en el navegador (`localStorage`).

## Cómo editar el contenido
En `challenge.html`, busca `const CHALLENGES`: ahí están todas las preguntas, charlas, precios (en pesos colombianos) y textos de cada unidad. En `index.html`, busca `const UNITS` para títulos, metas, palabras clave y sellos, y `WELCOME_VIDEO` para activar un video de bienvenida (un ID de YouTube; `null` lo desactiva). Las unidades pueden recibir un video propio cambiando `youtube: null` por el ID de YouTube.

## Voces
Las voces del juego usan la síntesis de voz del navegador. Funcionan mejor en Chrome o Edge, que traen voces en español latinoamericano (es-CO, es-MX).

## Créditos
Creado por Leonardo Pérez Espinosa. Proyecto universitario con Diana Ordóñez Zambrano, Carlos Jiménez López, Kevin Andrés Arias Camargo y Keren Angulo.
