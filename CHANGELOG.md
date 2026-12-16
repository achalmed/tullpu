---
tipo: changelog
estado: activo
---
# CHANGELOG — tullpu

## [Unreleased]

### Cambiado

- **El banco de Fotos y de Formatos y marcos es la Mediateca** (2026-12-15): lo de «Todas», por día y en su orden, con
  su búsqueda (título, pie, lugar, etiqueta, álbum) y pintado por partes (`estudio-banco.js` de Ruray); Formatos y
  marcos suma la búsqueda y los videos de la Mediateca. Antes, 304 fotos de 1 146.

### Arreglado

- **Formatos y marcos abría con «No se pudo cargar el video»** y una capa de video vacía: Qillqa le pasa en `?video=`
  la base del editor de videos (`/api/videos/`), y el enlace profundo la tomaba por un video que abrir. Una carpeta ya
  no se abre.

### Añadido

- **«Recientes» de Prensa** (2026-11-21): `Fotos` reenvía `?proyecto=<nombre>` a la página, y `media.html` lo abre como
  su diálogo «Abrir» (`foto.html` ya lo leía).

### Cambiado

- 2026-11-14 · Diseño medido, segunda pasada: los controles de miniPaint (zoom, capas, «Reiniciar», el ojo y la X de cada capa) suben a 24 px desde el marco y las flechas de los números van lado a lado de alto completo (eran de 20 × 14 px, apiladas); el deslizador de la calidad al exportar sube de 18 a 24 px; en `media.html` los incisos con raya pasan a dos puntos o punto y coma, y los tramos se escriben con «a» (`0:00 a fin`).
- 2026-11-14 · Diseño medido en los editores: letra en la escala (10, 11,5, 12,5, 17 y 18 px salen), el texto tenue de un formato elegido sube al secundario (daba 4,15:1 sobre el velo), la línea de tiempo de `media.html` baja a dos filas en el teléfono (desbordaba la página 193 px a 375 px) y el menú de miniPaint se desliza de lado en el teléfono en vez de aplastarse a 23 px por entrada.
- **Con el tema de Qillqa** (2026-10-27, Prensa como una pantalla de Qillqa, editores siempre oscuros): `foto.html`, `foto-lienzo.html` (miniPaint) y `media.html` cargan
  `estudio-anfitrion.js` de Ruray (y la API lo sirve), así que dentro de un anfitrión toman su paleta oscura, su tinta y
  su letra, sin título propio y con sus avisos. En `media.html`, el aviso de guardado y los botones elegidos van con los tokens del estudio, y la interfaz sin emojis (los formatos con los íconos del estudio).

### Añadido

- **Tullpu nace** (2026-10-21, fase 10.3 de Qillqa): el editor de fotos sale de Qillqa (commit `8ab776c`) con su backend
  (`tullpu/`, sobre Ruray), sus pruebas, su paquete web `@qillqa/tullpu` y su página sola, y se lleva de Ruray
  (`095389f`) sus páginas (`paginas/`: `foto.html`, `foto-lienzo.html`, `media.html` y miniPaint) con sus pruebas
  (`tests/test_paginas.py`); la receta de su demo (`demo/`, sobre `tiqsi.demo`); su prueba de fronteras exige que no
  importe nada de Qillqa.
