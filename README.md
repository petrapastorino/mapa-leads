# Mapa de leads – MT Autos

**[Ver el mapa interactivo](https://petrapastorino.github.io/mapa-leads/)**

Mapa de las **2.626 empresas** de CABA y Gran Buenos Aires (zona norte y oeste) que encontró un buscador automático de contactos comerciales que desarrollé en Python, para una agencia de autos usados que busca empresas que renuevan su flota.

Cada punto es una empresa, con un color por rubro. Los rubros se prenden y apagan en el panel de la derecha. Esta versión pública **no incluye nombres ni datos de contacto**.

## Cómo se armó

1. **Búsqueda en Google Maps** (API de Places) por rubro y zona, limitada al área de cada zona y con paginación inteligente para no pagar resultados repetidos.
2. **Filtros** por categoría de Google y por palabras, generales y por rubro (por ejemplo, descarta concesionarias: son competencia).
3. **Scraping de la web** de cada empresa (8 en paralelo) para sacar mails, teléfonos y WhatsApp, descifrando mails escondidos y descartando los de ejemplo.
4. **Mapa** con Folium (Leaflet) y fondo de CARTO.

## Resultados

| | Empresas |
| --- | --- |
| Total | 2.626 |
| Con teléfono | 2.241 |
| Con mail | 887 |
| Con WhatsApp | 527 |

Costo en la API de Google: USD 0 (dentro del cupo gratis).

Herramientas: Python · requests · pandas · Folium · seaborn · Google Places API · CARTO.
