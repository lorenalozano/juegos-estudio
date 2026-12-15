# Juegos de estudio

Web: https://lorenalozano.github.io/juegos-estudio/

Juegos interactivos para repasar, organizados por **curso → asignatura**.

```
index.html                  Portada: elegir curso
estilos.css                 Estilos comunes de todos los menús
404.html                    Página de error; redirige los enlaces antiguos
6-primaria/
  index.html                Menú de asignaturas de 6º
  lengua/                   lengua-tema2-quest.html, expedicion-verbo.html (Tema 3: 11 juegos + 2 exámenes)
  ingles/                   landscape-explorer.html
  ciencias-naturales/       cuerpo-quest.html
spelling-words-lab/         App Spelling & Words Lab v1.0 (ES + EN). Es la versión compilada de un
                            proyecto aparte: no editar a mano, se reemplaza la carpeta entera.
1-eso/
  index.html                Menú de asignaturas de 1º ESO
  biologia-geologia/        index.html = elegir tema → unit-2-atmosphere.html / unit-1-geosphere.html
                            Unit 2: atmosphere (quest, 6 section games, 2 exams) · Unit 1: geosphere, mineral, rocks · General (all units): elements
  lengua/                   tildes-quest.html
  ingles/                   verb-quest.html
  educacion-fisica/         skeleton-quest.html
```

## Añadir un juego

1. Guardar el `.html` en `curso/asignatura/` (crear la carpeta si es nueva).
2. Añadir su tarjeta en el `index.html` de esa asignatura (en Biology: en la página de su tema, `unit-N-*.html`; un tema nuevo lleva su tarjeta en `index.html`). En Biology, el botón de volver del juego apunta a la página de su tema.
3. Actualizar el recuento de juegos en el `index.html` del curso y en la portada.
4. Si es una asignatura o un curso nuevo, copiar un `index.html` vecino como plantilla.

Cada juego es un único archivo HTML que debe empezar por `<!DOCTYPE html>` y llevar `<meta charset="utf-8">`.
