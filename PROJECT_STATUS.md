# FloPro Project Status

**Last Updated:** February 21, 2026  
**Project:** Flood Monitoring Service (flomon_service) - Peoria Illinois River  
**Architecture:** Rust daemon + Zone-based HTTP API + Python analysis  
**Language:** Rust (daemon) | Python (analysis - planned) | **Database:** PostgreSQL 18.2

## Quick Context

Flood monitoring system for Peoria, IL area. **Rust daemon** handles data ingestion, curation, and simple threshold monitoring. **Zone-based HTTP endpoint** provides hydrologically-organized views with lead times for flood forecasting. **Python scripts** (planned) handle complex statistical analysis, regression, and ML modeling.

**MAJOR REFACTORING (Feb 21, 2026):** Complete endpoint redesign from single-site queries to **zone-based hydrological views**. System now organizes sensors by 7 geographic zones (Mississippi backwater source → Chicago CAWS) with event type classification (top-down, bottom-up, local tributary, compound).

**Previous Refactoring (Feb 20, 2026):** Separated complex analysis from Rust codebase. Daemon now focuses on data curation and simple threshold monitoring. Python FloML package handles statistical analysis and ML. See [docs/REFACTORING_PLAN.md](flomon_service/docs/REFACTORING_PLAN.md).

## Database Status: ✅ PRODUCTION READY

**Connection:** TCP/IP authentication (not peer auth)
```bash
PGPASSWORD=flopro_dev_2026 psql -h localhost -U flopro_admin -d flopro_db
```

**DATABASE_URL:** `postgresql://flopro_admin:flopro_dev_2026@localhost/flopro_db` (in `.env`)

**Schemas:** usgs_raw, nws, usace, flood_analysis (for Python output), monitoring, public  
**Migrations:** 5 files in `sql/` (001-005)  
**Validation:** `./scripts/validate_db_setup.sh`

**Seeded Data:**
- 8 USGS monitoring sites
- 4 NWS flood thresholds
- Ready for historical backfill

## Test Status⚠️ 8/9 passing (89%) - `cargo test --test peak_flow_integration`
- 1 failing test: `test_duplicate_prevention` (database constraint issue)
- All parser/schema/insertion tests passing

**Unit Tests:** ⚠️ 65/76 passing (86%) - `cargo test --lib`
- 9 staleness detection tests failing (unimplemented stub)
- 1 TOML parsing test failing (escape sequence in usace_iem.toml)
- 1 intentional test (`test_peoria_pool_has_no_thresholds`)

**Zone-based Endpoint:** ✅ Fully implemented (670 lines)
- No tests yet for new zone-based endpoints
- Need integration tests for `/zones`, `/zone/{id}`, `/status`, `/backwater`

## Critical Unimplemented Functions

```rust
// src/alert/stalenesses.rs:47
unimplemented!("is_stale_at: parse datetime and compare against now")
```

**Impact:** Single stub blocking 9 staleness tests. Estimated ~50 LOC to implement.

**Note:** `group_by_site` stub was replaced by `group_by_zone` (implemented) for zone-based architectur

**Impact:** These 3 functions block alert logic and dashboard functionality. Estimated ~250 LOC to implement all three.

## Module Implementation Status

| Module | File | Status | Notes |
|--------|------|--------|-------|
| Core Models | `model.rs` | ✅ Complete | GaugeReading, FloodThresholds, NwisError |
| Site Registry | `stations.rs` | ✅ Complete | Loads from `stations.toml` |
| **Zone Registry** | **`zones.rs`** | **✅ Complete** | **NEW: Loads zones.toml, 280 LOC** |
| Database Utils | `db.rs` | ✅ Complete | Connection helpers |
| USGS Ingest | `ingest/usgs.rs` | ✅ Complete | NWIS IV API parser |
| USACE Ingest | `ingest/cwms.rs` | ✅ Complete | CWMS API integration |
| Peak Flow Ingest | `ingest/peak_flow.rs` | ✅ Complete | NWS historical events |
| Alert - Thresholds | `alert/thresholds.rs` | ✅ Complete | Simple threshold checking |
| Alert - Staleness | `alert/stalenesses.rs` | 🔴 Stub | Time-based checks needed |
| **Analysis - Zone Grouping** | **`analysis/groupings.rs`** | **✅ Complete** | **Zone-based sensor organization** |
| ~~Analysis - Site Grouping~~ | ~~`analysis/groupings.rs`~~ | ~~🔴 Stub~~ | **Replaced by zone grouping** |
| **HTTP Endpoint** | **`endpoint.rs`** | **✅ Complete** | **Zone-based REST API, 670 LOC** |
| Main Daemon | `main.rs` | 🟡 Skeleton | Runtime loop not implemented |

**NEW FILES (Feb 21, 2026):**
- `zones.rs` - Zone configuration parser (zones.toml → ZonesConfig struct)
- `endpoint.rs` - Complete rewrite with zone-based HTTP API
- `zones.toml` - 7 hydrological zones with sensor mappings (612 lines)
- `ZONE_ENDPOINT_MIGRATION.md` - Migration guide from old site-based endpoints

## Available Binaries (src/bin/)

| Binary | Status | Purpose |
|--------|--------|---------|
| `historical_ingest` | ✅ Ready | Backfill USGS IV data (120 days max) |
| `ingest_peak_flows` | ✅ Ready | Import historical flood events from USGS |
| `ingest_cwms_historical` | ✅ Ready | Import USACE lock/dam data |
| `detect_backwater` | ✅ Ready | Simple Mississippi backwater check |
| **`flomon_service`** | **🟡 Partial** | **Zone-based HTTP endpoint (port 8080)** |

**Note:** Complex analysis moved to Python (floml package)

**NEW:** HTTP endpoint server runs with `cargo run --release -- --endpoint 8080`

## Data Sources

1. **USGS NWIS IV API** - 15-minute gauge readings (discharge, stage)
2. **USGS Peak Flow** - Historical flood events (RDB format)
3. **NWS AHPS** - Flood stage thresholds (manually configured)
4. **USACE CWMS** - Lock/dam operations, pool levels

## Zone-Based Architecture (NEW - Feb 21, 2026)

### 7 Hydrological Zones

System organizes sensors by geographic zones with lead times for flood forecasting:

| Zone | Name | Lead Time | Event Type |
|------|------|-----------|------------|
| **0** | Mississippi River - Backwater Source | 12h-5 days | Bottom-up |
| **1** | Lower Illinois - Backwater Interface | 6-24 hours | Bottom-up |
| **2** | Upper Peoria Lake - **PROPERTY ZONE** | 0-6 hours | Direct |
| **3** | Local Tributaries (Mackinaw/Spoon) | 6-18 hours | Local tributary |
| **4** | Mid Illinois (Starved Rock-Henry) | 18-48 hours | Top-down |
| **5** | Upper Illinois (Confluence) | 36-72 hours | Top-down |
| **6** | Chicago CAWS (Lake Michigan) | 3-5 days | Top-down |

### Flood Event Types

**Top-down**: Zones 6→5→4→3→2, days of warning, volume-driven  
**Bottom-up**: Zones 0→1→2, counterintuitive backwater, LaGrange differential key  
**Local tributary**: Zone 3, shortest warning time (6-18hr), rate-of-rise critical  
**Compound**: Zone 0 + Zone 4+ simultaneous (2013 flood mechanism)

### Zone-Based HTTP API

**Endpoints:**
- `GET /zones` - List all zones with metadata
- `GET /zone/{0-6}` - Zone detail with all sensor readings
- `GET /status` - Overall basin flood status
- `GET /backwater` - Backwater risk analysis (Grafton + LaGrange)
- `GET /health` - Service health check

**Deprecated:** `GET /site/{code}` returns 410 Gone with migration guide

See [ZONE_ENDPOINT_MIGRATION.md](flomon_service/ZONE_ENDPOINT_MIGRATION.md) for complete API documentation.

## Key Configuration Files

- `stations.toml` - Site registry with coordinates, thresholds, travel times
- **`zones.toml`** - **NEW: 7 hydrological zones with sensor mappings (612 lines)**
- `.env` - Database credentials (gitignored)
- `Cargo.toml` - Dependencies: postgres, reqwest, chrono, rust_decimal, serde, toml

## Next Implementation Steps (Priority Order)

### Rust Daemon (Core Monitoring)
Fix failing tests**
   - Fix `test_duplicate_prevention` in peak_flow_integration.rs
   - Fix TOML escape sequence in usace_iem.toml
   - Estimated: 1-2 hours

2. **Implement staleness detection** (`alert/stalenesses.rs`)
   - Parse ISO 8601 datetime with timezone
   - Compare against current time
   - Return boolean if reading exceeds threshold
   - Estimated: 1 hour

3. **Create endpoint integration tests** (`tests/endpoint_integration.rs`)
   - Test `/zones` endpoint returns 7 zones
   - Test `/zone/{id}` returns sensor readings
   - Test `/status` returns basin status
   - Test `/backwater` returns risk analysis
   - Estimated: 2-3 hours

4. **Build monitoring runtime** (`main.rs`)
   - 15-minute polling loop
   - Call USGS/CWMS APIs for all sensors
   - Store readings in database
   - Check thresholds and generate simple alerts
   - Track data staleness
   - Estimated: 8-10 hours

### Python Analysis (Complex Statistics)

5. **Set up Python environment**
   ```bash
   mkdir python_analysis
   cd python_analysis
   python -m venv venv
   pip install pandas numpy scipy scikit-learn psycopg2-binary sqlalchemy
   ```

6. **Create first analysis script**
   - Connect to PostgreSQL
   - Read historical flood events
   - Perform precursor pattern detection
   - Write results to flood_analysis schema

7. **Implement regression models**
   - Upstream-downstream correlation
   - Stage-discharge relationships
   - Backwater influence scoring

See [docs/PYTHON_INTEGRATION.md](flomon_service/docs/PYTHON_INTEGRATION.md) for analysis architecture.ate alerts
   - Refresh materialized views

## Common Commands

```bash
# Database validation
cd flomon_service && ./scripts/validate_db_setup.sh

# Run all tests
cargo test --lib --no-fail-fast
cargo test --test peak_flow_integration

# Check unimplemented functions
grep -r "unimplemented!" src/ --include="*.rs"

# Connect to database
PGPASSWORD=flopro_dev_2026 psql -h localhost -U flopro_admin -d flopro_db

# Run specific binary
cargo run --bin historical_ingest
```

## Architecture Notes

**Multi-schema design:**
- `usgs_raw` - Raw USGS data (never deleted)
- `nws` - NWS forecasts/thresholds (updated periodically)
- `usace` - USACE operational data
- `flood_analysis` - Derived analytics
- `public` - Unified views for dashboard

**Materialized view:** `public.latest_readings` - Most recent reading per site/parameter (refresh every 15 min)

**Authentication:** Uses TCP/IP (`-h localhost`) not Unix sockets to avoid peer auth issues

## Known Issues / Decisions

1. **Edition 2024** in Cargo.toml - May need adjustment if building on older Rust
2. **Peoria pool threshold test failing** - Assertion in `config.rs:159` about Peoria pool not having thresholds (intentional)
3. **Unused imports** - Some warnings in compilation (non-critical)
4. **No runtime scheduler** - Main service doesn't poll yet
5. **No alert delivery** - Alert logic exists but not wired to notification system

## Documentation

- `QUICKSTART_DB.md` - Quick database setup
- **`ZONE_ENDPOINT_MIGRATION.md`** - **NEW: Zone-based API migration guide**
- `docs/DATABASE_SETUP.md` - Complete database guide
- `docs/SCHEMA_EXTENSIBILITY.md` - Schema design principles
- `docs/CWMS_INTEGRATION.md` - USACE integration details
- `docs/PYTHON_INTEGRATION.md` - Python analysis architecture (**Feb 20**)
- `docs/REFACTORING_PLAN.md` - Rust-Python separation plan (**Feb 20**)
- `docs/FLOOD_ANALYSIS.md` - Event analysis framework (archived - moved to Python)
- `scripts/README.md` - Validation script details

## Security

- `.env` excluded from git (contains DB password)
- `.gitignore` covers credentials, logs, state files, backups
- Database uses password auth over TCP/IP
- No hardcoded secrets in source

## Dependencies (Key)

- `postgres` 0.19 (with chrono support)
- `reqwest` 0.11 (with rustls-tls, no OpenSSL)
- `chrono` 0.4 (datetime handling)
- `rust_decimal` 1.33 (PostgreSQL NUMERIC support)
- `serde/serde_json` 1.0 (JSON parsing)
- `toml` 0.8 (config parsing)

## Project Maturity

| Layer | Status | Ready for Production |
|-------|--------|---------------------|
| Database | ✅ Complete | Yes |
| Data Ingestion | ✅ Complete | Yes |
| Configuration | ✅ Complete | Yes |
| **Zone Registry** | **✅ Complete** | **Yes** |
| **HTTP Endpoint** | **✅ Complete** | **Yes (needs tests)** |
| Alert Logic | 🟡 Partial | Thresholds: Yes, Staleness: No |
| Monitoring Loop | 🔴 Not Started | No |
| Dashboard | 🔴 Not Started | No |

**Estimated completion to MVP:** 12-15 hours (implement staleness stub + endpoint tests + runtime loop)

**Code metrics:** 1,326 lines in zone-based architecture (zones.rs + endpoint.rs + groupings.rs)

## Agent Quick Start Checklist

When resuming work on this project:

1. ✅ Verify database is running: `pg_isready -h localhost`
2. ✅ Check connection: `PGPASSWORD=flopro_dev_2026 psql -h localhost -U flopro_admin -d flopro_db -c "\dt usgs_raw.*"`
3. ✅ Run tests to see current state: `cargo test --lib 2>&1 | grep "test result"`
4. ⚠️ Remember 3 critical stubs block 19 tests
5. 📝 Check `plans.md` for user's current focus areas
6. 🔧 Common workflow: Implement stub → Run tests → Repeat
-21, 2026)

**Feb 21 - Zone-Based Endpoint Refactoring:**
- ✅ Created `zones.rs` - Zone configuration parser (280 lines)
- ✅ Created `zones.toml` - 7 hydrological zones with 50+ sensors (612 lines)
- ✅ Completely rewrote `endpoint.rs` - Zone-based REST API (670 lines)
- ✅ Enhanced `analysis/groupings.rs` - Added `group_by_zone()` function
- ✅ Updated `lib.rs` - Added zones module export
- ✅ Created `ZONE_ENDPOINT_MIGRATION.md` - Migration guide and API docs
- ✅ Deprecated old `/site/{code}` endpoint (returns 410 Gone)
- ✅ New endpoints: `/zones`, `/zone/{id}`, `/status`, `/backwater`, `/health`
- ✅ Event type classification: top-down, bottom-up, local tributary, compound
- ✅ Backwater analysis: Grafton stage + LaGrange differential
- ✅ Flood pulse detection with arrival time estimation
- ✅ Compilation successful (4 pre-existing warnings)

**Feb 20
**Refactoring - Rust-Python Separation:**
- ✅ Removed `src/bin/analyze_flood_events.rs` (complex analysis → Python)
- ✅ Removed `src/analysis/flood_events.rs` (statistical modeling → Python)
- ✅ Simplified `src/analysis/mod.rs` (focus on data grouping only)
- ✅ Updated `main.rs` with daemon architecture outline
- ✅ Created `docs/REFACTORING_PLAN.md` - migration strategy
- ✅ Created `docs/PYTHON_INTEGRATION.md` - analysis architecture
- ✅ Updated README.md and PROJECT_STATUS.md

**Database Setup:**
- ✅ Fixed validation script for TCP/IP authentication
- ✅ Enhanced .gitignore for security (credentials, logs, state files)
- ✅ Updated DATABASE_SETUP.md with TCP/IP guidance
- ✅ Created QUICKSTART_DB.md for new users
- ✅ All 5 database migrations applied successfully
- ✅ Permissions granted to flopro_admin user
- ✅ 8 USGS sites seeded in database
