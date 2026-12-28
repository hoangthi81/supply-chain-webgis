# Supply Chain WebGIS

**From disconnected logistics records to one spatial operating picture.**

Ho Chi Minh City, Vietnam · Academic team project · June 2026  
My role: **GIS server development and spatial service integration**

## Why this project matters

Knowing where a delivery point is located is useful; knowing how it relates to warehouses, nearby stops, existing routes and restricted areas is what makes the information actionable.

Our prototype connects operational records with geographic context. Rather than building another map viewer, we created a WebGIS where users can explore assets, query nearby delivery points, manage business records and review multi-stop driving trips in the same interface.

## What makes it different

- **One database, two service paths.** Business operations and geographic visualization have different needs. A PHP API handles application requests, while standardized GeoServer services publish spatial layers from the same PostGIS database. This makes the geographic layer reusable instead of tightly coupling every map feature to the application.
- **Maps that communicate operational meaning.** Status-aware styling, distinct symbols and categorized layers turn warehouse, vehicle, route and restricted-area geometries into interpretable information rather than undifferentiated map markers.
- **Spatial queries connected to decisions.** A radius-based search identifies nearby delivery points, and selected stops can be passed to OSRM to request a road-network trip. Operators can inspect the result alongside geographic constraints without switching applications.

## My contribution

I was responsible for making the spatial service layer work reliably with both the database and the frontend. My contribution went beyond publishing layers: I addressed coordinate consistency, map interpretation and repeated rendering.

| Problem I handled | What I implemented | Why it mattered |
| :--- | :--- | :--- |
| Spatial layers appeared in the wrong location | Checked reference systems and bounding boxes, standardized geometry to EPSG:4326 and verified it in GeoServer Layer Preview before integration. | Correct alignment is essential before geographic information can support operational decisions. |
| Similar-looking features and overlapping status rules | Created SLD styles for warehouses, deliveries, routes and restricted zones, and reviewed the rule filters. | Users can recognize different operational conditions directly from the map. |
| Spatial data needed to be reusable by the web application | Configured PostGIS data stores, published WMS/WFS layers and evaluated WFS-T interactions separately from the PHP write path. | The map can access geographic information through standard services while the business API retains its own role. |
| Repeated map requests during pan and zoom | Configured GeoWebCache for tiled WMS delivery. | Reduces redundant rendering work; measured performance gains were not established. |

## System architecture

The team separated the **GIS service path** (my area) from the business API and routing service, with PostGIS as the shared data layer.

```mermaid
flowchart LR
    A["Leaflet WebGIS"] -->|WMS / WFS| G["GeoServer"] --> D[("PostGIS")]
    A -->|JSON API| P["PHP API"] --> D
    P --> R["OSRM"]
```

- **Business path:** PHP handles validated application requests and returns JSON/GeoJSON.
- **GIS path:** GeoServer publishes OGC services; SLD determines cartographic representation and GeoWebCache supports repeated tile requests.
- **Routing path:** OSRM returns road-network trip geometry and estimated distance.

## How it works

Imagine preparing a delivery trip from a warehouse:

1. Locate the warehouse and inspect available distribution points, vehicles and relevant map layers.
2. Search within a specified radius. PostGIS evaluates a geography-distance query in metres and the application displays matching features.
3. Select stops and request a multi-stop round trip with a fixed first stop using OSRM.
4. Review the returned trip alongside the surrounding spatial context.

The radius search measures geometric proximity. The route is a separate road-network calculation. The displayed restricted areas provide visual context; they are not asserted to be enforced as routing constraints.

## Results and validation

The course report records a local demonstration of the combined application, including successful layer publication, spatial queries and routing. It also documents checks for database connectivity, coordinate and extent consistency, WMS/WFS responses, and status-based styles.

**What this demonstrates:** the ability to integrate spatial databases, standardized services, business data and an interactive map, including diagnosing problems across system boundaries.

The system is an academic prototype using primarily simulated records. It does not establish fleet optimization gains, live traffic awareness, guaranteed global optimality or production performance. Future work would require operational data, resilience testing and finer-grained authorization.

## Technology stack

**Languages:** PHP · JavaScript · SQL · HTML · CSS

| Layer | Technologies |
| :--- | :--- |
| Web interface | Leaflet, JavaScript, HTML, CSS |
| Business services | PHP, JSON, GeoJSON, XAMPP |
| Geospatial services | GeoServer, WMS, WFS, SLD, GeoWebCache |
| Spatial storage and analysis | PostgreSQL, PostGIS |
| Road-network routing and basemap | OSRM, OpenStreetMap |

## Evidence and scope

Based on the June 2026 course report *Developing a WebGIS for Supply Chain Management in Ho Chi Minh City*, Chapter 6 (individual GIS server responsibilities) and Appendices A–B (implementation inventory and test checklist). The reported checks are distinct from independently repeated performance benchmarks.

## Repository access

This public case study documents the project and my contribution. Application source, underlying data and credentials are kept private.
