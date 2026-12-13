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

## Reglas duras

- No inventar contenido: si un capítulo no tiene notas, el README no lo resume.
- No escribir opiniones en primera persona que no estén en `my_notes.md`.
- No reescribir, reformatear ni "corregir" `my_notes.md`.
- No commitear sin que se pida.
