# Queensland Government Open Data Technical Add-on for Splunk

Welcome to the wiki for **`ta_qld_open_data`** — a Splunk Technical Add-on that collects datasets from the [Queensland Government Open Data Portal](https://www.data.qld.gov.au) (or any other [CKAN](https://ckan.org) portal exposing the DataStore Action API) and indexes them in Splunk as events.

Current version: **0.4.0**

## What this add-on does

- Polls any CKAN DataStore `resource_id` on a schedule and writes one Splunk event per record.
- Ships with **one-click presets** for eight popular Queensland Government datasets (hospitals, road crash statistics, schools, and more) that auto-fill the Resource ID, field selection, and sourcetype.
- Lets you pick exactly which fields to ingest via a **live multiselect** that queries the portal in real time.
- Normalizes source field names to Splunk-standard `lower_snake_case`.
- Requires no authentication — the target API is public and read-only.

## Wiki contents

| Page | What's in it |
|---|---|
| [Installation](Installation) | Getting the package installed on Splunk |
| [Configuration](Configuration) | Proxy and logging setup |
| [Creating an Input](Creating-an-Input) | Field-by-field guide to setting up a data collection input |
| [Popular Dataset Presets](Popular-Dataset-Presets) | Full detail on the 8 built-in dataset presets |
| [Field Naming and Normalization](Field-Naming-and-Normalization) | How source fields become Splunk field names |
| [Architecture](Architecture) | How the add-on works internally |
| [Data Model and Sourcetypes](Data-Model-and-Sourcetypes) | Sourcetypes, props.conf, example events |
| [Building From Source](Building-From-Source) | Build, package, and validate the add-on yourself |
| [Troubleshooting](Troubleshooting) | Common problems and how to diagnose them |
| [Changelog](Changelog) | Version history |

## Quick links

- [Splunk Base](https://splunkbase.splunk.com) *(not yet published)*
- [CKAN DataStore API reference](https://docs.ckan.org/en/latest/maintaining/datastore.html#api-reference)
- [Queensland Government Open Data Portal](https://www.data.qld.gov.au)

## Support

This is a community-built add-on, not an official Splunk or Queensland Government product. Please open an issue in the repository for bugs or feature requests.
