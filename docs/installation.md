# Installation and runtime prerequisites

## Supported Python environment

The repository pins `folium==0.20.0` and CI exercises synthetic map examples on Python 3.11 and 3.12. GeoJSON dictionaries are sufficient; GeoPandas is optional and not required by the current patterns.

Linux/macOS:

```bash
python3.11 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
python -m unittest discover -s tests -p "test_*.py" -v
python examples/05-coverage-aware-parcels/run.py --output-dir output/coverage
```

Windows PowerShell:

```powershell
py -3.11 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
python -m unittest discover -s tests -p "test_*.py" -v
python examples/05-coverage-aware-parcels/run.py --output-dir output/coverage
```

The tests render HTML from synthetic inputs; they do not prove browser behavior against live basemaps or production datasets. Remove only generated output after confirming its location.

**Status: pinned Folium dependency and Python 3.11/3.12 CI runtime documented; no fleet/browser validation is claimed.**


## CI runner safety boundary

The current `ci.yml` workflow triggers on `pull_request` and runs on `[self-hosted, Linux, X64, zqm-linux]`. It installs Python dependencies and executes repository tests on that runner. The estate's self-hosted runner isolation and public-PR trust boundary have not been independently verified. Do not dispatch this workflow or accept untrusted pull-request execution on the persistent runner until isolation, workspace cleanup, and network/credential boundaries are verified. This audit did not execute the workflow.
