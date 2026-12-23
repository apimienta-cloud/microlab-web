# Microlab — Sitio web

Landing page de una sola pagina para Microlab (tecnologia aplicada al diagnostico clinico, Uruguay).

Publicado en: https://apimienta-cloud.github.io/microlab-web/

## Estado

`index.html` es por ahora una **portada provisoria** (marcada como "Sitio en preparacion",
con `noindex`). El sitio definitivo todavia no esta en el repo: su HTML vive en un artifact
de Claude cuya exportacion esta deshabilitada, asi que falta conseguir el archivo.

Cuando se consiga, reemplaza a `index.html` tal cual, sin cambiar nada mas.

## Contenido

- `index.html` — portada provisoria. Un solo archivo, sin dependencias ni build.
- `.nojekyll` — desactiva el procesamiento de Jekyll en GitHub Pages, para que
  el HTML se sirva tal cual.

## Secciones del sitio definitivo

1. Hero con video de fondo
2. Sobre nosotros (+ datos destacados y "Asi nos definimos")
3. Equipo
4. Trayectoria (carrusel)
5. Alianzas (Siemens Healthineers, BD, Waters)
6. Servicios (acordeon)
7. Contacto

## Como verlo

Abrir `index.html` en el navegador. No necesita servidor.
