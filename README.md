# Supply Chain WebGIS

**WebGIS for urban logistics and spatial service integration**

Ho Chi Minh City, Vietnam · Academic team project · June 2026

## Project overview

Managing a supply chain in an urban environment involves both operational records and their geographic relationships. Warehouses, distribution points, routes and restricted areas provide spatial context that is difficult to assess through conventional data tables alone.

Supply Chain WebGIS integrates business-data management with an interactive map. The team developed a prototype for viewing logistics assets, querying delivery points by location, managing associated records and exploring multi-stop road journeys. A shared spatial database supports both the business application and standardized map services.

## My contribution

**GIS Server development · GeoServer and PostGIS integration**

I was responsible for the GIS service layer, from publishing spatial data to making map layers accessible and interpretable in Leaflet.

- **Service configuration:** Configured GeoServer workspaces and PostGIS data stores, published WMS/WFS layers, and connected map services to the frontend.
- **Spatial consistency:** Checked geometry reference systems and bounding boxes, standardized data to EPSG:4326 and verified layer alignment through GeoServer Layer Preview.
- **Cartographic styling:** Designed SLD rules and filters for warehouses, delivery points, routes and restricted areas, using point, line and polygon symbolizers to distinguish feature types and delivery statuses.
- **Service delivery and testing:** Configured GeoWebCache for WMS tiles, checked WMS/WFS responses and verified the map-service integration in Leaflet.

## System architecture

The presentation layer communicates with two service paths that share PostgreSQL/PostGIS.

<p align="center">
  <img src="architecture.svg" alt="Supply Chain WebGIS architecture showing a Leaflet frontend connected to the PHP business API and GeoServer spatial services, both accessing PostGIS, with OSRM and OpenStreetMap." width="850" />
</p>

The PHP API handles application requests and returns JSON/GeoJSON. GeoServer publishes the same database's spatial layers as rendered maps (WMS) and vector features (WFS). The business API also connects to OSRM for road-network trips. By separating the service paths, cartographic rules and map caching can be managed in GeoServer independently of the application's business logic.

## Spatial operations

The team's application links geographic visualization with business-data operations:

| Function | Method | Purpose |
| :--- | :--- | :--- |
| Asset visualization | GeoServer WMS/WFS and Leaflet | View warehouses, delivery points, routes and restricted areas together. |
| Proximity search | PostGIS geography-distance query (ST_DWithin) | Find delivery points within a selected radius in metres. |
| Multi-stop delivery planning | OSRM Trip API | Request a road-network round trip with a fixed first stop and selected delivery points. |
| Operational records | PHP API and PostgreSQL | Manage the associated business data through application-level CRUD operations. |

A user can locate a warehouse, search for nearby delivery points, select stops and view a road-network itinerary. The geography-based radius identifies nearby candidates; OSRM calculates the trip over the road network. Restricted-area layers provide context for route review.

## Project outcome

The team demonstrated a local WebGIS integrating spatial layer publication, location queries, business-record management and route visualization. These functions offer a unified view of logistics assets and their spatial relationships.

## Technology stack

| Layer | Technologies |
| :--- | :--- |
| Web interface | HTML, CSS, JavaScript, Leaflet |
| Business API | PHP, XAMPP, JSON, GeoJSON |
| GIS Server | GeoServer, WMS, WFS, SLD, GeoWebCache |
| Spatial database | PostgreSQL, PostGIS |
| Routing & basemap | OSRM, OpenStreetMap |

**Languages:** PHP · JavaScript · SQL · HTML · CSS · XML (SLD)
