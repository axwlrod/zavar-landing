# ZAVAR Servicios Generales Garantizados - Landing page

Sitio web real que desarrollé de forma independiente para un negocio de servicios generales (electricidad, gasfitería, albañilería, pozo a tierra, tanques elevados y pintura) con sede en Ate, Lima.

**Sitio en vivo:** https://senatinomultiservicios.com/

<p align="center">
  <img src="docs/escritorio.png" width="560" alt="Vista de escritorio">
  <img src="docs/movil.png" width="190" alt="Vista móvil">
</p>

## El problema
El cliente quería que más personas conocieran sus servicios y poder promocionarse, con una forma simple de recibir consultas y pedidos de presupuesto.

## La solución
- Página de una sola vista con secciones: Inicio, Nosotros, Servicios, Galería y Contacto.
- **Botón de WhatsApp** (fijo y en el menú) con mensaje predeterminado para pedir información y cotización.
- **Diseño responsivo:** se adapta a celulares, tabletas y escritorio, con menú móvil.
- **Galería en carrusel** con fotos de trabajos reales y comparativas de antes y después.
- **SEO y compartido en redes:** título y descripción optimizados, URL canónica y etiquetas Open Graph.
- **Rendimiento:** imágenes optimizadas, carga diferida (`loading="lazy"`) y JavaScript propio mínimo, sin librerías.

## Tecnologías
HTML5, CSS3, JavaScript (sin frameworks), Netlify (hosting) y Porkbun (dominio).

## Estructura
```
index.html      -> estructura y contenido
css/styles.css  -> estilos
js/main.js      -> menú móvil y carrusel de la galería
assets/img/     -> imágenes
docs/           -> capturas de pantalla
```

## Cómo verlo en local
No requiere instalación: abre `index.html` en el navegador. Para simular un servidor: `npx serve .`

## Estado
En producción desde el 10 de octubre de 2026.

## Mejoras previstas
- Datos estructurados `LocalBusiness` (JSON-LD) para mejorar la presencia en Google.
- Reemplazar fotos repetidas en la galería por nuevas fotos de obras.
- Formulario de contacto además de WhatsApp.

---
Proyecto freelance desarrollado por Yaziel Axel Rodríguez Javier. Las imágenes, el logo y los textos pertenecen al cliente.
