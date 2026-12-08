# Energy Truth

Energy Truth is a carbon-data audit workbench for Indian companies. It compares reported greenhouse-gas emissions with estimates built from public facility and ownership data, then shows the sources, assumptions, and coverage behind each result.

The bundled FY2024–25 snapshot contains **26 company scorecards**, **728 asset records**, and **eight companies with page-cited Scope 1 disclosures**.

## Demo walkthrough

1. Select **Try the demo**, then open **NTPC**. Follow the Scope 1 numbers from the annual filing to the ownership-weighted facility estimate.
2. Select **Run audit** and review the entity match flagged by the audit workflow. Open a citation in the evidence drawer and download the audit PDF.
3. Switch to **Tata Steel** to see how limited facility coverage affects the verdict.

| Company and boundary | Reported Scope 1 | Estimated Scope 1 | Matched in-boundary operating emitters | Verdict |
| --- | ---: | ---: | ---: | --- |
| NTPC, standalone | 327.0 MtCO₂e | 361.1 MtCO₂e | 97.5% | Watch |
| Tata Steel, consolidated | 78.0 MtCO₂e | 30.8 MtCO₂e | 72.7% | Inconclusive due to low coverage |

## Run locally

Use **Python 3.12** and **Node.js 24**. The application reads from [the bundled snapshot](data/curated/manifest.json). The local demo uses precomputed forecasts and can generate its audit narrative from templates. Map tiles and live satellite previews require internet access.

### Windows (PowerShell)

Run these from the repository root to install the runtime and test dependencies.

```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r apps/api/requirements.txt "uvicorn[standard]" pytest pdfplumber pypdf
npm.cmd ci
```

Start the API in the first terminal.

```powershell
$env:PYTHONPATH = "packages/core;packages/connectors;packages/fusion;packages/chronos;packages/agents;."
$env:LLM_PROVIDERS = "none"
$env:BEDROCK_ENABLED = "false"
.\.venv\Scripts\python.exe -X utf8 -m uvicorn apps.api.app:app --host 127.0.0.1 --port 8000
```

Start the frontend in a second terminal from the repository root.

```powershell
npm.cmd run dev
```

Open [the app](http://127.0.0.1:5173/) or [the interactive API docs](http://127.0.0.1:8000/docs).

### macOS and Linux

```bash
make install
LLM_PROVIDERS=none BEDROCK_ENABLED=false make dev
```

The Makefile installs the full development toolchain, including Chronos. Use `make pipeline` to rebuild the snapshot and `make backtest` to rerun the recorded forecasting experiment.

## Architecture

```mermaid
flowchart LR
    Sources["BRSR filings, Climate TRACE, GEM and grid data"]
    Ingestion["Source cache, extraction and entity matching"]
    Calculation["Fiscal-year alignment, estimates and uncertainty"]
    Snapshot[("Curated tables and evidence records")]
    API["FastAPI and LangGraph"]
    Web["React analyst workspace"]
    PDF["Cited audit PDF"]

    Sources --> Ingestion --> Calculation --> Snapshot --> API
    Web <-->|HTTP and WebSocket| API
    API --> PDF
```

- **Data pipeline** extracts reported emissions and electricity figures from Business Responsibility and Sustainability Reporting (BRSR) filings, matches Climate TRACE facilities to the Global Energy Monitor ownership graph, and aligns inventory data to the disclosure period and boundary.
- **Audit workflow** uses LangGraph to stream each step, pauses for human review on low-confidence entity matches, and attaches evidence references to the narrative and PDF.
- **Analyst workspace** uses React, TypeScript, MapLibre, and deck.gl for facility maps, company comparison, evidence inspection, and electricity scenarios.
- **Forecasting** uses Chronos-2. The [recorded backtest](energy_truth_eval/chronos_backtest_posoco_result.json) covers 24 rolling origins of all-India coal generation. Weighted quantile loss was **0.029** with covariates and **0.051** for the seasonal-naive baseline.

| Path | Contents |
| --- | --- |
| [`apps/web/`](apps/web/) | React frontend and Playwright tests |
| [`apps/api/`](apps/api/) | FastAPI routes, WebSocket endpoint, and Lambda handlers |
| [`packages/`](packages/) | Ingestion, estimates, forecasts, audit workflow, and shared storage |
| [`data/`](data/) | Curated snapshot, recorded fixtures, and source cache |
| [`infra/`](infra/) | AWS CDK application and stack definitions |

## Tests

With the dependencies installed, run the following in PowerShell from the repository root. Keep both local servers running for Playwright.

```powershell
.\.venv\Scripts\python.exe -X utf8 -m pytest -q
npm.cmd run typecheck
npm.cmd run build
npm.cmd exec -w apps/web -- playwright install chromium
npm.cmd exec -w apps/web -- playwright test
```

The Python suite covers extraction, entity matching, emissions calculations, the audit workflow, and PDF generation. Playwright covers the NTPC audit, Tata Steel’s coverage verdict, and the guided demo. Set `ET_LIVE=1` to enable connector smoke tests against external services.

## AWS deployment

The [CDK application](infra/bin/app.ts) defines API Gateway and Lambda for HTTP and WebSocket access, S3 for evidence and reports, DynamoDB for published data, and EventBridge and SNS for alerts. [Amplify](amplify.yml) builds the React workspace. An optional EC2 service supports the full ingestion worker and local model inference.

For a cloud environment, start with [`.env.example`](.env.example), the [AWS setup notes](AGENTS.md#step-1--manual-aws-work-human-only), and the [deployment targets](Makefile). Build the Lambda bundle with `make lambda-bundle` before synthesizing the CDK application. Keep write operations and AI invocation behind server-side authorization before exposing a deployment to the public.

## Data and interpretation

Evidence records carry source URLs, retrieval dates, and payload hashes. Filing evidence also includes the page and extracted text. See [data attribution and methodology](docs/DATA_ATTRIBUTION.md) for sources and terms.

The audit surfaces differences for review. Coverage and reporting boundaries affect the comparison, and low coverage can make a result inconclusive. The Scope 2 recalculation reuses disclosed electricity consumption and applies a versioned grid factor. Satellite imagery provides facility context.
