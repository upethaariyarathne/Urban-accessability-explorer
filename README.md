# Urban Accessibility & Isochrone Explorer

An interactive web-based GIS application that models multi-modal travel-time catchments (isochrones) and evaluates spatial accessibility to essential healthcare infrastructure.

Live Demo: (https://upethaariyarathne.github.io/Urban-accessability-explorer/)

---

## Overview
Traditional buffer analysis uses straight-line (Euclidean) distance, which ignores real-world road networks, traffic directionality, and physical barriers. This application uses road-network routing to generate 5-, 10-, and 15-minute travel-time isochrones for driving, walking, and cycling, then performs a spatial point-in-polygon query to identify reachable hospitals and clinics.

## Key Features
- Multi-Modal Network Routing: Dynamically computes 5-, 10-, and 15-minute travel-time polygons across drive, walk, and bicycle modes.
- Spatial Geometry Filtering: Passes the 15-minute isochrone geometry ID directly into a spatial query to extract healthcare Points of Interest (POIs) strictly within the reachable catchment.
- Interactive Cartography: Click-to-analyze interface built with Leaflet, custom vector polygon styling, and interactive facility popups.

## Tech Stack & APIs
- Frontend & Mapping: HTML5, CSS3, Vanilla JavaScript (ES6+), Leaflet.js
- Geospatial APIs:
  - Geoapify Isolines API: Time-based network routing and GeoJSON polygon generation.
  - Geoapify Places API: Geometry-constrained spatial POI extraction (healthcare.hospital, healthcare.clinic_or_praxis).
  - Geoapify Map Tiles API: Raster basemap rendering (osm-bright).

## Spatial Methodology
1. Origin Selection: Captures user-clicked WGS84 coordinates (lat, lon).
2. Isochrone Generation: Sends sequential asynchronous requests (range=300, 600, 900 seconds) to compute concentric travel-time boundaries along the OpenStreetMap road network.
3. Spatial Intersection: Uses the returned geometry identifier of the outer 15-minute polygon (filter=geometry:<id>) to filter and plot accessible healthcare facilities.

## How to Run Locally
1. Clone this repository:
   git clone https://github.com/yourusername/urban-accessibility-explorer.git
2. Open index.html and replace YOUR_GEOAPIFY_API_KEY with a free key from Geoapify MyProjects (https://myprojects.geoapify.com/).
3. Open index.html in any modern web browser.

## Future Enhancements
- Add address geocoding autocomplete for landmark-based search.
- Expand POI categories (schools, transit stops, emergency services) with a toggleable layer control.
- Export generated isochrones as downloadable .geojson files for desktop GIS analysis.
