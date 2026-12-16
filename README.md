# Hawaii Zoning Reform Impact Model

A state-level simulator that estimates how pro-housing zoning reforms (ADUs, missing middle / gentle density, transit-oriented density, parking reduction, and development fee reduction) would change Hawaii's housing production over a five-year horizon relative to a current-law baseline, aggregated from parcel-level analysis up to the county and state level.

## What this tool does

Models a baseline scenario (current regulatory and economic environment, no policy changes) plus all five benchmark policy scenarios defined in the Challenge Handbook — exceeding the three-scenario minimum — for the State of Hawaii. Parcel-level eligibility and yield are computed per-parcel across all four of Hawaii's counties (Hawai'i, Honolulu, Kaua'i, Maui), then rolled up to county and statewide aggregates — parcel-level output is available only as drill-down detail, never the headline figure, per the Challenge's "what to avoid" guidance on parcel-level precision.

Benchmark scenarios addressed: Accessory Dwelling Unit (ADU) legalization, Missing Middle / gentle density upzoning, Transit-Oriented Density, Parking Requirement Reduction, and Development Fee Reduction. Each scenario's eligibility rules, data sources, and known limitations are documented per-county in [docs/MODEL_AND_ASSUMPTIONS.md](docs/MODEL_AND_ASSUMPTIONS.md), and the resulting county-by-county ranking and drivers are in [docs/POLICY_SCENARIO_COMPARISON.md](docs/POLICY_SCENARIO_COMPARISON.md).

## Command contract

| Step  | Command                     | Notes |
| ----- | --------------------------- | ----- |
| Setup | `pip install -r requirements.txt` | Installs Python dependencies (pandas, geopandas, pytest) |
| Run   | `python scripts/fetch_data.py && python scripts/build_model.py --county <county>` | Pulls source data from Hawaii's statewide GIS services and prints that county's scenario results to stdout (baseline + all five benchmark scenarios). To rebuild the interactive tool itself, see "Interactive tool" below. |
| Test  | `pytest tests/` | Runs automated tests covering core eligibility and yield logic |

Most data sources are public/public-domain statewide services needing no key. One exception: `fetch_data.py --layer acs_commute_density --county <county>` pulls Census ACS commute-mode, density, and median-home-value data (used by the Parking Requirement Reduction and Development Fee Reduction scenarios) and requires a free Census API key (https://api.census.gov/data/key_signup.html) set as `CENSUS_API_KEY` in `.env` (gitignored — copy `.env.example`).

## Interactive tool

`index.html` at the repo root is the Challenge's required interactive tool — a statewide dashboard (Leaflet map + scenario/feasibility toggles) covering all four counties, with its data embedded inline so it works standalone. It's a static snapshot generated from `build_model.py`'s live output, not a live pipeline: after any model change, regenerate it with:

```
python scripts/build_dashboard_data.py   # re-runs the model, writes data/sample/dashboard.geojson
python scripts/embed_dashboard_data.py   # re-embeds that file into index.html
```

## Data

All data is fetched at build time from authoritative sources — nothing is committed to this repository. Source: the State of Hawaii's statewide GIS program (`geodata.hawaii.gov` / `geoportal.hawaii.gov`), which serves parcels, county zoning, and the statewide State Land Use Districts layer from a single service covering all four counties. `scripts/fetch_data.py` retrieves this data programmatically on each run. Full provenance, license notes, and cleaning steps are in [docs/DATA_PROVENANCE.md](docs/DATA_PROVENANCE.md).

## Documentation

- [Model & Assumptions Overview](docs/MODEL_AND_ASSUMPTIONS.md) — how the tool works and what it assumes
- [Policy Scenario Comparison](docs/POLICY_SCENARIO_COMPARISON.md) — scenario ranking and drivers
- [Data Provenance](docs/DATA_PROVENANCE.md) — sources, licenses, and cleaning steps
- [Disclosures](docs/DISCLOSURES.md) — AI tools, pretrained models, and external services
- [Existing Conditions](docs/EXISTING_CONDITIONS.md) — the dashboard's non-scenario baseline tab (housing shortage, cost burden, and market context by county)
- [Presentation Guide](docs/PRESENTATION_GUIDE.md) — slide deck and demo video guidance
- [Repo Setup Guide](docs/REPO_SETUP_GUIDE.md) — enabling secret scanning, CodeQL, Dependabot, and SBOM export
- [Challenge Spec](docs/CHALLENGE_SPEC.md) — the Challenge's own requirements, for internal reference

## Submission package

Per the Challenge's Official Rules, Submissions are entered through the Challenge Platform using a team-specific submission link (not this repository). This repo is the **Source Code** component only. Separately submitted through that link:
- **Slide deck** — exported as a PDF (≤ 30 slides), not committed here
- **Demo video** — hosted somewhere viewable without an account (e.g. an unlisted YouTube link) and submitted as a link, not an uploaded file
- **Model & Assumptions Overview**, **Policy Scenario Comparison**, and **Disclosures** — the `docs/` files above double as these deliverables; check the Challenge Platform's submission form for whether it wants them as separate file uploads or accepts the GitHub links directly

## License

This project is licensed under the **Apache License 2.0** (see [LICENSE](LICENSE)), the challenge's recommended default because its express patent grant is the safest choice for tools that may later be adopted or integrated downstream.

The challenge also permits **MIT**, **BSD 3-Clause**, and **BSD 2-Clause**. If you choose one of these instead, replace the LICENSE file with the full text of your chosen license and update this section. Copyleft licenses (GPL, AGPL, LGPL, MPL, EUPL) and public-domain dedications (CC0, the Unlicense) are **not** permitted for submission code. Your dependencies must also be permissively licensed — see docs/DISCLOSURES.md.

## Team

Alex Hoffman, AICP, CNU-A 
