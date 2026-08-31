# Data Model and Sourcetypes

## Event format

Each Splunk event is a single JSON object representing one record from the source dataset, with keys normalized per [Field Naming and Normalization](Field-Naming-and-Normalization). There is no wrapping/enveloping — the event body *is* the record.

Example event (Queensland Public Hospitals preset, illustrative):

```json
{
  "ckan_id": 42,
  "hospital_and_health_service": "Metro North",
  "facility_idenitifier": "12345",
  "facility_name": "Example Hospital",
  "address": "1 Example Street, Example Suburb QLD 4000",
  "phone_number": "07 3000 0000",
  "fax_number": "07 3000 0001"
}
```

Event metadata:

| | |
|---|---|
| `sourcetype` | Configurable per input; auto-filled for presets (see below) |
| `source` | The input's name |
| `index` | Configurable per input |
| `_time` | Ingest time (`DATETIME_CONFIG = CURRENT` — CKAN records generally carry no reliable per-record timestamp) |

## `props.conf` stanzas

Every sourcetype used by a preset ships with a matching stanza, plus a generic fallback for custom/other inputs:

```ini
[qldgov:opendata:record]
SHOULD_LINEMERGE = false
LINE_BREAKER = ([\r\n]+)
TRUNCATE = 0
KV_MODE = json
DATETIME_CONFIG = CURRENT
disabled = false
```

The same settings are applied to every preset sourcetype:

| Sourcetype | Dataset |
|---|---|
| `qldgov:opendata:record` | Generic / custom resources |
| `qldgov:opendata:hospitals` | Queensland Public Hospitals |
| `qldgov:opendata:hospital_performance` | Hospital Performance — Facilities |
| `qldgov:opendata:speed_cameras` | Active Mobile Speed Camera Sites |
| `qldgov:opendata:road_crash_locations` | Road Crash Locations (QLD Roads) |
| `qldgov:opendata:road_crash_casualties` | Road Crash Casualties (QLD Roads) |
| `qldgov:opendata:schools` | State & Non-State School Details |
| `qldgov:opendata:transport_centres` | Transport Customer Service Centres |
| `qldgov:opendata:cadastral_maps` | Cadastral Key Maps — Queensland |

`KV_MODE = json` means Splunk automatically extracts each top-level JSON key as a searchable field at search time — no explicit field extractions are shipped, since the JSON structure is self-describing.

## Naming convention

Sourcetypes follow Splunk's recommended `vendor:product:datatype` pattern: `qldgov` (vendor) : `opendata` (product/source) : `<dataset>` (datatype). Custom sourcetypes you set yourself are validated against the pattern `^[a-z0-9]+(:[a-z0-9_]+)*$` — lowercase alphanumeric segments separated by colons.

## Common Information Model (CIM)

This add-on does **not** map to any Splunk CIM data model. The datasets it collects (hospital directories, road crash statistics, school listings, etc.) are heterogeneous reference/statistical data, not a natural fit for CIM's security/IT-operations-oriented models. If you build searches or dashboards against this data, you'll be working directly with the normalized field names documented per-dataset in [Popular Dataset Presets](Popular-Dataset-Presets), not CIM-standard field names.

## No credentials or PII

The datasets collected by this add-on's presets are Queensland Government open/public data releases — there's no expectation of sensitive personal information in a normal configuration. If you point the generic collector at a different, non-preset CKAN resource, verify yourself that the data is appropriate to index given your organization's data handling policies — the add-on has no built-in filtering for this.
