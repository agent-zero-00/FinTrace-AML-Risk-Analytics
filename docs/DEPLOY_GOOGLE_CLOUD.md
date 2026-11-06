# Google Cloud deployment

**Live demo:** [https://fintrace-823928733279.us-central1.run.app](https://fintrace-823928733279.us-central1.run.app)

FinTrace runs as a public Streamlit service on Google Cloud Run. The running container
generates its small synthetic demo and fits the actual local CPU models. The IBM benchmark
tab reads the committed aggregate reports. No laptop connection, model API key or database
is required. The separate aggregate-only `website/` dashboard is not served by this container.

## Deployed settings

| Setting | Value |
|---|---|
| Service / region | `fintrace` / `us-central1` |
| Container port | `8501`, matching the Dockerfile and Streamlit |
| Compute | 1 vCPU, 2 GiB RAM; CPU startup boost disabled |
| Scaling | Minimum 0, service maximum 1 |
| Request concurrency | 20 |
| Connections | Session affinity; 3,600-second request timeout |
| Billing configuration | Request-based CPU allocation |
| Runtime identity | Dedicated `fintrace-web` service account; no application-level cloud roles granted |
| Build identity | Default build account with `roles/run.builder`; broad Editor role removed |

The initial concurrency setting of 5 was too restrictive for parallel frontend requests
sharing capacity with persistent WebSocket connections. Cloud Run recorded three admission
errors for two JavaScript assets and the page-icon request. Concurrency was increased to 20
without increasing CPU, memory or the service maximum. Keep historical failures in the logs
and inspect newer revisions separately when verifying a correction.

## Reproduce the deployment

Use your own project with billing linked. Review the account's billing status and available
credit before provisioning. The original deployment used a non-billable Free Trial account;
it did not upgrade billing. Google Cloud trial credit is temporary, not permanent free hosting.

From the project root in Cloud Shell (Bash):

```bash
FINTRACE_PROJECT_ID="YOUR_PROJECT_ID"

gcloud services enable run.googleapis.com cloudbuild.googleapis.com artifactregistry.googleapis.com \
  --project="$FINTRACE_PROJECT_ID"

FINTRACE_BUILD_ACCOUNT="$(gcloud builds get-default-service-account \
  --project="$FINTRACE_PROJECT_ID" --region=us-central1)"

gcloud projects add-iam-policy-binding "$FINTRACE_PROJECT_ID" \
  --member="serviceAccount:$FINTRACE_BUILD_ACCOUNT" \
  --role=roles/run.builder --condition=None

gcloud iam service-accounts create fintrace-web \
  --display-name="FinTrace Cloud Run runtime" --project="$FINTRACE_PROJECT_ID"

gcloud run deploy fintrace --source=. --project="$FINTRACE_PROJECT_ID" \
  --region=us-central1 \
  --service-account="fintrace-web@$FINTRACE_PROJECT_ID.iam.gserviceaccount.com" \
  --port=8501 --cpu=1 --memory=2Gi --min=0 --max=1 --concurrency=20 \
  --timeout=3600 --session-affinity --cpu-throttling --no-cpu-boost \
  --set-env-vars=OMP_NUM_THREADS=1,OPENBLAS_NUM_THREADS=1,MKL_NUM_THREADS=1,NUMEXPR_NUM_THREADS=1 \
  --allow-unauthenticated
```

Create the build account/role and runtime identity only when needed. Inspect existing IAM
bindings before changing a project used by other workloads. In the dedicated original project,
the automatically assigned Editor role was removed after granting the narrower Builder role.
No service-account key file is needed.

Use reviewed source. Exclude credentials, `.env`, `.git`, raw transactions, models and operator
notes from uploads. The original upload was a checked archive of 54 reviewed source files;
its Dockerfile includes the MIT license, public theme and required benchmark aggregates.

## Costs and service behavior

- Builds, image storage, source storage, network traffic and active hosting can consume credit.
- Minimum instances 0 allows scale-to-zero; an open Streamlit WebSocket keeps an instance active.
- Scaling limits control capacity, not a guaranteed monetary spending cap. Monitor Cloud Billing.
- Close unused demo tabs. A cold visit can take longer because the container and demo initialize.
- Session affinity is best effort. A restart or connection timeout can reset UI selections.
- A non-billable trial stops when its credit or trial period ends. Upgrading billing permits charges.
- To stop hosting, delete this Cloud Run service through its console. Image/source storage can
  remain, so review the associated Artifact Registry repository and source bucket separately.

## Verification and troubleshooting

1. Check `/_stcore/health` and `/` return HTTP 200.
2. Open all six tabs. Confirm graphs render and no Streamlit exception appears.
3. Change capacity, select a different case, toggle outcomes, filter and restore segments.
4. Check chart export, narrow-screen bounds, reload/reconnection and independent browser sessions.
5. Inspect the deployed configuration and ERROR logs for the revision being tested.

```bash
gcloud run services describe fintrace --region=us-central1 \
  --project="$FINTRACE_PROJECT_ID" --format=export

gcloud logging read \
  'resource.type="cloud_run_revision" AND resource.labels.service_name="fintrace" AND severity>=ERROR' \
  --project="$FINTRACE_PROJECT_ID" --limit=10 \
  --format='table(timestamp,resource.labels.revision_name,httpRequest.status,httpRequest.requestUrl,textPayload)'
```

An HTTP 200 health probe alone does not validate model fitting or the interactive workflow.
An admission error with no available instance is different from an application exception:
inspect request paths, concurrency, active sessions and startup behavior before changing code.
Service Usage API 429 errors during API activation are a separate administrative quota issue.
Allow the quota window to reset before a bounded retry; do not continuously rerun provisioning.

The first image was built by Cloud Build `20c020de-3e2d-462c-b518-3c699148dc03` on
4 November 2026. Revision `fintrace-00002-jbd` applies the concurrency correction.

## Observed verification — 4 November 2026

- The root and `/_stcore/health` endpoints returned HTTP 200.
- All six actual hosted tabs and ten browser workflow checks passed, including real model
  metrics, case selection, outcome traces, segment filtering/clearing/restoration, PNG export,
  390px page bounds, reconnection and independent controls in two browser sessions.
- The final browser pass recorded no JavaScript, failed-request or HTTP error responses.
- The operator's ERROR-log query for revision `fintrace-00002-jbd` returned no entries.
- Native Chrome CSV saving was completed manually and the actual file parsed: 100 unique
  cases, finite descending risk scores, 42 positive labels and agreement with 42% displayed precision.
- The final unchanged application source passed 29 local tests and Ruff. The public aggregate
  guard passed; models, datasets, tests and original MIT attribution were unchanged by deployment.

The browser tests focus native controls before activation. An unfocused mouse action after
removing multiselect tags opened its dropdown in automation; keyboard and focused mouse clearing
both succeeded. No experimental UI replacement was shipped. Chrome CSV export uses a native
Save As picker, so waiting for an ordinary headless download event does not verify that operation.

The CSV check covered revealed labels; a separate labels-hidden CSV was not saved in this pass.
These are bounded demo checks, not a high-concurrency load test or a zero-defect guarantee.
Native Windows Docker execution and the full separately downloaded IBM benchmark were not rerun.

## Official references

- [Streamlit on Cloud Run](https://docs.cloud.google.com/run/docs/quickstarts/build-and-deploy/deploy-python-streamlit-service)
- [Source deployment and IAM](https://docs.cloud.google.com/run/docs/deploying-source-code)
- [WebSockets and active-instance billing](https://docs.cloud.google.com/run/docs/triggering/websockets)
- [Cloud Run pricing](https://cloud.google.com/run/pricing)
- [Google Cloud trial terms](https://docs.cloud.google.com/free/docs/free-cloud-features)

The original MIT attribution and separately governed IBM dataset terms remain unchanged.


## Public demo recheck — 5 November 2026

The anonymous live six-tab interface was exercised again without changing application/model code. The complete segment set showed 941 cases; selecting the high-frequency segment showed 324. Clearing all segments displayed an explicit selection warning, and restoring the full set restored 941. A capacity of 10 reviewed 10 cases with 8 positive labels (80.0% precision); a capacity of 250 reviewed 250 with 48 positives (19.2% precision,100.0% recall). Selecting another actual alert changed account/network evidence to ACC-00188, four transactions and four outgoing counterparties. Default capacity 100 and all segments were restored. A clean dependency installation passed 29 unmocked tests and Ruff.

These are synthetic-demo observations, not real-bank validation. The fresh browser download event did not complete during the repeat CSV attempt, so no fresh CSV-save success is claimed; the actual native CSV receipt from 4 November remains the dated export evidence. No deployment, model, dataset, MIT attribution or billing changes were needed for this recheck.
