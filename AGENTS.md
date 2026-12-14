# AGENTS.md

Notas personales de libros técnicos y documentación. Una carpeta por fuente en la raíz.

## Convención

Cada carpeta tiene:

- `my_notes.md` — notas en bruto, escritas mientras se lee. **Es la fuente de verdad y no se
  edita**: puede tener cambios sin commitear que son trabajo en curso.
- `README.md` — versión limpia y legible en GitHub, generada a partir de `my_notes.md`.
- `cover.jpg|png` y, si aplica, `image*.png` con los diagramas que referencian las notas.

Las notas están en español. `README.md` (raíz) documenta la estructura y mantiene el índice
de fuentes en **dos versiones, inglés y español**: si cambias una tabla, cambia la otra.

## Al crear o actualizar el README de una fuente

Usa la skill `book-notes-readme`. Contiene el disclaimer obligatorio (literal, sin
parafrasear), la estructura, el estilo y el ejemplo de referencia
(`System Design Interview/README.md`).

## Al añadir una fuente nueva: actualizar también el portfolio

Este repo no se sincroniza solo con el portfolio: cada libro se añade **a mano**. Cuando
proceses una fuente nueva aquí, añádela también al portfolio:

- Proyecto del portfolio: `/Users/danielmaestreyepes/Documents/daniumy/projects/tech-books-notes/`
- Edita `index.html` de ese directorio y añade un `<figure>` dentro de
  `<div class="book-covers">` con la portada y un pie corto (título, autor y estado de
  lectura), siguiendo el estilo de las figuras que ya hay.
- Copia la portada a `/Users/danielmaestreyepes/Documents/daniumy/assets/images/` con un
  nombre descriptivo, p. ej. `tech-books-<slug>.jpg` (o `.png`). Normalmente es el
  `cover.jpg|png` de la carpeta de la fuente.
- Referénciala con ruta absoluta: `/assets/images/tech-books-<slug>.jpg`.
- Commit y push **solo de los ficheros que has tocado** (`index.html` y la imagen), con
  `git add <rutas>` explícito. No hagas `git add -A` ni `git commit -a`: ese repo puede
  tener trabajo en curso sin commitear que no es tuyo.

Si el directorio del portfolio no existe, la imagen no está, `index.html` no tiene
`<div class="book-covers">`, el repo tiene cambios raros en esos ficheros, o el push falla:
**para y avisa al humano** con lo que has encontrado. No inventes rutas ni improvises otra
forma de publicarlo.

## Reglas duras

- No inventar contenido: si un capítulo no tiene notas, el README no lo resume.
- No escribir opiniones en primera persona que no estén en `my_notes.md`.
- No reescribir, reformatear ni "corregir" `my_notes.md`.
- No commitear sin que se pida.
