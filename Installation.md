# Installation

## Requirements

| | |
|---|---|
| Splunk platform | Enterprise or Cloud, 9.x or 10.x |
| Python | 3.9+ (Python 3.13-ready) |
| Network access | Outbound HTTPS from the Splunk instance running the input to the configured Open Data Portal base URL (default `https://www.data.qld.gov.au`) |
| Authentication | None — the target API is public and read-only |
| Splunk capabilities | Standard modular input / admin_external REST handler capabilities (no special roles required beyond normal add-on setup permissions) |

## Install from the packaged file

1. Download the packaged add-on: `ta_qld_open_data-<version>.tar.gz`.
2. In Splunk Web, go to **Apps → Manage Apps → Install app from file**.
3. Upload the `.tar.gz` package.
4. Restart Splunk if prompted.
5. The app opens directly to the **Inputs** page (this add-on sets `defaultView: inputs`, so you don't land on the Configuration tab by default).

## Install by extracting to `$SPLUNK_HOME`

```bash
tar -xzf ta_qld_open_data-<version>.tar.gz -C $SPLUNK_HOME/etc/apps/
$SPLUNK_HOME/bin/splunk restart
```

## Distributed deployments

The add-on supports standalone, distributed, and search head clustering deployments (declared in `app.manifest` under `supportedDeployments`). The modular input and the field-picker REST handler both run on the search head (or wherever the input is scheduled) — there are no indexer-side components beyond `props.conf` sourcetype definitions, which should be deployed to indexers as normal for correct field extraction.

## Verifying the install

After installing:

1. Navigate to the app. You should land on **Inputs**.
2. Go to **Configuration → Logging** and confirm the tab loads (this confirms the base UCC UI is working).
3. Create a test input using one of the [Popular Dataset Presets](Popular-Dataset-Presets) (e.g. Queensland Public Hospitals — it's a small dataset, ~200 records) and check `index=_internal source=*ta_qld_open_data*` for startup log lines after the interval elapses, or trigger it manually.

See [Troubleshooting](Troubleshooting) if anything doesn't come up as expected.
