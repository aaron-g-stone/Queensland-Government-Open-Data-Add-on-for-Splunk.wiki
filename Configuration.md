# Configuration

The add-on's **Configuration** page has two tabs. There is deliberately **no Account/credentials tab** — the target API (CKAN DataStore) is public and read-only, so no authentication configuration is needed.

## Proxy

**Configuration → Proxy**

Standard UCC proxy tab. Fields:

| Field | Description |
|---|---|
| Enable | Turn proxying on/off for all outbound API calls this add-on makes (both the modular input's data collection and the live field picker's lookups). |
| Proxy Type | `http`, `socks4`, or `socks5`. |
| Host / Port | Proxy server address. |
| Username / Password | Optional proxy authentication. |
| DNS resolution | Whether DNS resolution happens via the proxy (relevant for SOCKS5, exposed as `socks5h` internally when enabled). |

Leave this disabled if the Splunk instance has direct outbound HTTPS access to the Open Data Portal.

Proxy settings are read at runtime by both the modular input (`qld_open_data_helper.py`) and the field-picker REST handler (`qld_open_data_fields_rh.py`) via a shared helper in `qld_open_data_common.py`, so both respect the same configuration consistently.

## Logging

**Configuration → Logging**

Sets the add-on's log level (`DEBUG`, `INFO`, `WARN`, `ERROR`). Applies to both the modular input and the field-picker REST handler.

Logs land in:

```
index=_internal source=*ta_qld_open_data*
```

See [Troubleshooting](Troubleshooting) for how to use these logs to diagnose collection issues.

## What's *not* here

- **No account/credential tab.** The CKAN DataStore API requires no authentication for public resources.
- **No global default dataset settings.** Every setting (Resource ID, fields, sourcetype, interval, index) is configured per-input, not globally, since different inputs will typically point at different datasets. The one exception is the **Open Data Portal base URL**, which is fixed to `https://www.data.qld.gov.au` and shown read-only on the input form (see [Creating an Input](Creating-an-Input)) since that's where all the presets and most public datasets live.
