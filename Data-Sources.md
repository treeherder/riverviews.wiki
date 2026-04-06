# Data Sources

Riverviews ingests data from three operational source families: USGS NWIS stream gauges, USACE CWMS lock/dam infrastructure, and IEM/ASOS weather stations. Each has a dedicated TOML config file and Rust ingest module.

---

## 1. USGS NWIS — Stream Gauges

**Config:** `flomon_service/usgs_stations.toml`  
**Ingest:** `src/ingest/usgs.rs`  
**Schemas:** `usgs_raw.sites`, `usgs_raw.gauge_readings`, `usgs_raw.monitoring_state`

### Two APIs

| API | Endpoint | Resolution | Retention | Use |
|-----|----------|------------|-----------|-----|
| Instantaneous Values (IV) | `/nwis/iv/` | 15-minute | 120 days rolling | Real-time monitoring |
| Daily Values (DV) | `/nwis/dv/` | 1 per day | Full station history | Historical analysis |

The IV API covers the last 120 days only. DV provides 87+ years for Illinois River stations (1939–present). Riverviews loads both: daily means for history, 15-minute readings for recent events.

### Parameters

| Code | Name | Unit | Use |
|------|------|------|-----|
| `00060` | Discharge (streamflow) | cfs | Flood magnitude |
| `00065` | Gage height (stage) | ft | Inundation extent, NWS thresholds |

### Data Quality

- Sentinel value `-999999` = no data; never stored.
- Qualifier `P` = provisional (±5–10%), `A` = approved (±2–5%).
- Staleness threshold: 20 min for critical stations, 60 min for others.

### Illinois River Stations (8)

| Site | Name | Status | Notes |
|------|------|--------|-------|
| 05567500 | Illinois River at Peoria | ✅ | Pool gauge |
| 05568500 | Illinois River at Kingston Mines | ✅ | Primary reference |
| 05568000 | Illinois River at Chillicothe | ✅ | Upstream warning |
| 05552500 | Illinois River at Marseilles | ✅ | Far upstream |
| 05570000 | Spoon River at Seville | ✅ | Tributary |
| 05557000 | Illinois River at Henry | ❌ | USGS equipment offline |
| 05568580 | Mackinaw River near Congerville | ❌ | USGS equipment offline |
| 05536890 | Chicago Sanitary & Ship Canal | ❌ | USGS equipment offline |

See [Illinois-River-Implementation.md](Illinois-River-Implementation.md) for NWS flood thresholds per station.

---

## 2. USACE CWMS — Locks, Dams, and Mississippi River

**Config:** `flomon_service/usace_stations.toml`  
**Ingest:** `src/ingest/cwms.rs`  
**Schema:** `usace.*`  
**API base:** `https://cwms-data.usace.army.mil/cwms-data/`

CWMS provides pool elevations (upstream of dams), tailwater stages (downstream), and lockage counts. This data is essential for:
- **Backwater detection** — Mississippi River stage at Grafton drives pool loss at LaGrange and Peoria
- **Pool-loss detection** — When Mississippi floods, Peoria pool elevation approaches tailwater; pool level becomes meaningless and tailwater is the primary indicator
- **Hydraulic control analysis** — Which structure is controlling water levels

### Datum Note

USGS gauges use NAVD88. CWMS uses NGVD29. Always document datum when comparing values or setting cross-source thresholds.

### Catalog Discovery

Timeseries IDs are **not hardcoded** — the ingest module queries the `/catalog/TIMESERIES` endpoint at startup to discover available timeseries for each configured location. This avoids breakage when USACE renames or reorganises their catalog.

```
GET https://cwms-data.usace.army.mil/cwms-data/catalog/TIMESERIES?office=MVR&like=Peoria.*&format=json
```

### Configured Locations (10)

**Mississippi River (MVS District — backwater source):**
| Location | Data Type | Status |
|----------|-----------|--------|
| Grafton-Mississippi | Stage | ⚠️ Limited — catalog found, real-time sparse |
| Alton-Mississippi | Stage | ❌ No timeseries in catalog |
| Hannibal-Mississippi | Stage | ❌ No timeseries in catalog |

**Illinois River Locks & Dams (MVR District):**
| Location | River Mile | Data Type | Status |
|----------|-----------|-----------|--------|
| LaGrange L&D (IL08) | 80.2 | Pool + Tailwater | ❌ MVR not in public CWMS API |
| Peoria L&D (IL07) | 157.6 | Pool + Tailwater | ❌ MVR not in public CWMS API |
| Starved Rock L&D (IL06) | 231.0 | Pool | ❌ MVR not in public CWMS API |
| Marseilles L&D (IL05) | 246.5 | Pool | ❌ MVR not in public CWMS API |
| Dresden Island L&D (IL04) | 271.5 | Pool | ❌ MVR not in public CWMS API |
| Brandon Road L&D (IL03) | 286.0 | Pool | ❌ MVR not in public CWMS API |
| Lockport L&D (IL02) | 291.5 | Pool | ❌ MVR not in public CWMS API |

MVR district data is the primary gap in the current implementation. Alternative being investigated: `https://rivergages.mvr.usace.army.mil/`. See [CWMS_INTEGRATION_SUMMARY.md](../flomon_service/docs/CWMS_INTEGRATION_SUMMARY.md) for details.

---

## 3. IEM/ASOS — Weather Stations

**Config:** `flomon_service/iem_asos.toml`  
**Ingest:** `src/ingest/iem.rs`  
**Schema:** `noaa.*`  
**API:** `https://mesonet.agron.iastate.edu/cgi-bin/request/asos.py`

ASOS (Automated Surface Observing System) stations provide precipitation, temperature, wind, and pressure. The Iowa Environmental Mesonet (IEM) archives ASOS data and provides a free REST API with 1-minute resolution back to ~2000.

### Parameters Collected

| Parameter | Description | Flood Use |
|-----------|-------------|-----------|
| `p01m` | 1-minute precipitation (in) | Accumulation windows (6h/12h/24h/48h) |
| `tmpf` | Temperature (°F) | Rain vs. snow discrimination |
| `dwpf` | Dewpoint (°F) | Atmospheric moisture |
| `sknt` | Wind speed (kt) | Storm tracking |
| `mslp` | Pressure (mb) | Frontal system tracking |

### Basin Assignment

Each ASOS station is assigned to an upstream tributary basin. Precipitation at that station drives streamflow at the associated USGS gauge after the configured lag time. This relationship is defined in `iem_asos.toml` via `upstream_gauges` and `basin` fields.

### Precipitation Thresholds by Basin

| Basin | 6h Watch | 6h Warning | 24h Watch | 24h Warning | Lag to Peak |
|-------|----------|------------|-----------|-------------|-------------|
| Illinois River (Peoria reach) | 1.5" | 2.5" | 3.0" | 5.0" | ~48h |
| Mackinaw River | 1.0" | 2.0" | 2.5" | 4.0" | ~12h |
| Spoon River | 1.2" | 2.5" | 3.0" | 5.0" | ~18h |
| Sangamon River | 1.5" | 3.0" | 3.5" | 5.5" | ~24h |
| Des Plaines River | 1.0" | 2.0" | 2.5" | 4.5" | ~6h |

### Polling Priority

Priority keywords in the `relevance` field of `iem_asos.toml` control poll frequency:

| Keyword | Interval |
|---------|----------|
| `PRIMARY` / `CRITICAL` | 15 min |
| `HIGH` / `UPSTREAM` | 60 min |
| `EXTENDED` / `CONFLUENCE` | 6 hr |
| (default) | Daily |

### Illinois River Stations (6 — all operational)

| Station | Name | Priority | Basin |
|---------|------|----------|-------|
| KPIA | Peoria International Airport | CRITICAL | Illinois River - Peoria reach |
| KBMI | Central Illinois Regional (Bloomington) | HIGH | Mackinaw River |
| KSPI | Abraham Lincoln Capital (Springfield) | HIGH | Sangamon River |
| KGBG | Galesburg Airport | HIGH | Spoon River |
| KORD | Chicago O'Hare | MEDIUM | Des Plaines River |
| KPWK | Chicago Executive (Wheeling) | MEDIUM | Des Plaines tributary |

All 6 stations operational. 16 integration tests passing.

See [ASOS_IMPLEMENTATION.md](../flomon_service/docs/ASOS_IMPLEMENTATION.md) for full configuration reference.

---

## Planned Sources

| Source | Data | Status |
|--------|------|--------|
| NOAA NDFD | Quantitative precipitation forecasts (1–7 day) | Schema designed, not implemented |
| NOAA MRMS | Radar-estimated observed rainfall | Schema designed, not implemented |
| NWS CAP | Live flood watches/warnings, AHPS river forecasts | Not started |
| NRCS SNOTEL / NOAA CPC / NASA SMAP | Soil moisture and basin saturation | Not started |
