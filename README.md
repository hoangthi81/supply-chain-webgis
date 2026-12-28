# Supply Chain WebGIS

**Spatial service integration for urban logistics and delivery planning.**

Ho Chi Minh City, Vietnam · Academic team project · June 2026

## Project overview

Urban delivery operations depend on both business records and geographic context. Warehouses, distribution points, vehicles, routes and restricted areas are easier to interpret together on a map than in separate tables.

Supply Chain WebGIS connects these two types of information in one application. Users can manage operational records, explore logistics assets, search for nearby delivery points and plan multi-stop road journeys from an interactive map. The system combines **spatial databases, standardized GIS services and business-data APIs** so each part of the application can serve a distinct purpose.

## My contribution

I was responsible for the **GIS Server layer**, connecting spatial data in PostGIS with the frontend through GeoServer.

- **Spatial data integration:** Configured PostGIS data stores, published WMS/WFS layers, checked coordinate reference systems and bounding boxes, and resolved misaligned geometries.
- **Cartographic styling:** Developed SLD styles for warehouses, distribution points, routes and restricted areas, with rules for operational statuses such as Delivered, In Transit and Pending.
- **Map service performance:** Configured GeoWebCache for tiled WMS delivery to reduce redundant rendering during pan and zoom.
- **Service testing:** Verified layer previews and WMS/WFS responses, explored WFS-T interactions and checked the integration of GIS services with Leaflet.

## System architecture

The WebGIS separates the business API from the geographic service layer, while both access the same PostgreSQL/PostGIS database. The presentation layer communicates with the appropriate service according to the task.

<p align="center">
  <img src="architecture.svg" alt="Supply Chain WebGIS architecture showing a Leaflet frontend connected to the PHP business API and GeoServer GIS services, both accessing PostgreSQL/PostGIS, with OSRM routing and OpenStreetMap basemaps." width="850" />
</p>

- **Business data path:** The PHP API processes application requests, queries PostGIS and returns JSON or GeoJSON.
- **Geographic service path:** GeoServer publishes rendered map images (WMS) and vector features (WFS) from PostGIS; SLD controls map representation and GeoWebCache supports tiled delivery.
- **Routing path:** The PHP API calls OSRM for road-network trip geometry and estimated travel costs.

This separation allows business operations and standardized spatial visualization to share a consistent data foundation without requiring the web interface to connect directly to the database.

## Integrated spatial operations

| Operation | Method | Application |
| :--- | :--- | :--- |
| Visualize logistics assets | GeoServer WMS/WFS, Leaflet | Display warehouse, delivery, vehicle and route layers alongside geographic constraints. |
| Search nearby delivery points | PostGIS geography-distance query using ST_DWithin | Identify points within a selected radius using metre-based distance. |
| Plan a multi-stop trip | OSRM Trip API | Request a road-network round trip from a fixed first stop, with selected delivery points. |
| Manage operational records | PHP API and PostgreSQL | Support application-level CRUD operations for the associated business data. |
| Communicate status | SLD styling and layer organization | Distinguish logistics features and operational conditions through symbols and color. |

A warehouse operator can select a search radius, identify nearby distribution points, select delivery stops and review the modeled trip on the map. Radius-based proximity and network routing answer different questions: a nearby point may not be easy to reach via the road network.

Restricted-area layers provide geographic context for reviewing routes; the prototype does not impose them as routing restrictions.

## GIS service reliability

Publishing spatial layers involves more than connecting a database. Consistent coordinate systems, feature styling and efficient service delivery are important for a usable WebGIS.

| Technical challenge | Implementation |
| :--- | :--- |
| Data store connection | Verify schema and database permissions before publishing spatial layers. |
| Misaligned layers | Standardize geometry to EPSG:4326, verify bounds and confirm alignment in GeoServer before frontend integration. |
| Difficult map interpretation | Apply SLD rules to distinguish asset types and status information, checking for overlapping style criteria. |
| Repeated rendering requests | Use GeoWebCache to serve cached WMS tiles when users pan or zoom. |
| Read and write access | Publish WMS/WFS for map and feature access; evaluate WFS-T separately from the business API write path. |

## Validation & practical application

The team demonstrated the application locally, including spatial layer publication, database and API connectivity, status-based styling, radius queries and multi-stop routing. The prototype illustrates how reusable GIS services can support logistics workflows alongside conventional business-data management.

The system uses primarily simulated operational records. Route results are modeled estimates; additional operational data, service resilience testing and production deployment would be needed for real fleet use.

## Technology stack

| Layer | Technologies |
| :--- | :--- |
| Web interface | HTML, CSS, JavaScript, Leaflet |
| Business API | PHP, XAMPP, JSON, GeoJSON |
| Geospatial services | GeoServer, WMS, WFS, SLD, GeoWebCache |
| Spatial storage & analysis | PostgreSQL, PostGIS |
| Road-network routing & basemap | OSRM, OpenStreetMap |

**Languages:** PHP · JavaScript · SQL · HTML · CSS
