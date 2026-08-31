# Building From Source

## Toolchain

```bash
python3 -m venv .venv
source .venv/bin/activate   # or use .venv/bin/<tool> directly
pip install --upgrade pip
pip install splunk-add-on-ucc-framework splunk-appinspect
```

## Project layout

```
ta_qld_open_data/
├── globalConfig.json          # UCC config: pages, inputs, field definitions, presets
├── additional_packaging.py    # Post-build hook — see Architecture wiki page
└── package/                   # UCC "source" directory (--source argument to ucc-gen build)
    ├── app.manifest
    ├── bin/
    │   ├── qld_open_data_common.py
    │   ├── qld_open_data_helper.py
    │   └── qld_open_data_fields_rh.py
    ├── default/
    │   └── props.conf
    ├── lib/
    │   └── requirements.txt
    └── static/                # App icons
```

## Build

```bash
ucc-gen build --source package --ta-version <version>
```

This generates the full add-on structure under `output/ta_qld_open_data/`, including `restmap.conf`, `inputs.conf`/`inputs.conf.spec`, `configuration.xml`, `inputs.xml`, `dashboard.xml`, `default.xml` (nav), and copies everything from `package/` into the output. It also runs the `additional_packaging.py` hook automatically at the end (see [Architecture](Architecture)).

**Always clear `__pycache__` before building** — stray compiled bytecode directories will fail the portability check below:

```bash
find package -name "__pycache__" -type d -exec rm -rf {} +
```

## Portability

`package/lib/requirements.txt` is deliberately pinned to pure-Python wheels:

```
splunktaucclib
splunk-sdk
solnlib>=7.0.0,<8
requests[socks]==2.32.3
chardet==5.2.0
```

- `solnlib` is capped below `8` because `solnlib>=8` pulls in gRPC/OpenTelemetry dependencies that require Python 3.10+, which would break compatibility with Splunk's Python 3.9 baseline.
- `chardet==5.2.0` is pinned as a pure-Python fallback so `requests` doesn't need `charset_normalizer`, which ships compiled `.so` binaries built for the build host's specific architecture/Python version and won't load on a different platform (e.g. building on Linux/x86_64 but deploying to Windows, or a different Python minor version).

`additional_packaging.py` automatically strips any `charset_normalizer` binaries and `__mypyc` compiled artifacts from the built output's `lib/` directory as part of its post-build hook, so this doesn't need to be done by hand — but it's worth verifying independently:

```bash
python verify_portability.py output/ta_qld_open_data --target-python 3.9
```

A clean result looks like:

```
OK: output/ta_qld_open_data is portable (no binaries, deps satisfy Python 3.9, no pycache).
```

## Package

```bash
ucc-gen package --path output/ta_qld_open_data
```

Produces `ta_qld_open_data-<version>.tar.gz` in the current directory.

## Validate

```bash
ucc-gen validate --addon-path output/ta_qld_open_data
```

or directly via the AppInspect CLI (what Splunk Cloud vetting actually runs):

```bash
splunk-appinspect inspect ta_qld_open_data-<version>.tar.gz --mode precert --included-tags cloud
```

Expect a summary like:

```
error:  0
failure:  0
future_failure:  0
warning: 13   (standard library-version informational warnings — splunktaucclib/solnlib)
```

The 13 warnings are informational notices about the bundled `splunktaucclib`/`solnlib` versions ("No action required") — not failures.

## `supportedPythonVersion` in `globalConfig.json`

```json
"supportedPythonVersion": ["3.9", "3.13"]
```

This makes UCC emit `python.required` in the generated `inputs.conf`/`restmap.conf`, which is what satisfies AppInspect's Python 3.13-readiness checks (`future_failure` category) rather than only declaring Python 3.9 support.

## Icons

App icons are generated (not hand-drawn artwork) via the builder tooling's icon script, producing `appIcon.png`/`appIcon_2x.png`/`appIconAlt.png`/`appIconAlt_2x.png` under `package/static/` — a simple monogram ("QO") on a solid background, matching Splunkbase's required icon dimensions (36×36 and 72×72).

## Local dev testing against a Splunk instance

Not covered by the build steps above — requires network access to an actual Splunk instance (management port 8089) and is outside the scope of this wiki page. See your own deployment tooling/scripts for installing and exercising the packaged `.tar.gz` against a dev Splunk instance.
