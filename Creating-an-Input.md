# Creating an Input

Go to **Inputs → Create New Input → Dataset**.

## Fields

### Name
A unique name for this input. Must begin with a letter and contain only letters, numbers, and underscores (1–100 characters).

### Interval
Poll interval in seconds. Allowed range: **300 – 604800** (5 minutes to 7 days). Default: **86400** (daily).

Most CKAN reference datasets change slowly, so daily polling is a reasonable default for most presets. Very large datasets — Road Crash Locations has 400,000+ rows — may warrant a longer interval, since every poll re-ingests the dataset's current full snapshot (see [Architecture](Architecture) for why there's no incremental mode).

### Index
Destination Splunk index for collected events.

### Popular dataset (optional quick pick)
A dropdown of curated, verified-working datasets. Selecting one of the eight presets automatically fills in three other fields on this form:

- **Resource ID**
- **Fields to ingest**
- **Sourcetype**

Choosing **"Custom / other"** (the default) leaves those fields for you to fill in manually — use this for any CKAN dataset not in the preset list. See [Popular Dataset Presets](Popular-Dataset-Presets) for the full list and what each preset fills in.

### Open Data Portal base URL
Fixed to `https://www.data.qld.gov.au` and shown **read-only** on the form — this is where every preset, and most public Queensland Government datasets, are hosted. It isn't editable through the UI. (If you need to point at a genuinely different CKAN portal, you'd need to adjust this in the underlying add-on configuration directly — this is an intentional simplification for the common case, not a hard technical limitation of the collector itself, which is written to work against any CKAN base URL.)

### Resource ID
The CKAN DataStore `resource_id` — a UUID — identifying the specific dataset resource to collect. Validated as a UUID format.

Auto-filled when you pick a preset. To find one yourself for a dataset not in the presets:

1. Go to the dataset's page on `data.qld.gov.au`.
2. Open the resource's **API** panel/link (often labelled "API" or shown as a snippet like `api/1/util/snippet/api_info.html?resource_id=...`).
3. Copy the UUID from the `resource_id` parameter.

Not every CKAN resource is DataStore-backed — some are FileStore-only downloads (plain CSV/XLSX with no queryable table behind them). If a `resource_id` doesn't work, check that the dataset's resource shows `"datastore_active": true` (visible via the portal's `package_search`/`package_show` API).

### Fields to ingest
A live multiselect. Once **Open Data Portal base URL** and **Resource ID** are both filled in, this list refreshes automatically by querying the portal for the resource's actual field list (no rows fetched — just field metadata).

- Each option's **label** shows the resulting Splunk field name after normalization (see [Field Naming and Normalization](Field-Naming-and-Normalization)), with the original source field name in parentheses.
- Each option's underlying **value** is the original, unmodified source field id — this is what actually gets sent to the API's `fields` parameter to request only those columns.
- **Leave empty to ingest every field.**
- Selecting a preset auto-fills this with that dataset's complete field list (you can edit it afterward).

### Sourcetype
The sourcetype assigned to ingested events. Follows Splunk's `vendor:product:datatype` naming convention. Default: `qldgov:opendata:record`. Auto-filled to `qldgov:opendata:<dataset>` when you pick a preset (see the table in [Popular Dataset Presets](Popular-Dataset-Presets)). Validated as lowercase alphanumeric/underscore segments separated by colons.

### Page size
Advanced. Number of records requested per API page (pagination uses `limit`/`offset`). Default **1000**, range 1–32000. The default is fine for virtually all datasets; you're unlikely to need to change it.

## Editing or cloning an input

The Inputs table supports **Edit**, **Delete**, and **Clone** actions. The "more info" expansion for each row shows Name, Interval, Index, Resource ID, Sourcetype, and Status.
