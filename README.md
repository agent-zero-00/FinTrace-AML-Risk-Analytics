# FinTrace: AML Risk Analytics

**Explainable anti-money laundering research: turn transaction histories into a ranked investigation queue.**

[![CI](https://github.com/agent-zero-00/FinTrace-AML-Risk-Analytics/actions/workflows/ci.yml/badge.svg)](https://github.com/agent-zero-00/FinTrace-AML-Risk-Analytics/actions/workflows/ci.yml)
![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white)
![scikit-learn](https://img.shields.io/badge/ML-scikit--learn-F7931E)
![Streamlit](https://img.shields.io/badge/UI-Streamlit-FF4B4B)
[![License: MIT](https://img.shields.io/badge/License-MIT-F4C95D.svg)](LICENSE)

FinTrace is an unsupervised AML analytics application for exploring unusual account behavior.
It groups accounts with similar activity, scores deviations within those groups and prioritizes
account-days for an analyst with a limited review budget. The dashboard explains each selected
case and displays its surrounding transfer network.

The local application runs on Python and Streamlit. Its interactive views train and score a small,
labelled synthetic dataset, so a new installation works without private bank records or API keys.
A separate benchmark command supports the IBM AML HI-Small CSV. Published large-data reports are
retained as clearly identified upstream research evidence.

**[Open the live FinTrace dashboard](https://fintrace-823928733279.us-central1.run.app)** — hosted on Google Cloud Run.
The interactive views use generated synthetic demo data; the IBM tab shows saved upstream benchmark aggregates.
The live dashboard is public: visitors can explore all six tabs, change capacity and segment filters, inspect account networks and export the generated investigation queue without signing in or supplying API keys. It runs entirely on Cloud Run; the developer's laptop does not need to stay on.
An idle service scales to zero, so the first visit can take longer.
See [Google Cloud deployment](docs/DEPLOY_GOOGLE_CLOUD.md) for settings, costs and verification.

![Local FinTrace network investigation view using synthetic demo data](docs/assets/investigation.png)

## Contents

- [The problem](#the-problem)
- [What the project does](#what-the-project-does)
- [How it works](#how-it-works)
- [Models, data and stack](#models-data-and-stack)
- [Install and run](#install-and-run)
- [Use the dashboard](#use-the-dashboard)
- [Run the command-line workflow](#run-the-command-line-workflow)
- [Understand the results](#understand-the-results)
- [Experiment tracking and drift](#experiment-tracking-and-drift)
- [Tests and GitHub Actions](#tests-and-github-actions)
- [Repository structure](#repository-structure)
- [Security and data handling](#security-and-data-handling)
- [Known limitations](#known-limitations)
- [Troubleshooting](#troubleshooting)
- [Origin, contributing and licensing](#origin-contributing-and-licensing)

## The problem

An AML team may have thousands of unusual accounts but capacity to inspect only a small queue.
A transaction scored in isolation can also miss the context of related transfers, repeated
counterparties or a rapid movement of value across several accounts.

FinTrace makes that review process inspectable:

1. Aggregate transactions into account-day behavior, using both incoming and outgoing activity.
2. Find behavioral segments without training on laundering outcomes.
3. Rank deviations within those segments and add bounded transfer-pattern features.
4. Show how precision and recall change as the investigation budget changes.
5. Give analysts explanations and a network view for the selected case.

A high score means unusual activity relative to the fitted reference. It is not a calibrated
probability of money laundering or evidence that an account committed a crime.

## What the project does

| Capability | What you get |
|---|---|
| Validated transaction ingestion | Normalized IBM-style columns, parsed dates and numeric fields, required-field checks |
| Account-day feature engineering | Transaction velocity, values, counterparties, banks, currencies, flow imbalance and reciprocity |
| Graph-motif features | Rolling fan-in/fan-out, ordered three/four-account cycles and scatter-gather paths |
| Unsupervised risk ranking | MiniBatch K-Means segmentation and cluster-relative Isolation Forest scoring |
| Explainable review | Behavioral deviations, segment medians, denominators and the account's transfer neighborhood |
| Capacity planning | Precision@K, Recall@K, Lift@K, PR-AUC and positive-associated value selected |
| Controlled method comparison | Sampled K-Means versus HDBSCAN on matching training accounts and held-out cases |
| Experiment evidence | Input SHA-256, run ID, Git revision when available, versions, settings, runtime and saved reports |
| Drift review | Training-reference Population Stability Index (PSI) and feature missingness |
| Two presentation modes | A local six-tab Streamlit application and an aggregate-only static research dashboard |
| Developer tooling | Four CLI commands, pytest, Ruff, GitHub Actions and a Dockerfile |

## How it works

```mermaid
flowchart TD
    A[Transaction CSV or synthetic demo] --> B[Validate and normalize schema]
    B --> C[Build account-day and bounded graph features]
    C --> D[Split complete early dates from later dates]
    D --> E[Fit scaler, K-Means and Isolation Forests on early data]
    E --> F[Score later account-days]
    F --> G[Rank cases and explain deviations]
    G --> H[Analyst queue and network explorer]
    G --> I[Reveal labels for held-out evaluation]
    I --> J[Capacity metrics and experiment artifacts]
    E --> K[Training feature reference]
    K --> L[Compare later feature distributions with PSI]
```

The training boundary uses complete early dates closest to 70% of account-day volume.
Preprocessing, clustering and anomaly fitting use that early period. Laundering labels are
excluded from the model feature list and used afterward to evaluate later cases.

Skewed numeric features receive `log1p` transforms and robust scaling. The operational risk score is:

```text
risk = 100 × (0.82 × within-cluster anomaly percentile
            + 0.18 × distance-from-cluster-center percentile)
```

Small behavioral segments use a global Isolation Forest fallback. PCA provides a two-dimensional
behavior map; it is not the detector. Explanations report robust feature deviations, not SHAP
values or exact causal contributions.

Graph features count distinct counterparties over trailing 60-minute windows and identify ordered
cycles and scatter-gather patterns completed within three hours. Windows can cross midnight but
do not use transactions after a case day's end. These are structural heuristics, not a graph
neural network. See the [model card](docs/MODEL_CARD.md) for the detailed assumptions.

## Models, data and stack

| Item | Implementation |
|---|---|
| Language | Python 3.10+; local verification used Python 3.12, CI declares Python 3.11 |
| Data processing | pandas, NumPy and validated IBM-style transaction CSVs |
| Preprocessing | `log1p`, RobustScaler and strict temporal separation |
| Operational models | MiniBatch K-Means and Isolation Forest; PCA for visualization |
| Optional comparison | HDBSCAN, representative account sampling and a shared anomaly tie breaker |
| Interactive dashboard | Streamlit, Plotly and NetworkX |
| Static dashboard | HTML, CSS, JavaScript and reviewed aggregate JSON |
| Persistence | Local CSV/JSON reports, joblib model and per-run experiment directories |
| Monitoring | Training-reference PSI and missingness comparisons |
| Verification | pytest, Streamlit AppTest, Ruff and GitHub Actions |
| Packaging | setuptools, four CLI entry points and a Python Dockerfile |
| Research dataset | Synthetic IBM AML HI-Small; downloaded separately under its own licence |

The application does not need a database server. It writes local artifacts and reads committed
aggregate reports. The full IBM CSV and trained models are excluded from Git.

## Install and run

### Prerequisites

- Python 3.10 or newer; Python 3.12 is the locally verified Windows version.
- Git and a terminal. VS Code is optional.
- Internet for the initial dependency installation and any separate IBM dataset download.
- Optional Docker for the container path; the image was not executed in the local verification.

### 1. Clone and install

Windows PowerShell:

```powershell
git clone https://github.com/agent-zero-00/FinTrace-AML-Risk-Analytics.git
Set-Location FinTrace-AML-Risk-Analytics
py -3.12 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -e ".[dev,comparison]"
```

If the repository is private, clone with an account that has access. If the Windows `py` launcher
is unavailable, use `python -m venv .venv` after selecting a compatible Python installation.
For an extracted archive, open the folder containing `pyproject.toml` before installing.

On macOS/Linux, create and activate `.venv`, then run `python -m pip install -e ".[dev,comparison]"`.
On Windows the explicit `.venv` paths below work without changing script-execution policy.

### 2. Start the interactive application

```powershell
.\.venv\Scripts\python.exe -m streamlit run app.py --server.address=127.0.0.1 --server.port=8501
```

Open **http://127.0.0.1:8501/** and keep the terminal running. The first session generates the
small synthetic demo, fits the models and caches the resulting demo state. That cache avoids
retraining when you move a capacity slider or switch tabs. A screenshot is not used as a data source.

### 3. Optional static dashboard

```powershell
.\.venv\Scripts\python.exe scripts\verify_public_dashboard.py
.\.venv\Scripts\python.exe -m http.server 8080 --bind 127.0.0.1 --directory website
```

Open **http://127.0.0.1:8080/**. This mode reads only `website/data/public-results.json` and
companion assets. It displays previously measured aggregate evidence and does not train models
or expose account-level records. The [upstream hosted reference](https://lidonmiguel.github.io/signalgraph-aml/)
belongs to the original project. The live FinTrace link above serves the interactive Streamlit application.

![Static FinTrace dashboard displaying saved upstream aggregate results](docs/assets/public-dashboard.png)

### 4. Optional Docker path

```powershell
docker build -t fintrace-aml .
docker run --rm -p 127.0.0.1:8501:8501 fintrace-aml
```

The image includes the benchmark aggregates, public theme and MIT license required by the application.
This Dockerfile was built by Google Cloud Build and runs the hosted Cloud Run service.
Local Windows Docker execution remains outside the completed checks.

## Use the dashboard

| Tab | What it shows | How to check it |
|---|---|---|
| **IBM benchmark** | Fixed historical upstream dataset counts, capacity metrics and segment profiles | Follow the report and input-hash references; demo controls must not change these figures |
| **Behavior map** | PCA projection of later demo account-days with risk and a capacity threshold | Change capacity or segments and inspect the selected demo population |
| **Capacity planning** | Precision/recall curves and the metrics at the current review budget | Increase capacity and confirm the number of selected cases changes |
| **Investigation queue** | Ranked demo cases, segments, transferred value and behavioral explanations | Check the queue size and inspect why its top cases differ from segment medians |
| **Network explorer** | The selected alert's one-hop transfer graph and largest deviations | Select a different alert and inspect its account/date-specific neighborhood |
| **Methodology** | Temporal split, label exclusion, scoring and evaluation design | Compare the explanation with the source and model card |

The sidebar's **Daily investigation capacity** changes the number of demo cases reviewed; it does
not refit the model. **Behavioral segments** filters the demo population. An empty selection
shows guidance, and restoring a segment restores the application views.

**Reveal ground truth** displays synthetic outcomes for evaluation and network context. It does
not change model fitting or risk scores. All interactive views use demo data; a CLI run on your
own CSV does not automatically replace the dashboard's cached dataset.

Both dashboards use a consistent navy and indigo theme, with distinct warning and high-risk colors.

![Local FinTrace behavior map using synthetic demo data](docs/assets/overview.png)

## Run the command-line workflow

### Train, score and save a demo

```powershell
.\.venv\Scripts\fintrace-aml.exe --demo --alert-budget 100 --output-dir artifacts\demo
```

The pipeline saves `fintrace_model.joblib`, `scored_cases.csv`, `investigation_queue.csv`,
`metrics.json`, `experiment.json`, a training feature reference and drift reports.
Each run also retains its own experiment directory; current summary files can be overwritten by
a later run, so use distinct output directories when keeping separate experiments.

### Evaluate the full IBM HI-Small dataset

1. Obtain `HI-Small_Trans.csv` from the dataset source described in the [data card](docs/DATA_CARD.md).
2. Place it under `data/raw/`; it remains ignored by Git.
3. Run:

```powershell
.\.venv\Scripts\fintrace-benchmark.exe --input data\raw\HI-Small_Trans.csv --output-dir artifacts\ibm-hi-small --report-dir artifacts\ibm-hi-small\aggregate-reports --capacities 50 100 250 500 1000
```

The runner records the input checksum, environment, split, elapsed time and capacity metrics.
It rejects inputs below five million rows unless the explicit development-only
`--allow-small-input` flag is supplied. A small synthetic or filtered input is a plumbing check,
not a valid replacement for a full-data benchmark. Do not overwrite committed historical
evidence with an unreviewed experiment.

### Compare clustering methods

```powershell
.\.venv\Scripts\fintrace-compare-clusters.exe --demo --sample-cases 300 --min-cluster-sizes 30 60 --min-samples 5 --capacities 10 20 --output-dir artifacts\comparison-demo
```

For a full comparison, replace `--demo` with `--input data\raw\HI-Small_Trans.csv` and choose
the sample size and clustering settings before reviewing outcomes. The sampled K-Means and
HDBSCAN arms use the same early account sample and later evaluation cases. Noise and tied
percentiles are handled explicitly. This experiment does not replace the operational app model.
See [benchmark methodology](docs/benchmarks/README.md).

### Check feature drift on later cases

```powershell
.\.venv\Scripts\fintrace-drift.exe --reference artifacts\demo\feature_reference.json --cases artifacts\demo\investigation_queue.csv --output-dir artifacts\drift-demo
```

This reuses the demo's held-out cases as a workflow check. For monitoring, use a separately
collected later batch with the required feature columns. All case dates must be later than the
reference training end date. The command reads dates/features, not account IDs or outcomes.

## Understand the results

| Metric | Interpretation |
|---|---|
| Precision@K | Fraction of the top K reviewed cases with positive synthetic labels |
| Recall@K | Fraction of all positive held-out cases selected in the top K |
| Lift@K | Precision@K divided by held-out positive prevalence |
| PR-AUC | Average-precision ranking measure for the rare positive class |
| Positive-associated value | Value attached to selected positive-labelled account-days; not proven recovered funds |

Changing K changes the review cut-off, not the underlying model. High precision at a tiny budget
can coexist with low recall. Accuracy is not the main measure for this highly imbalanced task.

The following figures are **upstream synthetic research results**, not new achievements of this
renamed edition:

| Evidence | Scope | Selected result |
|---|---|---|
| [Historical pre-motif baseline](docs/benchmarks/ibm-hi-small/BENCHMARK_REPORT.md) | 5,078,345 transactions; 720,800 held-out account-days | Precision@100 20.0%; Recall@100 0.61%; Lift@100 43.94× |
| [Reviewed clustering comparison](docs/benchmarks/cluster-comparison/RESULTS.md) | Same full input and held-out population; methods have explicitly different training sizes where noted | Full operational K-Means: Precision@100 35%; PR-AUC 0.01887 |

The interactive IBM tab shows the historical baseline. The static research dashboard distinguishes
the later operational comparison from that baseline. These are different recorded experiments.
The full operational model's advantage cannot isolate the effect of clustering because its
training size and score differ from the sampled arms. The like-for-like sampled comparison did
not justify switching to HDBSCAN. No result establishes production AML effectiveness.

## Experiment tracking and drift

Local run records include input hash when a CSV is used, run ID, code revision when Git is
available, feature list, seed/settings, software versions, temporal boundaries, runtime and metrics.
Model and case outputs remain under ignored artifact directories.

The feature reference fixes training-only histogram bins. Later data is compared using PSI and
missing rates. PSI at or above 0.2 is a review heuristic, not a statistical proof of degraded
accuracy. Investigate changed distributions and separately evaluate outcomes before deciding
whether to retrain. No MLflow or remote tracking service is required by this implementation.

## Tests and GitHub Actions

```powershell
.\.venv\Scripts\python.exe -m pytest
.\.venv\Scripts\python.exe -m ruff check src tests app.py scripts
.\.venv\Scripts\python.exe scripts\verify_public_dashboard.py
```

Tests exercise normalization, deterministic demo generation, temporal separation, label exclusion,
graph motifs, risk bounds, clustering comparison, metrics, drift and Streamlit rendering.
They use generated synthetic transactions and actual fitted models; this project does not call
an LLM or substitute a model API response.

Local verification on 4 November 2026 passed **29 tests**, lint, all four installed CLI commands,
six live dashboard tabs, eight extra control checks and 15 static budget/viewport checks.
The test suite emitted existing NumPy timedelta deprecation warnings. These results establish
the measured local workflow; the full IBM CSV and Docker image were not rerun in that check.

`.github/workflows/ci.yml` installs development/comparison dependencies on Python 3.11, runs
Ruff, verifies the static artifact allowlist and executes pytest. Check this repository's actual
Actions run before citing hosted CI success. The Pages workflow is manual-only; a source push
does not deploy the dashboard.

Hosted verification on 4 November 2026 covered all six tabs, capacity/case/label/segment
controls, PNG export, reconnection and two independent browser sessions. A CSV saved through
Chrome's native Save As dialog contained 100 unique risk-ranked cases and 42 positive labels,
matching the displayed 42% precision. These checks validate the demo workflow, not real-world AML effectiveness.

## Repository structure

```text
FinTrace-AML-Risk-Analytics/
├── app.py                         # Six-tab interactive application
├── src/fintrace_aml/
│   ├── data.py                    # CSV normalization and demo generation
│   ├── features.py                # Account-day features and bounded graph motifs
│   ├── modeling.py                # Segmentation, scoring, PCA and explanations
│   ├── evaluation.py              # Top-K metrics and capacity curves
│   ├── profiling.py               # Segment descriptions and profiles
│   ├── experiments.py             # Per-run records and checksums
│   ├── monitoring.py              # Training-reference PSI and missingness
│   ├── benchmark.py               # Full-input benchmark guard and reports
│   ├── cluster_comparison.py      # Controlled K-Means/HDBSCAN experiment
│   └── pipeline.py                # Train/score/save CLI
├── tests/                         # Component, leakage and application checks
├── scripts/verify_public_dashboard.py
├── website/                       # Five aggregate-only static assets
├── docs/                          # Data/model cards and upstream research evidence
├── data/raw/                      # Ignored downloaded CSVs
├── artifacts/                     # Ignored models, reports and case-level outputs
├── .github/workflows/             # Quality CI and manual Pages deployment
├── Dockerfile
├── pyproject.toml
└── LICENSE
```

## Security and data handling

- Keep raw transactions, account-level artifacts, model files and private configuration out of Git.
- The static publication guard permits exactly five small website assets, rejects symlinks and
  case-level JSON fields, and compares aggregates with their committed evidence sources.
- The native app runs locally. Public access controls and production banking-data governance
  are separate work; the local verification does not establish a public service's security.
- Synthetic outcomes are evaluation labels, not legal findings or confirmed customer identities.
- The MIT code licence does not grant rights to redistribute the separate IBM dataset.

## Known limitations

- Synthetic demo patterns and engineered features share design assumptions; demo quality is not
  independent evidence of real-world detection performance.
- Local graph motifs are not GraphSAGE/GAT or a complete ring-discovery model.
- Risk scores are relative rankings, not calibrated fraud probabilities.
- Benchmark evidence comes from a limited synthetic period, not long-term operational data.
- Currency amounts are not converted into a common exchange-rate basis.
- The dashboard uses its own cached demo; loading arbitrary CSVs into the UI is not implemented.
- The hosted demo uses bounded Cloud Run capacity and a time-limited trial. It is not a banking production service.
- Local Windows Docker execution remains unverified; the container runs on Cloud Run.

## Troubleshooting

| Symptom | What to check |
|---|---|
| `ModuleNotFoundError: fintrace_aml` | Use the intended virtual environment and install the project from the folder containing `pyproject.toml` |
| A CLI command is not found | Use the explicit `.venv\Scripts\<command>.exe` path, or activate the environment after installation |
| Python launcher not found | Install/select compatible Python, then use `python -m venv .venv` |
| Port 8501 is busy | Choose another `--server.port`; do not stop an unrelated process |
| App needs a few seconds initially | The first session computes features and fits real demo models |
| No views after changing segments | Select at least one behavioral segment |
| Benchmark rejects a small CSV | Supply the full input, or deliberately use `--allow-small-input` for a labelled development check |
| Drift command rejects dates/features | Use the matching training reference and later cases with the exact required feature columns |
| An aggregate edit fails verification | Reconcile it with the source reports; do not weaken the guard to publish unsupported metrics |

## Origin, contributing and licensing

This edition is adapted from [Miguel Lidon's original MIT-licensed project](https://github.com/lidonmiguel/signalgraph-aml).
The original copyright is retained in [LICENSE](LICENSE). The local rename, packaging and
verification do not establish original authorship of the upstream algorithms, dashboard or
large-data experiments. Describe independent contributions accurately when presenting the project.

Contributions should include a reproduced issue, a focused change and the relevant checks.
Keep benchmark results tied to input hashes, code/settings and explicit dataset provenance.
Do not replace observed results with desired metrics.

Code is available under MIT. The separately downloaded IBM AML dataset is governed by its own
CDLA-Sharing-1.0 terms; see [DATA_CARD.md](docs/DATA_CARD.md).
