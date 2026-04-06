# Illinois River Basin Implementation

This page documents the specific implementation details for the Illinois River basin reference deployment, including configured stations, operational status, and basin-specific parameters.

## Overview

The Illinois River basin implementation serves as a reference deployment demonstrating the capabilities of the Riverviews flood monitoring system. It focuses on Peoria, Illinois and Upper Peoria Lake with sensors spanning from the Mississippi River confluence through the Chicago area.

**Geographic Coverage:** Mississippi River backwater source → Illinois River mainstem → Major tributaries → Chicago waterway system

---

## USGS Stream Gauges

### Configured Stations (8)

**Main Stem Illinois River:**
- **05567500** - Illinois River at Peoria, IL (Peoria pool gauge)
- **05568500** - Illinois River at Kingston Mines, IL (primary reference, 10 mi downstream of Peoria)
- **05568000** - Illinois River at Chillicothe, IL (20 mi upstream warning)
- **05552500** - Illinois River at Marseilles, IL (far upstream)

**Tributaries:**
- **05570000** - Spoon River at Seville, IL (enters at Havana)
- **05568580** - Mackinaw River near Congerville, IL (enters near Pekin)
- **05557000** - Illinois River at Henry, IL (mid-basin reference)

**Chicago Waterway System:**
- **05536890** - Chicago Sanitary and Ship Canal at Romeoville, IL

### Operational Status (as of March 2026)

**✅ Working (5/8 - 62.5%):**
- Kingston Mines (05568500) - Primary reference
- Peoria pool (05567500) - Pool gauge
- Chillicothe (05568000) - Upstream warning
- Marseilles (05552500) - Far upstream
- Spoon River (05570000) - Tributary

**❌ Offline (3/8):**
- Henry (05557000) - USGS equipment issues
- Mackinaw River (05568580) - USGS equipment issues
- Chicago Sanitary Canal (05536890) - USGS equipment issues

### Historical Data Loaded

- **Time Range:** 1939-present (87 years)
- **Records:** Daily values for all 8 stations
- **Peak Flows:** 118 historical flood events (1993-2026)
- **Total Data Points:** ~300,000 daily observations

### NWS Flood Thresholds

All stations configured with official NWS flood stage thresholds:
- **Action Stage** - Preparation/monitoring begins
- **Minor Flood Stage** - Agricultural lands, low roads
- **Moderate Flood Stage** - Structures threatened
- **Major Flood Stage** - Widespread severe inundation

Example (Kingston Mines):
- Action: 14.0 ft | Flood: 16.0 ft | Moderate: 20.0 ft | Major: 24.0 ft

---

## ASOS Weather Stations

### Configured Stations (6)

**CRITICAL Priority (15-min polling):**
- **KPIA** - Peoria International Airport
  - Basin: Illinois River - Peoria reach
  - Role: Primary local precipitation monitoring
  - Upstream Gauge: 05568500 (Kingston Mines)

**HIGH Priority (60-min polling):**
- **KBMI** - Central Illinois Regional Airport (Bloomington-Normal)
  - Basin: Mackinaw River
  - Lag Time: 12-24 hours to Illinois River peak
  - Upstream Gauge: 05568580 (Mackinaw River)

- **KSPI** - Abraham Lincoln Capital Airport (Springfield)
  - Basin: Sangamon River
  - Lag Time: 24+ hours to downstream effects
  - Role: Southern basin reference

- **KGBG** - Galesburg Airport
  - Basin: Spoon River
  - Lag Time: 18-36 hours to Spoon River peak
  - Upstream Gauge: 05570000 (Spoon River)

**MEDIUM Priority (6-hr polling):**
- **KORD** - Chicago O'Hare International Airport
  - Basin: Des Plaines River
  - Lag Time: 6 hours (urban basin)
  - Role: Northern basin context

- **KPWK** - Chicago Executive Airport (Wheeling)
  - Basin: Des Plaines River tributary
  - Role: Extended northern coverage

### Basin Precipitation Thresholds

Configured watch and warning thresholds by basin:

| Basin | 6-Hour Watch | 6-Hour Warning | 24-Hour Watch | 24-Hour Warning | Lag Time |
|-------|--------------|----------------|---------------|-----------------|----------|
| **Illinois River** | 1.5" | 2.5" | 3.0" | 5.0" | 48 hours |
| **Mackinaw River** | 1.0" | 2.0" | 2.5" | 4.0" | 12 hours |
| **Spoon River** | 1.2" | 2.5" | 3.0" | 5.0" | 18 hours |
| **Sangamon River** | 1.5" | 3.0" | 3.5" | 5.5" | 24 hours |
| **Des Plaines River** | 1.0" | 2.0" | 2.5" | 4.5" | 6 hours |

### Operational Status

**✅ 100% Operational (6/6 stations)**
- All stations returning complete data
- Temperature, precipitation, wind, pressure all available
- 16 integration tests passing
- High-resolution 1-minute precipitation data available from 2000-present

---

## USACE CWMS Locations

### Configured Locations (10)

**Mississippi River (Backwater Source):**
- **Grafton-Mississippi** (MVS District)
- **Alton-Mississippi** (MVS District)
- **Hannibal-Mississippi** (MVS District)

**Illinois River Locks & Dams:**
- **Peoria-Pool** (IL07, river mile 157.6)
- **LaGrange-Pool** (IL08, river mile 80.2)
- **Starved Rock-Pool** (IL06, river mile 231.0)
- **Marseilles-Pool** (IL05, river mile 246.5)
- **Dresden Island-Pool** (IL04, river mile 271.5)
- **Brandon Road-Pool** (IL03, river mile 286.0)
- **Lockport-Pool** (IL02, river mile 291.5)

### Operational Status

**⚠️ Limited Data Availability**
- ❌ Illinois River locks (MVR District): NOT available in public CWMS API
- ⚠️ Grafton (MVS District): Catalog found, limited real-time data
- ❌ Alton, Hannibal: No timeseries found in catalog

**Infrastructure Status:**
- ✅ Runtime catalog discovery implemented
- ✅ Database schema deployed
- ✅ Backwater detection algorithms functional
- 🔍 Investigating alternative: `https://rivergages.mvr.usace.army.mil/`

---

## Zone-Based Architecture

### 7 Hydrological Zones

The system organizes sensors into zones representing flood propagation paths:

| Zone | Name | Lead Time | Primary Sensors | Role |
|------|------|-----------|-----------------|------|
| **0** | Mississippi River | 12h-5 days | Grafton, Alton, Hannibal | Backwater source detection |
| **1** | Lower Illinois | 6-24 hours | LaGrange, Havana, Spoon River | Backwater interface |
| **2** | Upper Peoria Lake | 0-6 hours | Peoria pool, Kingston Mines | **Property zone** (primary monitoring) |
| **3** | Local Tributaries | 6-18 hours | Mackinaw, Spoon, KBMI | Tributary flood monitoring |
| **4** | Mid Illinois | 18-48 hours | Henry, Starved Rock | Upstream flood propagation |
| **5** | Upper Illinois | 36-72 hours | Dresden, Kankakee, Des Plaines | Confluence monitoring |
| **6** | Chicago CAWS | 3-5 days | Lockport, CSSC, KORD weather | Lake Michigan drainage |

### Flood Type Classification

**Top-down Flooding:**
- Upstream zones (4-6) elevated
- Flows downstream to property zone
- Lead time: 36-120 hours

**Bottom-up (Backwater) Flooding:**
- Mississippi River (Zone 0) blocks Illinois drainage
- Water backs up from confluence
- Lead time: 12-120 hours (depending on Mississippi rise rate)

**Local Tributary Flooding:**
- Zone 3 precipitation events
- Flash flooding from tributaries
- Lead time: 6-18 hours (limited warning)

**Compound Flooding:**
- Multiple zones active simultaneously
- Worst-case scenario
- Cumulative effects exceed individual predictions

---

## Database Statistics

### Historical Data Volume

- **USGS Daily Values:** ~300,000 records (1939-2026, 8 stations)
- **USGS Instantaneous Values:** Last 120 days, 15-minute resolution
- **NWS Peak Flow Events:** 118 flood crests (1993-2026)
- **ASOS Observations:** High-resolution data from 2000-present

### Schema Organization

- `usgs_raw.*` - USGS stream gauge data
- `nws.*` - Flood events and thresholds
- `asos.*` - Weather station observations
- `usace.*` - CWMS lock/dam data (schema ready, limited data)
- `flood_analysis.*` - Analysis results and models

---

## Configuration Files

All implementation-specific details are defined in TOML configuration files:

- **usgs_stations.toml** - 8 USGS gauges with metadata, thresholds, coordinates
- **iem_asos.toml** - 6 ASOS stations with priority levels and basin assignments
- **usace_stations.toml** - 10 USACE locations with pool targets and river miles
- **zones.toml** - 7 zone definitions with member sensors and lead times

These files can be modified without code changes to adapt the system to different river basins.

---

## API Endpoints

Zone-based monitoring endpoints (running on `http://localhost:8080`):

- `GET /health` - Service health check
- `GET /zones` - List all zones with metadata
- `GET /zone/{id}` - Detailed readings for specific zone
- `GET /status` - Overall basin flood status
- `GET /backwater` - Backwater risk analysis (Zone 0 → Zone 2)

---

## Documentation References

For more details on the Illinois River implementation:

- [zones.toml](../flomon_service/zones.toml) - Zone definitions
- [usgs_stations.toml](../flomon_service/usgs_stations.toml) - Station registry
- [ASOS_IMPLEMENTATION.md](../flomon_service/docs/ASOS_IMPLEMENTATION.md) - Weather monitoring
- [ZONE_ENDPOINT_MIGRATION.md](ZONE_ENDPOINT_MIGRATION.md) - API documentation
