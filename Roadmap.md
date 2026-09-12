# Roadmap

Current roadmap areas include:

## PostGIS

Persist parcel geometry and centroids in PostgreSQL with PostGIS.

Potential benefits:

- `ST_DWithin` geographic searches
- `ST_Touches` adjacency
- indexed viewport searches
- GiST indexes
- local geometry caching

## Institutional filtering

Improve default filtering and penalties for:

- utilities
- HOA/common areas
- government
- authorities
- churches
- schools
- large institutional owners

## House enrichment

Add reliable:

- living area
- bedrooms
- bathrooms
- structure attributes

when trustworthy public sources are available.

## Geometry cache

Cache parcel geometry and county revision information to reduce repeated ArcGIS calls.

## Valuation provenance

Clearly label:

- county-provided values
- derived values
- computed ratios

## County-sync hardening

Improve:

- pagination
- source schema detection
- rate-limit response
- incremental refresh behavior
