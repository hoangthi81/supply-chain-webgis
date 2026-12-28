# Supply Chain WebGIS
**Connecting urban logistics operations with spatial decision support**

Ho Chi Minh City, Vietnam · Academic team project · June 2026  
My role: **GIS server development and spatial service integration**

## Project insight

A warehouse, an order and a restricted road segment may belong to different business records, yet they interact in the same physical network. This project brings that context together in an interactive WebGIS: operators can explore delivery locations, relate operational records to the map and request a multi-stop driving trip without switching between separate mapping and management tools.

The engineering challenge was to make spatial data reliable and reusable across two different application paths: standard geographic services and business-data APIs.

| Decision need | What the prototype provides |
| :--- | :--- |
| Where are my supply-chain assets? | Warehouses, delivery points, vehicles, routes and restricted areas on a shared map. |
| Which delivery points are near a location? | Radius-based queries evaluated in PostGIS and displayed geographically. |
| How can I visit multiple stops? | An OSRM Trip request and map-rendered driving route. |
| How do geographic layers relate to operational records? | Interactive spatial features alongside orders, products, customers and enterprises. |

## System architecture

The application uses **two complementary data flows** over a shared spatial database. The GIS service path is the part I was directly responsible for.

```mermaid
flowchart TB
    U["Operator"] --> UI["Presentation layer<br/>Leaflet map and management interface"]
    subgraph SERVICES["Application and map services"]
        direction LR
        API["PHP business API<br/>Validation and JSON / GeoJSON"]
        GS["GeoServer<br/>WMS / WFS and SLD styling"]
        CACHE["GeoWebCache<br/>WMS tile cache"]
        GS --- CACHE
    end
    UI -->|"Business and spatial queries"| API
    UI -->|"Map layers and feature services"| GS
    API -->|"Parameterized spatial SQL"| DB[("PostgreSQL / PostGIS<br/>Operational records and geometries")]
    GS -->|"Spatial data store"| DB
    API -->|"Multi-stop driving request"| OSRM["OSRM Trip service"]
```

- **Business path:** PHP handles application requests, validates parameters, reads or updates records and returns JSON or GeoJSON.
- **GIS path:** GeoServer publishes PostGIS features through OGC services. SLD defines how attributes and geometry types are represented; GeoWebCache supports repeated tile requests.
- **Routing path:** OSRM provides road-network trip geometry and estimated distance. It is an external service, not a locally implemented fleet-optimization engine.

## Product walkthrough

Consider an operator planning deliveries around a warehouse:

1. Inspect the warehouse and surrounding infrastructure on the map.
2. Specify a search radius. PostGIS returns nearby delivery point geometries; the frontend displays them with their attributes.
3. Select several stops and request a driving trip. The route is displayed alongside the existing map layers.
4. Inspect the route in its geographic context, including restricted zones and other operational layers.

This is a workflow illustrated by the project's documented features, not a benchmark against actual logistics operations. Source data is primarily simulated.

## Technical decisions

| Challenge | Design decision | Practical value |
| :--- | :--- | :--- |
| Geographic features displayed in the wrong location | Standardize coordinates to EPSG:4326 and validate extents in GeoServer before frontend integration. | Correct alignment is a prerequisite for meaningful spatial decisions. |
| Business records and map services have different responsibilities | Keep the PHP API separate from GeoServer while sharing PostGIS. | Application logic and reusable geographic services can evolve independently. |
| Radius expressed in metres rather than degrees | Use PostGIS geography-based proximity queries. | Makes the search threshold interpretable in real-world units. |
| Too many visually similar assets | Define SLD rules for point, line and polygon symbols, including feature status. | Makes the operational meaning of each layer easier to interpret. |
| Repeated WMS requests during pan and zoom | Configure GeoWebCache for tiled delivery. | Reduces repeated rendering work; no measured latency improvement is claimed here. |

## My contribution

I owned the GIS server layer: the bridge between spatial data stored in PostGIS and the map used by the operator.

**Spatial publication and interoperability.** I configured GeoServer workspaces and PostGIS data stores, published the required spatial layers through WMS/WFS, checked service responses and evaluated WFS-T interactions. Business-data writes in the application use the PHP API; the WFS-T evaluation was separate.

**Map correctness.** When layers appeared in the wrong position, I investigated their reference systems and bounding boxes, standardized geometry to EPSG:4326, and confirmed alignment using GeoServer Layer Preview before integrating the layers into Leaflet.

**Cartographic representation and performance.** I defined SLD rules for warehouses, delivery points, routes and restricted areas, including separate status filters. I also configured GeoWebCache to support tiled map delivery and documented troubleshooting across the spatial service and frontend boundary.

## Results and validation

The course report records a local demonstration of the integrated WebGIS and successful publication of the required layers. It identifies specific checks used during development:

| Validation area | Reported evidence |
| :--- | :--- |
| Data connectivity | GeoServer connected to PostGIS and published required datasets. |
| Spatial alignment | Layer previews and Leaflet were checked after CRS and extent corrections. |
| Service interoperability | WMS/WFS responses were checked from the browser. |
| Cartographic logic | Status and geometry-based SLD rules were reviewed in layer previews. |
| Application behavior | The team documented spatial search, operational modules and OSRM routing. |

The project demonstrates integration and troubleshooting across a complete spatial system. It does not establish real-world optimization gains, load-test performance or production reliability. A future deployment would need operational data validation, finer-grained authorization, service resilience and performance testing.

## Technology stack

**Languages:** PHP · JavaScript · SQL · HTML · CSS

| Layer | Technologies |
| :--- | :--- |
| Web interface | Leaflet, JavaScript, HTML, CSS |
| Business services | PHP, JSON, GeoJSON, XAMPP |
| Geospatial services | GeoServer, WMS, WFS, SLD, GeoWebCache |
| Spatial storage and analysis | PostgreSQL, PostGIS |
| Road-network routing and basemap | OSRM, OpenStreetMap |

## Repository access

This repository is a public project case study. Application source, underlying data and credentials are kept private.
