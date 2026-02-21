# FloPro: Peoria Flood Monitoring Service

FloPro is a real-time flood monitoring and early warning system for the Peoria, IL region on the Illinois River. The service uses a zone-based hydrological model to track flood conditions across the Illinois River basin, providing early warnings with lead times ranging from hours to days based on upstream monitoring.

## System Overview

```
┌─────────────────┐
│   USGS NWIS     │  Data Source: Federal gauge network
│   API Endpoints │  (Instantaneous Values + Daily Values)
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Data Ingestion │  Rust client with resilience
│   & Parsing     │  (src/ingest/usgs.rs)
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│   PostgreSQL    │  Multi-schema warehouse
│    Database     │  (87 years historical + real-time)
└────────┬────────┘
         │
         ├──────────────────┬────────────────┐
         ▼                  ▼                ▼
┌──────────────┐  ┌──────────────┐  ┌──────────────┐
│  Staleness   │  │    Flood     │  │  Dashboard   │
│  Monitoring  │  │   Alerting   │  │  & Reports   │
└──────────────┘  └──────────────┘  └──────────────┘
```

## Architecture

FloPro uses a **zone-based hydrological model** that organizes sensors into 7 geographic zones ranging from the Mississippi River backwater source through the Illinois River basin to the Chicago area. Each zone has defined lead times (0-120 hours) for flood prediction.

See [ZONE_ENDPOINT_MIGRATION.md](ZONE_ENDPOINT_MIGRATION.md) for details on the zone-based architecture and how it improves upon traditional site-by-site monitoring.

## Documentation

### Core Technical Documentation
- [Technology Stack](Technology-Stack.md) - Why Rust, PostgreSQL, and architecture choices
- [Data Sources](Data-Sources.md) - USGS gauge network and data APIs
- [Database Architecture](Database-Architecture.md) - PostgreSQL schema and design
- [Staleness Tracking](Staleness-Tracking.md) - Data freshness monitoring

### Project Status
- [PROJECT_STATUS.md](PROJECT_STATUS.md) - Current implementation status
- [ARCHITECTURE_COMPARISON.md](ARCHITECTURE_COMPARISON.md) - Before/after zone refactoring
- [DOCUMENTATION_AUDIT.md](DOCUMENTATION_AUDIT.md) - Documentation cleanup record

### Database Setup
See [../flomon_service/docs/DATABASE_SETUP.md](../flomon_service/docs/DATABASE_SETUP.md) for complete setup instructions.

## Current Implementation (February 21, 2026)

**Core Features:**
- Zone-based hydrological monitoring (7 zones from Mississippi to Chicago)
- USGS data ingestion (real-time + 87 years historical)
- USACE CWMS integration (Mississippi River backwater detection)
- ASOS weather station integration (precipitation monitoring)
- PostgreSQL database with multi-schema design
- HTTP API with zone-based endpoints
- Flood event classification (top-down, bottom-up, local tributary, compound)

**Analysis Infrastructure:**
- Python-based zone snapshot generation for regression analysis
- Historical flood event characterization (2013, 2019, 2015, 1982, 1993)
- Backwater flood detection and severity classification

## Technical Highlights

**Zone-Based Forecasting:**
- 7 hydrological zones with lead times from 0-120 hours
- Automatic flood type classification (backwater vs. upstream vs. compound)
- Multi-zone correlation for comprehensive basin-wide risk assessment

**Data Integration:**
- USGS NWIS (real-time + historical gauge data)
- USACE CWMS (Mississippi River backwater monitoring)
- ASOS weather stations (precipitation tracking)

**System Design:**
- Rust backend for performance and safety
- PostgreSQL multi-schema architecture (usgs_raw, nws, usace, noaa)
- Hybrid staleness tracking (database + in-memory cache)
- Graceful degradation when sensors fail
- Python integration for complex analysis and regression testing

## Repository Structure

```
flomon_service/
├── src/
│   ├── bin/
│   │   ├── historical_ingest.rs      # USGS historical backfill
│   │   ├── ingest_cwms_historical.rs # CWMS historical backfill
│   │   ├── ingest_peak_flows.rs      # Peak flow data ingestion
│   │   ├── analyze_flood_events.rs   # Event analysis (moved to Python)
│   │   └── detect_backwater.rs       # Backwater detection
│   ├── ingest/
│   │   ├── usgs.rs                   # USGS API client
│   │   ├── cwms.rs                   # CWMS API client
│   │   └── peak_flow.rs              # Peak flow parser
│   ├── alert/
│   │   ├── thresholds.rs             # Flood threshold detection
│   │   └── stalenesses.rs            # Data staleness checking
│   ├── analysis/
│   │   └── groupings.rs              # Zone-based analysis
│   ├── stations.rs                   # Station/zone registry
│   └── main.rs                       # HTTP API server
├── scripts/
│   └── generate_flood_zone_snapshots.py  # Regression analysis
├── sql/
│   ├── 001_initial_schema.sql        # USGS schema
│   ├── 002_monitoring_metadata.sql   # Staleness tracking
│   ├── 003_flood_metadata.sql        # NWS thresholds
│   ├── 004_usace_cwms.sql            # CWMS integration
│   └── 005_flood_analysis.sql        # Analysis tables
└── docs/                             # Technical documentation
```

## Setup

1. **Database:** Follow [DATABASE_SETUP.md](../flomon_service/docs/DATABASE_SETUP.md)
2. **Historical Data:** `cargo run --bin historical_ingest`
3. **CWMS Data:** `cargo run --bin ingest_cwms_historical`
4. **Peak Flows:** `cargo run --bin ingest_peak_flows`
5. **Run Service:** `cargo run --release -- --endpoint 8080`

## Data Sources & References

- [USGS NWIS](https://waterservices.usgs.gov/) - National Water Information System
- [USACE CWMS Data API](https://cwms-data.usace.army.mil/cwms-data/) - Corps Water Management System
- [NWS AHPS](https://water.weather.gov/ahps/) - Advanced Hydrologic Prediction Service
- [IEM ASOS](https://mesonet.agron.iastate.edu) - Iowa Environmental Mesonet weather data

---

**Last Updated:** February 21, 2026
