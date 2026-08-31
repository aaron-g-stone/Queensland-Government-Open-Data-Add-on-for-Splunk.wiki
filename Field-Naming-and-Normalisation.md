# Field Naming and Normalisation

CKAN DataStore field names are whatever the original dataset publisher used — often mixed-case, containing spaces, and inconsistent between datasets (`"Hospital and Health Service"` vs `FacilityCode` vs `Crash_Ref_Number`). Splunk works best with lowercase, underscore-separated field names, so every record's keys are normalized before being written as an event.

## The normalization rule

Implemented in `normalize_field_name()` in `qld_open_data_common.py`:

1. Strip leading/trailing whitespace.
2. **Special case:** if the raw name is exactly `_id` (CKAN's synthetic row identifier), it becomes `ckan_id`. This is deliberate — Splunk hides underscore-prefixed fields from the default field list by convention, and this field is genuinely useful (it's the DataStore's internal row number), so it's renamed rather than left as `_id` where it would be hidden by accident.
3. Lowercase the entire string.
4. Any run of one or more non-alphanumeric characters (spaces, punctuation, etc.) becomes a single underscore.
5. Leading/trailing underscores are stripped.
6. If the result would start with a digit, it's prefixed with `f_`.
7. If normalization produces an empty string, it falls back to the literal name `field`.

## Examples

| Source field | Normalized Splunk field |
|---|---|
| `_id` | `ckan_id` |
| `Hospital and Health Service` | `hospital_and_health_service` |
| `Facility Idenitifier` | `facility_idenitifier` |
| `FacilityCode` | `facilitycode` |
| `Crash_Ref_Number` | `crash_ref_number` |
| `Map preview filesize (Megabytes)` | `map_preview_filesize_megabytes` |

Note that normalization doesn't fix source-data spelling quirks (e.g. `Facility Idenitifier` from the Hospitals dataset stays misspelled after normalization — it only standardizes casing/separators, not content).

## Collision handling

Because normalization is lossy (different source names can normalize to the same result — e.g. `Facility Code` and `facility_code` would both become `facility_code`), `normalize_record_keys()` de-duplicates within each record: if a second field would produce a key that's already been used, it gets a numeric suffix (`facility_code_2`, `facility_code_3`, ...) rather than silently overwriting the first field's value.

## Where this shows up in the UI

The **Fields to ingest** live picker (see [Creating an Input](Creating-an-Input)) shows each field's label as:

```
<normalized_name>  (<original source field id>)
```

so you can see exactly what Splunk field name you'll get before selecting it. The picker's underlying *value*, however, is always the original unmodified source field id — that's what gets sent to the CKAN API's `fields` parameter to request specific columns; normalization happens afterward, at ingest time, in the modular input itself.
