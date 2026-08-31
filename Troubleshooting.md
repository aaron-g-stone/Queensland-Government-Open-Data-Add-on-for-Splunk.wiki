# Troubleshooting

## Where to look

```
index=_internal source=*ta_qld_open_data*
```

This covers both the modular input's collection logs and the field-picker REST handler's logs. Set **Configuration → Logging** to `DEBUG` for more detail while diagnosing an issue, then set it back afterward.

---

## "Fields to ingest" dropdown stays empty

1. Confirm **Resource ID** is a filled-in, valid-looking UUID — the picker only fires once both **Open Data Portal base URL** and **Resource ID** have values.
2. Check that the resource is actually DataStore-backed, not a FileStore-only file upload. Query the portal directly:

    ```
    https://www.data.qld.gov.au/api/3/action/datastore_search?resource_id=<id>&limit=0
    ```

    If this returns `"success": false` or an error, the resource isn't queryable via DataStore — pick a different resource, or use one of the built-in [presets](Popular-Dataset-Presets), which are all verified DataStore-backed.
3. Check the internal log for a warning from the field picker:

    ```
    index=_internal source=*ta_qld_open_data* "field picker: could not fetch fields"
    ```

    This logs the specific base_url/resource_id and exception if the API call itself failed (network error, proxy misconfiguration, non-DataStore resource, etc.).
4. If there's no warning at all in the logs, the REST handler may not be receiving the query parameters — this was a real historical bug (see [Changelog](Changelog) v0.3.0) fixed by explicitly declaring supported args in the handler's `setup()`. If you're running a version older than 0.3.0, upgrade.

## "Popular dataset" selection doesn't fill in Resource ID / Fields / Sourcetype

This was a real bug in early versions (see [Changelog](Changelog) v0.2.1) caused by using the wrong JSON key (`options.items` instead of `options.autoCompleteFields`) for the dropdown's static option list. If you're on 0.2.1 or later this is fixed. If it recurs:

- Hard-refresh the browser tab (Ctrl/Cmd+Shift+R) — the Inputs page is a React app and can occasionally cache an older bundle after an in-place upgrade.
- Confirm you're actually on the version you think you are: **Apps → Manage Apps**, check the version number next to the add-on.

## App doesn't open to the Inputs page

Confirm `defaultView: inputs` is present in the installed `globalConfig.json` and that `default/data/ui/nav/default.xml` has `<view name="inputs" default="true"/>`. If you've hand-modified the app post-install, this could have been overwritten.

## No events showing up after creating an input

1. Check the input isn't disabled (Inputs table → Status column).
2. Check the interval hasn't simply not elapsed yet — the default is daily (86400s). To test faster, temporarily lower the interval, save, and wait.
3. Check `index=_internal source=*ta_qld_open_data*` for a `modular_input_start`/`modular_input_end` pair and an event count. If you see `modular_input_start` but no `modular_input_end`, an exception was likely raised mid-run — look for the exception log line just before.
4. Check the KV Store checkpoint for the input's last recorded run:

    ```
    | inputlookup kvstore://ta_qld_open_data_checkpoints
    ```
    
    (exact lookup syntax depends on your Splunk version's KV Store search support) — this shows `last_run_epoch` and `record_count` for the last successful poll.
5. Confirm the index you configured actually exists and the role running the input has write access to it.

## Getting rate-limited or timing out against the portal

The client automatically retries on `429` (honoring `Retry-After` if present) and `5xx` responses with exponential backoff (capped at 60s, up to 5 attempts), and on network timeouts. If you're still seeing persistent failures:

- Check whether a proxy is required for outbound access from your Splunk instance and whether **Configuration → Proxy** is configured correctly.
- Very large datasets (Road Crash Locations) can take a while to fully paginate — this is expected, not necessarily an error. Check whether the run eventually completes (`modular_input_end` in the logs) rather than assuming failure from slowness alone.

## AppInspect / packaging issues (for anyone building from source)

See [Building From Source](Building-From-Source) — in particular, the portability check (`verify_portability.py`) must pass before packaging, and `additional_packaging.py` must run successfully as part of `ucc-gen build` for the field picker's REST endpoint to be registered at all.
