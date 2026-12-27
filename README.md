# lume

# 🔥 LUMES — Mapa de incendios de Galicia (2010–2025)

![Leaflet](https://img.shields.io/badge/Leaflet-1.9.4-199900?logo=leaflet&logoColor=white)
![Turf.js](https://img.shields.io/badge/Turf.js-7.x-6E4AFF)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)
![Licenza](https://img.shields.io/badge/Licenza-CC%20BY--NC%204.0-lightgrey)

Aplicación web interactiva baseada en **Leaflet** que amosa información sobre os incendios forestais en **Galicia** dende o ano **2010 ata 2025**, xunto con capas administrativas (provincias, comarcas, concellos e parroquias), parques naturais, índices de risco de incendio (IRDI), focos térmicos da NASA (FIRMS/MODIS) e curvas de nivel.

## ✨ Características

- 🗺️ **Mapa interactivo** con Leaflet e múltiples capas base:
  - OpenStreetMap
  - PNOA (IGN)
  - Catastro
  - OpenTopoMap
  - Satélite Google
  - Xeográfico Google
- 🔥 **Capas de incendios por ano** (2010–2025) cargadas dende GeoJSON (`por_ano/lumes_XXXX.geojson`), con:
  - Estilo en **escala de grises escuros**.
  - Popups con **superficie (ha)** e **perímetro (m)** calculados con **Turf.js**.
  - Panel de **estatísticas** con checkboxes por ano.
  - Panel de **resumo** con totais por ano e total xeral.
- 🏞️ **Capas administrativas** dende KML:
  - Provincias
  - Comarcas
  - Concellos
  - Parroquias
  - Parques Naturais
- 🌲 **Parques Naturais** con superficie e perímetro no popup.
- 🛰️ **Capas de risco e satélite**:
  - IRDI (Índice de Risco Potencial de Incendios) actual, mañá, pasado e pasado mañá.
  - FIRMS 24H (NASA).
  - MODIS (NASA).
  - Curvas de nivel (IGN).
- 📍 **Xeolocalización** baixo demanda co botón **"A miña posición"**.
- 🔍 **Controis personalizados**: zoom, tipo de mapa, capas, usuario, estatísticas e información.
- ℹ️ **Modal de información** con créditos e licenza.
- 📱 **Deseño responsive** e optimizado para móbil.
- 🧩 **Parser KML → GeoJSON** propio (sen dependencias externas como `leaflet-kml`), con soporte para:
  - `Polygon`, `MultiPolygon`, `LineString`, `MultiLineString`, `Point`.
  - Detección automática da orde de coordenadas (`lon,lat` vs `lat,lon`).
  - Anelos interiores (`innerBoundaryIs`).

---

## 🧰 Tecnoloxías

| Tecnoloxía | Uso |
|---|---|
| [Leaflet 1.9.4](https://leafletjs.com/) | Motor de mapas interactivos |
| [Turf.js 7](https://turfjs.org/) | Cálculo de áreas e perímetros |
| HTML5 / CSS3 / JavaScript (vanilla) | Interface e lóxica |
| [OpenStreetMap](https://www.openstreetmap.org/) | Capa base |
| [IGN España](https://www.ign.es/) | PNOA, curvas de nivel |
| [NASA FIRMS](https://firms.modaps.eosdis.nasa.gov/) | Focos térmicos |
| [Xunta de Galicia](https://www.xunta.gal/) | IRDI e datos de incendios |

---

## 📁 Feito con varias IA especialmente Deepseek :)
