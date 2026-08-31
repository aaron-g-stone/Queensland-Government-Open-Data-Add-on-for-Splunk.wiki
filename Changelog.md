# Changelog

## 0.4.0

- **Sourcetype now auto-fills per preset.** Selecting a Popular dataset now sets Resource ID, Fields to ingest, *and* Sourcetype (`qldgov:opendata:<dataset>`, e.g. `qldgov:opendata:hospitals`) in one action.
- Added a matching `props.conf` stanza for every preset sourcetype (JSON `KV_MODE`, ingest-time timestamping), not just the generic fallback.

## 0.3.0

- **Fixed:** the live field picker returned no options at all. Root cause: the custom REST handler's `setup()` never declared `portal_base_url`/`resource_id` as supported args via `self.supportedArgs.addOptArg(...)`, so Splunk's admin EAI framework stripped those query parameters before `handleList()` ever saw them.
- **Popular dataset presets now also auto-fill "Fields to ingest"** with that dataset's complete field list, not just the Resource ID.
- **Open Data Portal base URL is now read-only** (`options.enable: false`) — all presets and most public datasets live at `data.qld.gov.au`, so this is fixed rather than editable.

## 0.2.1

- **Fixed:** the Popular dataset dropdown appeared empty / selecting an entry did nothing. Root cause: the static option list was defined under `options.items`, which the UCC schema technically permits but the `singleSelect` frontend component never actually reads (it only reads `options.autoCompleteFields`). Corrected the key.
- **Fixed:** the app opened to the Configuration page instead of Inputs. Added `"defaultView": "inputs"` to `globalConfig.json`'s `meta`.

## 0.2.0

- **Renamed** the add-on from `ta_qld_hospitals` ("Queensland Public Hospitals Technical Add-on for eHealth Queensland") to **`ta_qld_open_data`** ("Queensland Government Open Data Technical Add-on for Splunk"), reflecting that it had become a generic collector rather than a hospitals-only one. New app icon.
- Removed "CKAN" from user-facing naming: input type `ckan_dataset` → `dataset`, field `ckan_base_url` → `portal_base_url`, sourcetype prefix `qldgov:ckan:*` → `qldgov:opendata:*`, module/class names updated to match.
- **Added the "Popular dataset" quick-pick** — a curated, verified list of 8 well-known Queensland Government datasets that auto-fill Resource ID via `modifyFieldsOnValue`, alongside a "Custom / other" option for anything else.
- Added `additional_packaging.py` to merge the field picker's custom REST endpoint into UCC's generated `restmap.conf`, and to automate the portability cleanup step (removing compiled `charset_normalizer` binaries).

## 0.1.0

- **Generalized** the input from a single hardcoded hospitals dataset to any CKAN DataStore `resource_id`.
- **Added Splunk field-name normalization** — source field names (mixed-case, spaces) converted to lowercase `snake_case`, with `_id` renamed to `ckan_id` and collision de-duplication.
- **Added the live "Fields to ingest" multiselect**, backed by a new custom `admin_external` REST handler querying `datastore_search?limit=0` for field metadata, refreshing via `options.dependencies` on Portal base URL and Resource ID.
- Added a per-input `sourcetype` field (default `qldgov:ckan:record`) so different datasets could get distinct sourcetypes.

## 0.0.1

- Initial version. Single-purpose input scoped to the Queensland Public Hospitals dataset (`resource_id=7de61fec-6670-4cad-a163-d955f0102cef`), no authentication (public API), events-only ingestion, daily polling, fixed sourcetype `qldhealth:hospitals:facility`.
- Established the core collection pattern: `datastore_search` pagination via `limit`/`offset`, retry/backoff on transient errors, KV Store checkpointing for operational visibility, proxy support via the standard UCC proxy tab.
- Passed `splunk-appinspect --included-tags cloud` clean (0 error / 0 failure / 0 future_failure) from the first build.
