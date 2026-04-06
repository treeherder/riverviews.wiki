# Zone-Based HTTP API

flomon_service exposes a REST API on port 8080 organised around hydrological zones. All responses are JSON.

---

## Endpoints

### `GET /health`

Service liveness check. Returns 200 when the daemon is running and connected to the database.

```json
{ "status": "ok" }
```

---

### `GET /zones`

Lists all configured zones with metadata.

```json
{
  "zones": [
    {
      "zone_id": 2,
      "name": "Upper Peoria Lake",
      "lead_time_hours_min": 0,
      "lead_time_hours_max": 6,
      "primary_alert_condition": "Stage above flood at Kingston Mines or Peoria pool loss",
      "sensor_count": 6
    }
  ],
  "system_time": "2026-04-06T12:00:00Z"
}
```

---

### `GET /zone/{id}`

Full sensor detail for a single zone (0–6).

```json
{
  "zone_id": 2,
  "zone_name": "Upper Peoria Lake",
  "description": "...",
  "metadata": {
    "lead_time_hours_min": 0,
    "lead_time_hours_max": 6,
    "primary_alert_condition": "..."
  },
  "sensors": [
    {
      "sensor_id": "05568500",
      "sensor_type": "stage_discharge",
      "role": "primary_reference",
      "location": "Illinois River at Kingston Mines, IL",
      "coordinates": { "lat": 40.5561, "lon": -89.7787 },
      "source": "USGS",
      "current_value": 14.2,
      "current_unit": "ft",
      "current_timestamp": "2026-04-06T11:45:00Z",
      "staleness_minutes": 18,
      "flood_stage_ft": 16.0,
      "action_stage_ft": 14.0,
      "relevance": "PRIMARY — direct flood indicator for Upper Peoria Lake"
    }
  ],
  "zone_status": {
    "alert_level": "WARNING",
    "active_sensors": 5,
    "stale_sensors": 1,
    "sensors_above_action": ["05568500"],
    "sensors_above_flood": []
  },
  "last_updated": "2026-04-06T12:00:00Z"
}
```

**`alert_level` values:** `NORMAL` → `WARNING` → `CRITICAL` → `DEGRADED` (data quality issue)

**`sensor_type` values:** `stage`, `stage_discharge`, `pool_elevation`, `tailwater`, `precipitation`, `precip_grid`

---

### `GET /status`

Overall basin status across all zones.

```json
{
  "overall_status": "FLOOD_WATCH",
  "active_zones": [
    {
      "zone_id": 2,
      "zone_name": "Upper Peoria Lake",
      "status": "WARNING",
      "lead_time_hours": 6,
      "key_sensors_elevated": ["05568500"]
    }
  ],
  "backwater_risk": {
    "risk_level": "MODERATE",
    "grafton_stage_ft": 22.1,
    "lagrange_pool_ft": 439.5,
    "lagrange_tailwater_ft": 439.1,
    "pool_tailwater_differential_ft": 0.4,
    "explanation": "Mississippi elevated; LaGrange differential narrowing"
  },
  "upstream_flood_pulse": {
    "pulse_detected": false,
    "estimated_arrival_hours": null,
    "source_zones": [],
    "explanation": "No elevated zones upstream of Zone 2"
  },
  "compound_event_risk": "MODERATE",
  "last_updated": "2026-04-06T12:00:00Z"
}
```

**`overall_status` values:** `NORMAL` → `ELEVATED` → `FLOOD_WATCH` → `FLOOD_WARNING`

**`compound_event_risk`:** `LOW` when no elevated zones; `MODERATE` when Zone 0 or zones 4–6 elevated alone; `HIGH` when both active simultaneously (bottom-up + top-down).

**`backwater_risk.risk_level`:**
- `LOW` — Grafton below 20 ft
- `MODERATE` — Grafton 20–25 ft or differential 0.5–2 ft
- `HIGH` — Grafton above 25 ft and differential < 0.5 ft
- `CRITICAL` — Pool loss: pool ≈ tailwater (dam has lost hydraulic control)

---

### `GET /backwater`

Detailed backwater analysis — Zone 0 (Mississippi) and Zone 1 (LaGrange) sensor readings with risk explanation. Response schema mirrors `backwater_risk` in `/status` but with additional sensor-level detail.

**Pool loss condition:** When the Mississippi floods high enough, the Illinois River above LaGrange L&D cannot drain south. Pool elevation approaches tailwater elevation. When `pool_tailwater_differential_ft` < 0.3 ft, pool level is no longer meaningful — tailwater is the primary flood indicator.

---

### `GET /forecast`

Lead-time forecast based on currently elevated zones. **Currently stubbed** — returns empty predictions.

---

## Alert Levels

| Level | Meaning | Dashboard color |
|-------|---------|-----------------|
| `NORMAL` | All sensors below action stage | Green |
| `WARNING` | One or more sensors above action stage | Yellow |
| `CRITICAL` | One or more sensors above flood stage | Red |
| `DEGRADED` | >50% of sensors stale or missing | Red (dim) |

## Staleness

A sensor's `staleness_minutes` is the age of `current_timestamp` relative to server time. Dashboard freshness indicators:
- < 30 min → green
- 30–120 min → yellow  
- > 120 min → red
