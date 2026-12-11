# Monitoreo territorial de afectaciones por lluvias — Cantón Jipijapa

Dashboard geoespacial interactivo de las afectaciones por lluvias asociadas al
Fenómeno de El Niño en el cantón Jipijapa (provincia de Manabí, Ecuador), con
corte al 18 de noviembre de 2026.

Incluye un visor de mapa (parroquias por nivel de afectación, infraestructura
afectada por tipo de evento y red vial), indicadores de impacto humano y gráficos
estadísticos. Es una página única y autónoma: las librerías (MapLibre GL, Plotly),
los datos y las imágenes están incrustados en el propio `index.html`.

## Fuentes de los datos

- Indicadores de afectación: Informes ejecutivos EVIN, Secretaría Nacional de
  Gestión de Riesgos, 2026.
- Base geográfica (parroquias, infraestructura y vías): registro EVIN del Comité
  de Operaciones de Emergencia del cantón Jipijapa (EPSG:32717, reproyectada a
  EPSG:4326 para la visualización web).
- Fotografía de portada: El Universo.

Las teselas del mapa base provienen de Esri y requieren conexión a internet.

## Tecnología

HTML + CSS + JavaScript, MapLibre GL JS y Plotly.js. Sin dependencias de servidor.
