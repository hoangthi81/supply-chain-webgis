# Supply Chain WebGIS

**WebGIS for urban logistics and spatial service integration**

Ho Chi Minh City, Vietnam · Academic team project · June 2026

## Project overview

Managing a supply chain in an urban environment involves both operational records and their geographic relationships. Warehouses, distribution points, routes and restricted areas provide spatial context that is difficult to assess through conventional data tables alone.

Supply Chain WebGIS integrates business-data management with an interactive map. The team developed a prototype for viewing logistics assets, querying delivery points by location, managing associated records and exploring multi-stop road journeys. A shared spatial database supports both the business application and standardized map services.

## My contribution

**GIS Server development · GeoServer and PostGIS integration**

I was responsible for configuring GeoServer, publishing and styling spatial layers, and checking the resulting map services.

- **Service configuration:** Configured GeoServer workspaces and PostGIS data stores, then published and previewed WMS/WFS layers.
- **Spatial consistency:** Checked geometry reference systems and bounding boxes, standardized data to EPSG:4326 and verified layer alignment through GeoServer Layer Preview.
- **Cartographic styling:** Designed SLD rules and filters for warehouses, delivery points, routes and restricted areas, using point, line and polygon symbolizers to distinguish feature types and delivery statuses.
- **Service delivery and testing:** Configured GeoWebCache for WMS tiles, checked map-service responses and layer previews.

## System architecture

The conceptual architecture separates a business-data API from a standardized GIS service layer, both based on PostgreSQL/PostGIS. Solid connectors indicate the implemented data path; the dashed connector identifies the independently tested GeoServer service path.

<p align="center">
  <img src="architecture.svg" alt="Designed Supply Chain WebGIS architecture showing a Leaflet frontend connected to the PHP business API and GeoServer spatial services, both accessing PostGIS, with OSRM and OpenStreetMap." width="850" />
</p>

The PHP API supplies the frontend with JSON/GeoJSON and connects to OSRM for road-network trips. GeoServer was configured and tested independently to publish PostGIS layers as WMS maps and WFS vector features. The supplied application version uses the PHP API for its displayed features, while the GeoServer configuration demonstrates the standardized spatial service component of the system design.

## Spatial operations

The team's application links geographic visualization with business-data operations:

| Function | Method | Purpose |
| :--- | :--- | :--- |
| Asset visualization | Leaflet and API-delivered GeoJSON | View warehouses, delivery points, routes and restricted areas together. |
| Proximity search | PostGIS geography-distance query (ST_DWithin) | Find delivery points within a selected radius in metres. |
| Multi-stop delivery planning | OSRM Trip API | Request a road-network round trip with a fixed first stop and selected delivery points. |
| Operational records | PHP API and PostgreSQL | Manage the associated business data through application-level CRUD operations. |

A user can locate a warehouse, search for nearby delivery points, select stops and view a road-network itinerary. The geography-based radius identifies nearby candidates; OSRM calculates the trip over the road network. Restricted-area layers provide context for route review; the displayed trip should not be interpreted as having automatically enforced all restricted-area constraints.

## Project outcome

The project demonstrates two complementary capabilities: connecting operational records to location-based logistics decisions, and preparing interoperable spatial services through GeoServer. The application supports proximity queries, business records and road-network trip visualization. The GIS Server work establishes reusable WMS/WFS layers and consistent cartographic presentation, tested independently of the application's PHP-based map rendering.

## Application preview

<p align="center">
  <img src="supply-chain-application-preview.png" alt="Actual local Supply Chain WebGIS interface showing its layer controls and the selection of synthetic warehouse and distribution records on an OpenStreetMap basemap." width="860" />
</p>

*Local interface verification using synthetic warehouse and distribution records. The reproduced frontend supports selection; the original database and GeoServer were not connected, and route optimization was not tested in this run. Basemap © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright).*

## Technology stack

| Layer | Technologies |
| :--- | :--- |
| Web interface | HTML, CSS, JavaScript, Leaflet |
| Business API | PHP, XAMPP, JSON, GeoJSON |
| GIS Server | GeoServer, WMS, WFS, SLD, GeoWebCache |
| Spatial database | PostgreSQL, PostGIS |
| Routing & basemap | OSRM, OpenStreetMap |
| Languages | PHP, JavaScript, SQL, HTML, CSS, XML (SLD) |


