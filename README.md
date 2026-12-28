# Supply Chain WebGIS

**Spatial decision support for urban logistics in Ho Chi Minh City, Vietnam.**

An academic team project that connects supply-chain records with geographic information to make distribution networks, delivery locations and route planning easier to understand on an interactive map.

> **Project status:** Academic prototype | **My role:** GIS server development

## Overview

A logistics table can describe an order or warehouse, but it cannot directly show its relationship to the road network, nearby service points or restricted areas. We developed a WebGIS prototype to combine operational data with spatial context. It supports map-based exploration, spatial search, basic management of business records and multi-stop route planning.

## Main capabilities

| Capability | Implementation |
| --- | --- |
| Network visualization | Interactive layers for warehouses, distribution points, vehicles, routes, restricted areas, traffic incidents and administrative boundaries. |
| Spatial search | Find delivery points within a specified radius using PostGIS geography queries. |
| Route planning | Request a multi-stop driving trip from OSRM and display its geometry and distance on the map. |
| Operational records | View supply-chain entities such as orders, products, customers and enterprises alongside spatial features. |
| Map services | Publish styled spatial layers via GeoServer and integrate standard OGC services with Leaflet. |

The route-planning demonstration uses the public OSRM Trip service; it is not a claim of guaranteed global-optimal routing or live traffic awareness.

## System architecture

The project separates the presentation layer, business API and spatial data/services. Two complementary data paths support the application.

```mermaid
flowchart TD
    U[User] --> F[Leaflet WebGIS]
    F -->|JSON and GeoJSON| A[PHP API]
    A -->|Spatial SQL| DB[(PostgreSQL / PostGIS)]
    A -->|Trip request| R[OSRM]
    F -->|WMS / WFS| G[GeoServer]
    G --> DB
```

The PHP API handles application requests and returns data in JSON/GeoJSON. GeoServer handles map rendering and feature services; both use the PostGIS database.

## My contribution

I was responsible for the **GIS server layer**, ensuring that geospatial data could move from the database to the interactive map.

- **Spatial services:** configured GeoServer workspaces, connected PostGIS data stores and published layers through WMS/WFS; evaluated WFS-T interactions.
- **Cartographic styling:** developed SLD rules for warehouses, delivery points, routes and restricted zones, including status-based symbols.
- **Coordinate consistency:** checked layer extent and reference system (EPSG:4326), using layer previews to catch geometry or alignment issues.
- **Integration:** connected GeoServer WMS layers to Leaflet so the spatial services could be displayed alongside the application data.
- **Performance:** configured GeoWebCache to support tiled delivery of WMS layers and documented troubleshooting for database access, styling and map display.

This experience strengthened my understanding of the relationship between spatial databases, web services and front-end mapping.

## Technologies

**Languages:** `PHP` · `JavaScript` · `SQL` · `HTML` · `CSS`

| Layer | Technologies |
| --- | --- |
| Web interface | HTML, CSS, JavaScript, Leaflet |
| Business API | PHP, JSON/GeoJSON, XAMPP |
| Geospatial services | GeoServer, WMS, WFS, SLD, GeoWebCache |
| Database | PostgreSQL, PostGIS |
| Spatial analysis | Geography-based proximity queries |
| Routing and basemap | OSRM, OpenStreetMap |

## Outcomes and limitations

The team demonstrated the integrated WebGIS workflow in a local development environment. The project data is primarily for simulation, not a verified operational logistics dataset. Production deployment, load testing, service availability and detailed role-based security remain areas for future work.

## Repository access

This public repository documents the project and my contribution. Source code and underlying data are maintained separately in private storage; they are not part of this public showcase.
