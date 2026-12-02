# Me Gusta Sucre — sitio megustasucre.com

Sitio público del hostal **Me Gusta Sucre Inn** y del café: hospedaje con disponibilidad en
vivo, café, clases y blog. Es un sitio estático (sin build en el servidor).

## Stack
- HTML/CSS/JS vanilla en `public/`. Sin frameworks.
- Estilos: `public/css/style.css` + `public/css/tw.css` (Tailwind **ya compilado**; no hay
  configuración de Tailwind en el repo: preferir clases que ya existan o `style.css`).
- Fuentes propias en `public/fonts/` (AztecBeat, Inter).
- Idiomas: inglés, español y francés con `public/js/translations.js` y `public/js/lang/{en,es,fr}.js`.
  Todo texto nuevo va en los tres idiomas.

## Estructura
```
public/
├── index.html        → portada
├── hospedaje.html    → habitaciones del Inn y disponibilidad en vivo
├── cafe.html         → café
├── clases.html       → clases de español (enlaza a megustaspanish.com)
├── guia.html         → guía de Sucre
├── contacto.html, privacidad.html, terminos.html, 404.html
├── blog/             → artículos (barrios, gastronomía, festividades…)
├── imagenes/, css/, js/, fonts/
├── _redirects        → URLs limpias (/hospedaje.html → /hospedaje) y viejas
└── CNAME, robots.txt, sitemap.xml, site.webmanifest
```

## Disponibilidad en vivo
`hospedaje.html` pide `GET https://sucre-inn-ical.megustaspanishschool-sucre.workers.dev/web/disponibilidad`
(Worker del repo `sistema-sucre-inn`): disponibilidad por tipo de habitación, sin datos de
huéspedes. Si ese Worker cambia, revisar esta página.

## Publicar
- Proyecto de **Cloudflare Pages `me-gusta-sucre-oficial`**, conectado al repo
  `Megustasucre/Me-gusta-sucre-oficial` (remoto `origin`; el viejo `me-gusta-sucre` quedó como
  `old-origin`). Publica la carpeta `public/`.
- **Cada `git push origin master` publica en vivo** en megustasucre.com en menos de un minuto.
  Revisar antes de cada push.
- Vista previa local: `npx serve . --listen 3000` (configuración en `.claude/launch.json`).

## Versiones y registro
- Versión actual: ver `CHANGELOG.md` (1.0.0 el 2-dic-2026, tag `v1.0.0`).
- Guía de versiones y manual de traspaso de todos los sistemas:
  `c:\pagina-web\me-gusta-spanish-actual\docs\traspaso\` (`19-versiones.md`, `11-despliegue.md`).

## Reglas
- No usar frameworks; mantener los tres idiomas.
- Imágenes optimizadas (WebP o JPG comprimido); las fotos originales grandes del hostal no van a git.
- No poner datos de huéspedes ni claves en el sitio.

## Regla obligatoria: commit y deploy (desde 2-dic-2026)

Todo cambio termina **siempre** con: (1) `git commit` + `git push` a GitHub (que aquí además publica); (2) subir la versión, anotarla en `CHANGELOG.md` y crear el tag (guía `19-versiones.md`); (3) comprobar en megustasucre.com que quedó publicado. Así queda registro de todo. Nunca commitear `.env`, claves ni datos de huéspedes.
