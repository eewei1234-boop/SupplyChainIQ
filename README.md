# SupplyChainIQ

**Semiconductor market intelligence · Supply chain risk screening**

An independent portfolio project by **Chong Ee Wei**, a Global Supply Chain Management graduate exploring the intersection of supply chain operations, analytics and digitalisation.

[GitHub profile](https://github.com/eewei1234-boop) · [Technical notes](TECHNICAL_NOTES.md) · [Data collection plan](COLLECTION_PLAN.md)

## The business problem

Financial disclosures provide useful signals about demand, inventory and profitability, but they are difficult to compare when companies use different fiscal calendars, currencies and reporting formats. SupplyChainIQ explores how an analyst can turn those disclosures into **traceable, explainable planning signals** rather than relying on unverified numbers.

## What the project does

| Component | Purpose |
| --- | --- |
| Financial dashboard | Compare revenue growth, margins and inventory ratios across companies and periods, with filters and source notes. |
| Evidence-preserving ingestion | Retain original SEC XBRL observations, source URLs, filing dates and evidence hashes. |
| Review and approval | Separate extracted, pending-review, approved and synthetic observations before comparison. |
| Risk screening | Flag configurable demand, inventory and margin changes, explain the reason and suggest planning follow-up. |
| Demo mode | Explore the full workflow with clearly labelled fictional data. |

The research scope covers **Infineon Technologies, onsemi and STMicroelectronics**. The review archive contains **201 extracted observations** (172 onsemi; 29 STMicroelectronics). These have been reconciled to cached extraction evidence, but have **not** been independently approved against the original filings. Infineon remains pending official-report verification.

## How it works

```mermaid
flowchart LR
    A[Public company disclosures] --> B[Extract and retain evidence]
    B --> C[Validate and review]
    C -->|Approved only| D[Compare financial indicators]
    D --> E[Explain risk signals]
    E --> F[Planning follow-up]
    G[Labelled synthetic dataset] --> H[Separate demonstration mode]
    H --> E
```

This is an analytical research prototype, not a production control tower or real-time forecasting system. Risk thresholds are deterministic, and signals do not establish an operational disruption or root cause. Missing data stays missing; figures are not automatically invented or promoted.

## Run locally

Python 3.12 was used for development. From this repository:

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements-dev.txt
python -m pytest -q
streamlit run app.py
```

Enable **Use synthetic demonstration data** in the sidebar to test the dashboard without downloading filings. A hosted deployment is not claimed here. The [technical notes](TECHNICAL_NOTES.md) explain public-data refresh, evidence review and optional Streamlit hosting.

## Technology and implementation

- Python · Pandas · Streamlit · Plotly
- SEC structured disclosures (XBRL) and evidence hashing
- Configurable rule-based risk engine
- Automated tests and GitHub Actions

| Path | Responsibility |
| --- | --- |
| [app.py](app.py) | Interactive dashboard |
| [supplychainiq/](supplychainiq/) | Data loading, validation, calculations and risk screening |
| [data/](data/) | Source evidence, review datasets and separately labelled demonstration data |
| [scripts/](scripts/) | Data refresh and review workflows |
| [tests/](tests/) | Automated validation and analytical tests |

## Current status

- Dashboard foundation, ingestion/review workflow and deterministic risk screening implemented.
- Original filing verification and approved comparisons remain work in progress.
- Demand forecasting, inventory simulations and automated narrative reporting are future research directions.

**Portfolio focus:** using analytical tools to make planning decisions more transparent, defensible and useful. The project uses public disclosure sources and synthetic demonstration data; it is not associated with any of the companies analyzed.

[Full implementation history, methodology and limitations →](TECHNICAL_NOTES.md)
