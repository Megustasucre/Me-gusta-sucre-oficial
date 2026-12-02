# Registro de cambios — Sitio megustasucre.com

Formato: versión MAYOR.MENOR.PARCHE (guía en `docs/traspaso/19-versiones.md` del repo del sitio).
Cada versión publicada se anota arriba y se marca en git con su tag.

## 1.0.0 — 2026-12-02 (versión de entrega)

Primera versión numerada: reúne todo lo construido hasta el 2026-12-02. Tag `v1.0.0`.

### Historial hasta esta versión (de los commits, el más reciente primero)

#### Noviembre 2026
- *Nuevo:*
  - **hospedaje**: Disponibilidad en vivo por tipo de habitación desde la app del Inn

#### Octubre 2026
- *Arreglos:*
  - **blog**: Botón 'WhatsApp del Inn' con mensaje de hospedaje precargado
- *Cambios:*
  - Precios de Casa MeGusta SucreInn en USD

#### Junio 2026
- *Cambios:*
  - Performance round 3: WOFF2 fonts, split translations, font preloads
  - Performance round 2: image compression, defer JS, CLS logo fix, reflow fix
  - Compress images (~5.9MB saved), font preloads, non-blocking CSS

#### Mayo 2026
- *Nuevo:*
  - Add Google Analytics 4 (G-VNKN1217EN) to all pages
  - Add GTM noscript tag after body on all pages
  - Add Google Tag Manager to all pages
  - Apply brand palette, fix broken images, unify contact page
  - Restructure to public/ — clean deploy for Cloudflare Pages
  - Final rhythm — food black, blog white, cta black
  - Apply Andean Light Cycle rhythm — intercalado de fondos definitivo
  - Unify guia.html background flow to Andean Light Cycle rhythm
  - Brand system applied to clases.html and cafe.html + SVG logo system
  - Apply official brand manual — Aztec Beat + Inter typography system
  - Business polish, favicon unification & SEO audit 2026
  - Complete favicon system — PNG fallbacks, apple-touch-icon, webmanifest
  - Add Me Gusta Sucre Inn logo to navbar and update brand name sitewide
  - Redesign footer across all 13 pages
  - Mejoras UX/UI — narrativa moderna, sticky CTA y fix logo
  - Add EN/ES/FR translations to all 5 blog articles
  - Cafe URL, amenities, ticker, blog authorship, brand corrections
  - Add blog-barrios.html — Sucre contada desde adentro
  - Add blog-festividades.html — las celebraciones que definen Sucre
  - Add blog-gastronomia.html — que comer en Sucre
  - Embed mini maps inside contact cards, remove view-on-map links
  - Add blog-insider-tips.html — 10 secretos locales de Sucre
  - Update pricing section to 4 programs with current rates
  - Maps, SVG social icons, pricing, remove topbar
- *Arreglos:*
  - Unify primary WhatsApp number to Me Gusta Spanish across all pages
  - Add GTM noscript to pages with body attributes
  - Copy footer from index.html to all pages — single canonical footer
  - Unify footer across all pages — logo, tagline, and school brand name
  - Standardize navbar across all pages + fix nav-active for clean URLs
  - Add fill color #d61a16 to favicon SVG
  - Food white, cta back to dark
  - Enforce text-transform:uppercase on all Aztec Beat instances in cafe.html
  - Unify footer café links to local cafe.html across all pages
  - Restore font rendering with explicit font-smoothing on body
  - Remove overflow-x from body to restore position:sticky in food section
  - Restore sticky scroll in food section — change body overflow-x to clip
  - Replace 'boutique hostal' and 'Me Gusta Hostal' with 'Me Gusta Sucre Inn' sitewide
  - Replace Unsplash Inn photo with real hostal photo (area_compartida_1.webp)
  - Rename Me Gusta Escuela to Me Gusta Spanish in footer Find Us
  - Remove megustaspanish link from footer copyright bar
  - Footer bottom — white text + replace school link with megustaspanish.com
  - Footer logo visible — invert(1) + mix-blend-mode:screen removes white bg
  - Make footer chinchilla logo white via CSS filter
  - Compact cross-sell banner layout on mobile
  - Optimize cross-sell banners for mobile (hospedaje.html)
  - Optimize hospedaje gallery section for mobile
  - Prevent horizontal scroll on mobile (Android + iOS Safari)
  - Overflow-x hidden en html — previene scroll horizontal en mobile
  - Eliminar position:relative de body — corrige navbar sticky en iOS Safari
  - Cafe hero mas alto (85vh/650px) para que el fondo sea visible sobre el contenido
  - Cafe hero solapado con navbar — padding-top 90px y min-height 580px
  - Restaurar inline styles logo clases/cafe, mobile override via CSS
  - Navbar logo consistente en mobile (clases, cafe)
  - Logo navbar estirado en mobile (width:auto + flex-shrink:0)
  - Remove duplicate logo from mobile menu dropdown
  - Update native teachers stat from 3 to 100%
  - Set blog-aprende-espanol as featured article in Las Crónicas
  - Update Las Crónicas in guia.html with all 6 blogs
  - Rewrite chorizo section with accurate local info
  - Update salteñas section with local corrections
  - Update micro fare to Bs 3
  - Update El Manual with verified local info
  - Replace Inn CTA with Cafe CTA in blog-insider-tips.html
  - Repair both blog posts — hero image, CTA, and related links
  - Align contact card maps to bottom using flex column layout
  - Complete technical backlog — ticker WCAG, lang attr, inline style migration
  - Standardize button border-radius and fix cafe hero proportions
  - Update blog links in guia.html — correct filenames and add insider-tips
  - Pricing section background was cream instead of dark
  - Cafe CTAs, reception hours, add cancellation policy
  - Build Tailwind CSS — tw.css was empty
- *Cambios:*
  - Fix Spanish school phone number: 74325725 -> 73425725 (UTF-8 safe)
  - Revert "Fix Spanish school phone number in all pages: 74325725 -> 73425725"
  - Fix Spanish school phone number in all pages: 74325725 -> 73425725
  - Remove carousel slide counters from guia page
  - Fix duplicate GA4 tracking, breakfast badge, and blog og:url
  - Fix schema URLs (.html suffix) and hostal phone number
  - Add blog pages to sitemap.xml
  - Add GTM tag to aprende-espanol and privacidad pages
  - Remove WhatsApp float button — replaced by Chinchi chatbot
  - Add Chinchi SVG logo
  - Add Chinchi chatbot widget to all pages
  - Fix contact info: use School (Audiencia #97) as main address, list both numbers
  - Fix brand identity: remove Vargas family mention, clarify Spanish School as central hub
  - Rewrite policy pages with warm brand voice (Me Gusta Sucre tone)
  - Add Privacy Policy and Terms of Service pages (EN/ES)
  - Fix footer in blog pages to match index
  - Fix og tags, schema.org, titles and sitemap across all pages
  - Update CNAME
  - Create CNAME
  - Improve mobile touch targets and minify translations.js
  - Refine chorizo section — cleaner copy, remove ownership details
  - Rewrite blog-gastronomia article prose
  - Eliminate embedded map iframes from contacto and hospedaje
  - Convert cafe/escuela images to webp, update HTML references
