# Microlab — Sitio web

Landing page de una sola pagina para Microlab (tecnologia aplicada al diagnostico clinico, Uruguay).

Publicado en: https://apimienta-cloud.github.io/microlab-web/

## Contenido

- `index.html` — el sitio completo en un solo archivo (~2,5 MB): HTML, CSS y JS propios,
  sin dependencias ni build. El video del hero, las fotos y los logos van embebidos en
  base64, por eso el peso.
- `.nojekyll` — desactiva Jekyll en GitHub Pages, para que el HTML se sirva tal cual.

## Secciones

1. Hero con video de fondo
2. Sobre nosotros (+ datos destacados y "Asi nos definimos")
3. Equipo
4. Trayectoria (carrusel)
5. Alianzas (Siemens Healthineers, BD, Waters)
6. Servicios (acordeon)
7. Contacto

Las secciones Compromiso y Testimonios, la foto grupal de Trayectoria y el pie del hero
(isotipo, indicador de scroll y bajada) estan ocultas con `display:none`, no eliminadas:
su contenido sigue en el archivo.

## Como verlo

Abrir `index.html` en el navegador. No necesita servidor.

## Deploy

Al ser un unico archivo estatico, sirve cualquier hosting estatico (Netlify, Vercel,
GitHub Pages, Cloudflare Pages) apuntando a la raiz del repo.
