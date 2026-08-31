# Architecture

## Overview

The add-on is built with Splunk's [UCC Framework](https://splunk.github.io/addonfactory-ucc-generator/) and has three custom Python components on top of the UCC-generated scaffolding:

```
package/bin/
├── qld_open_data_common.py       # Shared: API client, proxy/conf helpers, field normalization
├── qld_open_data_helper.py       # Modular input entry point (polls the API, writes events)
└── qld_open_data_fields_rh.py    # Custom REST handler backing the live field picker
```

## Modular input (`qld_open_data_helper.py`)

For each configured input, on each scheduled run:

1. Reads the input's configuration: `portal_base_url`, `resource_id`, `selected_fields` (comma-delimited raw field ids, or empty for "all"), `sourcetype`, `page_size`, `index`.
2. Builds an `OpenDataStoreClient` (from `qld_open_data_common.py`), configured with proxy settings read from the add-on's Proxy configuration.
3. Paginates through `datastore_search` using `limit`/`offset` until all records are retrieved. If `selected_fields` is set, the API's own `fields` parameter is used so only those columns are requested — reducing payload size rather than filtering client-side.
4. For each record, normalizes the keys (see [Field Naming and Normalization](Field-Naming-and-Normalization)) and writes it as a single Splunk event via `event_writer.write_event()`, with the configured `index`, `sourcetype`, and `source` (the input name).
5. Updates a KV Store checkpoint (`ta_qld_open_data_checkpoints`) recording the run's timestamp and record count.
6. Logs start/end and, on failure, the exception — using `solnlib.log` helpers so log format is consistent with other UCC-based add-ons.

### Why full-snapshot polling, not incremental

CKAN DataStore resources generally have no reliable per-record "last modified" field. Rather than guess at one, every poll re-ingests the resource's **current full snapshot** — one event per record, every interval. This is simple and correct, at the cost of re-indexing unchanged data each time. It's the reason the [interval](Creating-an-Input) defaults to daily rather than something more frequent, and why large datasets (Road Crash Locations, 400k+ rows) need interval tuning.

The KV Store checkpoint therefore isn't used for resuming an interrupted incremental fetch — there's no cursor to resume. It exists purely for **operational visibility**: `last_run_epoch` and `record_count` per input, so you can tell from the KV Store whether an input's last poll actually completed and how many records it got.

### Resilience

`OpenDataStoreClient._get()` retries on:

- **Network/timeout errors** — exponential backoff, capped at 60s, up to 5 attempts.
- **HTTP 429** (rate limited) — honors the `Retry-After` header if present, otherwise the same backoff.
- **HTTP 5xx** — same backoff.

Any other HTTP error raises immediately via `resp.raise_for_status()`.

## Live field picker (`qld_open_data_fields_rh.py`)

The **Fields to ingest** multiselect on the Inputs form doesn't use a static list — it calls a custom REST endpoint every time you change **Open Data Portal base URL** or **Resource ID** (configured via `options.dependencies` in `globalConfig.json`).

The handler:

1. Reads `portal_base_url` and `resource_id` from the request's query parameters.
2. Calls `datastore_search?resource_id=...&limit=0` — `limit=0` returns the resource's field metadata with **zero rows**, so the picker never has to download actual data just to list column names.
3. Returns each field as an option: `value` = the raw source field id (needed later to build the `fields` API parameter correctly), `label` = the normalized Splunk field name plus the original in parentheses.
4. On any error (network failure, invalid resource_id, etc.), logs a warning and returns an empty option list rather than surfacing an error in the UI — the picker just stays empty until the input is valid.

This is implemented as a classic `splunk.admin.MConfigHandler` subclass (an `admin_external` handler), **not** through UCC's account/input CRUD generation — because it isn't modeling a config entity, just serving a dynamic lookup.

### Why `setup()` explicitly declares supported args

```python
def setup(self):
    if self.requestedAction == admin.ACTION_LIST:
        self.supportedArgs.addOptArg("portal_base_url")
        self.supportedArgs.addOptArg("resource_id")
```

Splunk's admin EAI framework strips any query argument that hasn't been explicitly declared as a supported arg before `handleList()` ever sees it. Without this, `self.callerArgs.data` would always be empty for these two keys regardless of what the frontend sent — the picker would silently return nothing. This was a real bug hit during development (see [Changelog](Changelog), v0.3.0) and is documented here so it doesn't get "cleaned up" away by accident later.

### Registering the custom endpoint: `additional_packaging.py`

UCC's `ucc-gen build` step **fully regenerates** `default/restmap.conf` from `globalConfig.json` every time — it doesn't merge with anything already present in `package/default/`. A hand-written `restmap.conf` placed there would either be ignored (if UCC's own copy step runs after and overwrites it) or silently clobber the CRUD handlers UCC generates for the Inputs and Configuration pages.

Instead, `additional_packaging.py` (at the project root, next to `package/`) defines a `cleanup_output_files(output_directory, ta_name)` hook that `ucc-gen build` calls automatically **after** generating everything else. It:

1. Appends the field picker's `admin_external`/`admin` stanzas to the already-generated `restmap.conf`, if they're not already present:

    ```ini
    [admin_external:ta_qld_open_data_open_data_fields]
    handlertype = python
    python.version = python3
    python.required = 3.9, 3.13
    handlerfile = qld_open_data_fields_rh.py
    handleractions = list
    handlerpersistentmode = true

    [admin:ta_qld_open_data_open_data_fields_group]
    match = /
    members = ta_qld_open_data_open_data_fields
    ```

2. Removes compiled `charset_normalizer` binaries from the output `lib/` directory (see [Building From Source § Portability](Building-From-Source)) — automating a step that would otherwise need to be run by hand after every build.

The `globalConfig.json` side references this endpoint via `options.referenceName: "open_data_fields"` on the `selected_fields` entity — the UCC frontend resolves this to a call against `{restRoot}_{referenceName}`, i.e. `ta_qld_open_data_open_data_fields`, matching the stanza name above.

## Shared module (`qld_open_data_common.py`)

Used by both the modular input and the REST handler, so proxy handling, the API client, and field normalization behave identically in both places:

- `normalize_field_name()` / `normalize_record_keys()` — see [Field Naming and Normalization](Field-Naming-and-Normalization).
- `get_proxy_settings()` — reads the add-on's Proxy configuration stanza and builds a `requests`-compatible `proxies` dict, or `None` if proxying is disabled.
- `OpenDataStoreClient` — the CKAN DataStore API client (`get_fields()` for the picker, `fetch_all_records()` for the modular input).
- `OpenDataApiError` — raised when the CKAN API responds with `"success": false`.

## Sourcetypes

Every preset auto-fills its own sourcetype (see [Popular Dataset Presets](Popular-Dataset-Presets)), each with a matching `props.conf` stanza (`SHOULD_LINEMERGE = false`, `KV_MODE = json`, `DATETIME_CONFIG = CURRENT` — events are timestamped at ingest time since CKAN records have no reliable per-record timestamp). Custom/other inputs default to `qldgov:opendata:record`, which has the same stanza settings.
