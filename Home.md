# Riverviews: Illinois River Flood Monitoring

Real-time flood monitoring and early warning for the Peoria, IL region. Uses a 7-zone hydrological model spanning the Illinois River basin from the Mississippi River confluence to the Chicago waterway system, with lead times from 0–120 hours.

## System Overview

```
┌───────────────┐  ┌───────────────┐  ┌───────────────┐
│  USGS NWIS    │  │  USACE CWMS   │  │   IEM/ASOS    │
│  Stream gauges│  │  Locks & dams │  │  Weather stns │
│  (IV + DV)    │  │  Pool/tailwtr │  │  Precip/temp  │
└───────┬───────┘  └───────┬───────┘  └───────┬───────┘
        └──────────────────┼──────────────────┘
                           │  15-minute polling
                           ▼
                 ┌─────────────────┐
                 │   flomon_service │  Rust daemon
                 │   Data ingest    │  src/ingest/{usgs,cwms,iem}.rs
                 │   & validation   │
                 └────────┬────────┘
                          │
                          ▼
                 ┌─────────────────┐
                 │   PostgreSQL     │  Multi-schema warehouse
                 │   flopro_db      │  usgs_raw, usace, noaa, monitoring
                 └────────┬────────┘
                          │
              ┌───────────┼───────────┐
              ▼           ▼           ▼
     ┌──────────────┐  ┌──────┐  ┌──────────────┐
     │  Staleness   │  │ Zone │  │   HTTP API   │
     │  monitoring  │  │ alert│  │   port 8080  │
     └──────────────┘  └──────┘  └──────────────┘
                                        │
                                        ▼
                               ┌─────────────────┐
                               │  floml / ncurses │  Python analysis
                               │  dashboard       │  & visualisation
                               └─────────────────┘
```

## Zone Model

| Zone | Name | Lead Time | Role |
|------|------|-----------|------|
| 0 | Mississippi River | 12h–5d | Backwater source detection |
| 1 | Lower Illinois | 6–24h | Backwater interface (LaGrange L&D) |
| 2 | Upper Peoria Lake | 0–6h | **Primary property zone** |
| 3 | Local Tributaries | 6–18h | Mackinaw/Spoon tributary response |
| 4 | Mid Illinois | 18–48h | Upstream flood propagation |
| 5 | Upper Illinois | 36–72h | Dresden/Kankakee confluence |
| 6 | Chicago CAWS | 3–5d | Lake Michigan drainage source |

Flood types: **top-down** (zones 4–6), **bottom-up** (zone 0 backwater), **local tributary** (zone 3), **compound** (multiple zones simultaneous).

## Documentation

| Page | Topic |
|------|-------|
| [Data-Sources.md](Data-Sources.md) | USGS NWIS, USACE CWMS, IEM/ASOS — APIs, parameters, operational status |
| [Zone-Based-API.md](Zone-Based-API.md) | HTTP endpoint schemas and response fields |
| [Illinois-River-Implementation.md](Illinois-River-Implementation.md) | Configured stations, thresholds, zone sensors |
| [Database-Architecture.md](Database-Architecture.md) | PostgreSQL schema design |
| [Staleness-Tracking.md](Staleness-Tracking.md) | Data freshness monitoring |
| [Peak-Flow-Analysis.md](Peak-Flow-Analysis.md) | Historical flood event characterization |

For daemon implementation docs see [flomon_service/docs/](../flomon_service/docs/).

## Current Status (April 2026)

- USGS ingest: 5/8 stations operational (3 offline — USGS equipment issues)
- ASOS ingest: 6/6 stations operational
- CWMS ingest: 1/10 locations with partial data (MVR district not in public API)
- Docker stack deployed on GCE with CI/CD (GitHub Actions, self-hosted runner)
- 78 unit tests, 41 integration tests passing
