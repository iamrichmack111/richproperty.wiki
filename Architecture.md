# Architecture

## System architecture

![System Architecture](assets/diagrams/system-architecture.svg)

```text
Browser
  │
  ├── Dashboard
  ├── GIS Explorer
  ├── Property Detail
  └── Offer Builder
          │
          ▼
       FastAPI
          │
     ┌────┼──────────────┐
     │    │              │
     ▼    ▼              ▼
PostgreSQL Redis/RQ   County ArcGIS
          │
          ▼
       Workers
```

## Data flow

![Data Flow](assets/diagrams/data-flow.svg)

## Core services

### FastAPI

Provides rendered pages and HTTP/API routes.

### PostgreSQL

Stores durable property records and county synchronization state.

### Redis / RQ

Coordinates background tasks.

### County ArcGIS REST services

Provide official public property and parcel geometry data.

### Leaflet and Folium

Support interactive GIS exploration and embedded property maps.

### Playwright

Creates deterministic browser walkthroughs and screenshots.

### Piper

Creates local/offline narration for the product walkthrough.

## Architecture principles

1. Deterministic workflows remain deterministic code.
2. Land and houses are treated as distinct acquisition problems.
3. Source information remains visible.
4. Public records are research data, not guaranteed truth.
5. Application releases should not destroy persisted data.
6. Spatial features can evolve toward PostGIS without requiring an immediate destructive migration.
