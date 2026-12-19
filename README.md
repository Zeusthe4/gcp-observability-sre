# GCP Observability and SRE (Cloud Monitoring)

![Google Cloud](https://img.shields.io/badge/Google%20Cloud-Cloud%20Monitoring-4285F4?logo=googlecloud&logoColor=white)
![Cloud Run](https://img.shields.io/badge/Cloud%20Run-Serverless-4285F4?logo=googlecloud&logoColor=white)
![SRE](https://img.shields.io/badge/SRE-SLOs%20%26%20Alerting-green)

Monitoring-as-code for a Cloud Run service on Google Cloud: an availability **SLO** with an error budget, three **alert policies** (5xx rate, p95 latency, SLO burn rate), a custom **dashboard**, a **runbook**, and a traffic generator that causes real incidents on demand so the alerting can be proven rather than assumed.

This project deploys into the `dev-workload` project created by my [gcp-landing-zone-terraform](https://github.com/<your-username>/gcp-landing-zone-terraform) repository and reuses the dedicated service account pattern from my [gcp-cicd-pipeline](https://github.com/<your-username>/gcp-cicd-pipeline) repository, but it is fully standalone and deploys its own sample service.

---

## What this deploys

| Resource | Purpose |
|---|---|
| Cloud Run service (`hello-app`) | Sample service with `/`, `/error` (returns 500), and `/slow` (2 second delay) endpoints |
| Artifact Registry repository (`apps`) | Stores the container image |
| Service accounts `cicd-builder` and `cr-runtime` | Least-privilege identities for building and running |
| Monitoring service and SLO | 99.5% of requests succeed over a rolling 28 days |
| Alert policy: elevated 5xx rate | Detects server errors |
| Alert policy: high p95 latency | Detects slow responses |
| Alert policy: fast SLO burn | Detects rapid error budget consumption |
| Email notification channel | Delivers alerts |
| Dashboard (`hello-app SRE overview`) | Request rate by response class, p95 latency, instance count |

## Architecture

```
Traffic script ──> Cloud Run (hello-app) ──> Cloud Monitoring metrics
                        │                          │
                        │                          ├──> Dashboard
                        └──> Cloud Logging         ├──> SLO and error budget
                                                   └──> Alert policies ──> Email
```

## Design decisions

- **Request-based availability SLO.** Good requests are 2xx responses and total requests are all responses. A request-based SLI fits a request/response service better than a window-based one and uses metrics Cloud Run already emits at no charge.
- **99.5% over a rolling 28 days.** This allows an error budget of 0.5% of requests, enough to absorb deployments and small incidents without being so loose that it is meaningless. A rolling window avoids the reset cliff of a calendar month.
- **Burn-rate alerting.** The burn-rate policy fires when the budget is consumed 10 times faster than sustainable over one hour, which would exhaust the 28-day budget in about 2.8 days. This pages on budget risk rather than on every error.
- **Symptom-based alerts.** The alerts measure what users experience (errors and latency), not internal causes such as CPU, which reduces noisy pages.
- **Alert documentation links to a runbook.** Every policy carries a short description pointing at `docs/runbook.md` so the responder knows the first steps.
- **Auto-close on alerts.** Incidents close after 30 minutes of recovery, which prevents stale open incidents.
- **Built-in metrics only.** Cloud Run metrics, dashboards, SLOs, and alert policies on Google Cloud metrics are not billed, so this costs essentially nothing.
- **Private service.** The service is deployed with `--no-allow-unauthenticated`, and traffic is sent with an identity token.
- **Dedicated service accounts.** The builder can build, push, and deploy, and can act as only the runtime account. The runtime account has no roles.
- **Incidents on demand.** `/error` and `/slow` let the alerting be tested end to end instead of trusting configuration.

## Repository structure

```
.
├── README.md
├── cloudbuild.yaml                 # Build and deploy definition
├── .gitignore
├── app/
│   ├── main.py
│   ├── requirements.txt
│   └── Dockerfile
├── monitoring/
│   ├── slo-availability.json
│   ├── alert-5xx.json
│   ├── alert-latency.json
│   ├── alert-slo-burn.json
│   └── dashboard.json
├── scripts/
│   └── generate-traffic.sh
└── docs/
    ├── runbook.md
    └── images/                     # Screenshots
```

## Key configuration files

### Sample service: `app/main.py`

```python
import os
import time
from flask import Flask

app = Flask(__name__)

@app.route("/")
def hello():
    return f"Hello from Cloud Run! Revision: {os.environ.get('K_REVISION', 'local')}\n"

@app.route("/error")
def error():
    # Simulates a server-side failure so alerts can be tested
    return "Simulated failure\n", 500

@app.route("/slow")
def slow():
    # Simulates a latency problem
    time.sleep(2)
    return "Slow response\n"

if __name__ == "__main__":
    app.run(host="0.0.0.0", port=int(os.environ.get("PORT", 8080)))
```

### SLO: `monitoring/slo-availability.json`

```json
{
  "displayName": "99.5% of requests succeed (28 days)",
  "goal": 0.995,
  "rollingPeriod": "2419200s",
  "serviceLevelIndicator": {
    "requestBased": {
      "goodTotalRatio": {
        "goodServiceFilter": "metric.type=\"run.googleapis.com/request_count\" resource.type=\"cloud_run_revision\" resource.label.\"service_name\"=\"hello-app\" metric.label.\"response_code_class\"=\"2xx\"",
        "totalServiceFilter": "metric.type=\"run.googleapis.com/request_count\" resource.type=\"cloud_run_revision\" resource.label.\"service_name\"=\"hello-app\""
      }
    }
  }
}
```

### Alert: elevated 5xx rate: `monitoring/alert-5xx.json`

```json
{
  "displayName": "hello-app: elevated 5xx rate",
  "combiner": "OR",
  "conditions": [{
    "displayName": "5xx responses above 0.05/s for 1 minute",
    "conditionThreshold": {
      "filter": "metric.type=\"run.googleapis.com/request_count\" AND resource.type=\"cloud_run_revision\" AND resource.label.\"service_name\"=\"hello-app\" AND metric.label.\"response_code_class\"=\"5xx\"",
      "aggregations": [{
        "alignmentPeriod": "60s",
        "perSeriesAligner": "ALIGN_RATE",
        "crossSeriesReducer": "REDUCE_SUM"
      }],
      "comparison": "COMPARISON_GT",
      "thresholdValue": 0.05,
      "duration": "60s",
      "trigger": { "count": 1 }
    }
  }],
  "alertStrategy": { "autoClose": "1800s" },
  "notificationChannels": ["__CHANNEL__"],
  "documentation": {
    "mimeType": "text/markdown",
    "content": "Server errors on hello-app are elevated. Follow the 5xx section of docs/runbook.md."
  }
}
```

The placeholders `__CHANNEL__` and `__PROJECT_ID__` are replaced at deploy time by a small `render` shell function, so no environment-specific values are committed.

### The other monitoring files

| File | What it does |
|---|---|
| `monitoring/alert-latency.json` | Fires when p95 request latency stays above 1500 ms for 2 minutes |
| `monitoring/alert-slo-burn.json` | Fires when the SLO error budget burns at more than 10 times the sustainable rate over 1 hour |
| `monitoring/dashboard.json` | Three panels: requests per second by response class, p95 latency, and container instance count |
| `docs/runbook.md` | Response steps for each alert, including how to find the failing revision and roll back |

### Traffic generator: `scripts/generate-traffic.sh`

```bash
#!/usr/bin/env bash
# Usage: ./generate-traffic.sh <ok|error|slow> [count] [delay_seconds]
set -euo pipefail

MODE="${1:-ok}"
COUNT="${2:-60}"
DELAY="${3:-0.5}"
SERVICE="${SERVICE:-hello-app}"
REGION="${REGION:-us-east1}"

URL=$(gcloud run services describe "$SERVICE" --region="$REGION" --format="value(status.url)")
TOKEN=$(gcloud auth print-identity-token)

case "$MODE" in
  ok)    P="/" ;;
  error) P="/error" ;;
  slow)  P="/slow" ;;
  *)     echo "Mode must be ok, error, or slow"; exit 1 ;;
esac

echo "Sending $COUNT '$MODE' requests to $URL$P"
for i in $(seq 1 "$COUNT"); do
  curl -s -o /dev/null -w "%{http_code} %{time_total}s\n" \
    -H "Authorization: Bearer $TOKEN" "$URL$P"
  sleep "$DELAY"
done
```

## Prerequisites

- A Google Cloud project to deploy into (this one uses `dev-workload`)
- Cloud Shell access
- Permission to create service accounts, grant IAM roles, and manage Cloud Monitoring in the project

## Step-by-step deployment

### Step 1: Set and save variables

Cloud Shell sessions reset, so variables are saved to a file that can be restored with one command. Names are case-sensitive.

```bash
export REGION="us-east1"
export REPO="apps"
export SERVICE="hello-app"
export ME=$(gcloud config get-value account)
export ALERT_EMAIL="<your email for alerts>"
export DEV_PROJECT=$(gcloud projects list --filter="name:dev-workload" --format="value(projectId)")
gcloud config set project $DEV_PROJECT

export BUILDER_SA="cicd-builder@${DEV_PROJECT}.iam.gserviceaccount.com"
export RUNTIME_SA="cr-runtime@${DEV_PROJECT}.iam.gserviceaccount.com"
export SRC_BUCKET="${DEV_PROJECT}-build-src"

cat > ~/obs-vars.sh << EOF
export REGION="$REGION"
export REPO="$REPO"
export SERVICE="$SERVICE"
export ME="$ME"
export ALERT_EMAIL="$ALERT_EMAIL"
export DEV_PROJECT="$DEV_PROJECT"
export BUILDER_SA="$BUILDER_SA"
export RUNTIME_SA="$RUNTIME_SA"
export SRC_BUCKET="$SRC_BUCKET"
gcloud config set project $DEV_PROJECT >/dev/null 2>&1
EOF
```

If a variable ever prints blank, run `source ~/obs-vars.sh`. This file is excluded from the repository.

### Step 2: Enable the APIs

```bash
gcloud services enable run.googleapis.com cloudbuild.googleapis.com \
  artifactregistry.googleapis.com iam.googleapis.com storage.googleapis.com \
  monitoring.googleapis.com logging.googleapis.com \
  --project=$DEV_PROJECT
```

### Step 3: Create the registry, source bucket, and service accounts

```bash
gcloud artifacts repositories create $REPO \
  --repository-format=docker --location=$REGION \
  --description="Container images for the observability demo"

gcloud storage buckets create gs://$SRC_BUCKET \
  --location=$REGION --uniform-bucket-level-access

gcloud iam service-accounts create cicd-builder --display-name="Build pipeline identity"
gcloud iam service-accounts create cr-runtime  --display-name="Cloud Run runtime identity"
```

### Step 4: Grant least-privilege roles

```bash
for ROLE in roles/logging.logWriter \
            roles/artifactregistry.writer \
            roles/run.developer; do
  gcloud projects add-iam-policy-binding $DEV_PROJECT \
    --member="serviceAccount:${BUILDER_SA}" --role="$ROLE" --condition=None --quiet
done

gcloud storage buckets add-iam-policy-binding gs://$SRC_BUCKET \
  --member="serviceAccount:${BUILDER_SA}" --role="roles/storage.objectViewer"

gcloud iam service-accounts add-iam-policy-binding $RUNTIME_SA \
  --member="serviceAccount:${BUILDER_SA}" --role="roles/iam.serviceAccountUser"

gcloud projects add-iam-policy-binding $DEV_PROJECT \
  --member="user:${ME}" --role="roles/cloudbuild.builds.editor" --condition=None --quiet
gcloud iam service-accounts add-iam-policy-binding $BUILDER_SA \
  --member="user:${ME}" --role="roles/iam.serviceAccountUser"
```

### Step 5: Build and deploy the sample service

Clone this repository and run the build from its root:

```bash
git clone https://github.com/<your-username>/gcp-observability-sre.git
cd gcp-observability-sre

gcloud builds submit . \
  --config=cloudbuild.yaml \
  --region=$REGION \
  --service-account="projects/${DEV_PROJECT}/serviceAccounts/${BUILDER_SA}" \
  --gcs-source-staging-dir="gs://${SRC_BUCKET}/source" \
  --substitutions=_TAG=$(git rev-parse --short HEAD)
```

Wait for `STATUS: SUCCESS`, then verify the service:

```bash
gcloud run services add-iam-policy-binding $SERVICE \
  --region=$REGION --member="user:${ME}" --role="roles/run.invoker"

URL=$(gcloud run services describe $SERVICE --region=$REGION --format="value(status.url)")
TOKEN=$(gcloud auth print-identity-token)
curl -s -o /dev/null -w "root:  %{http_code}\n" -H "Authorization: Bearer $TOKEN" $URL/
curl -s -o /dev/null -w "error: %{http_code}\n" -H "Authorization: Bearer $TOKEN" $URL/error
```

Expected: `root: 200` and `error: 500`.

### Step 6: Create the notification channel

```bash
TOKEN=$(gcloud auth print-access-token)
API="https://monitoring.googleapis.com/v3/projects/${DEV_PROJECT}"

curl -s -X POST "${API}/notificationChannels" \
  -H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json" \
  -H "x-goog-user-project: $DEV_PROJECT" \
  -d "{\"type\":\"email\",\"displayName\":\"SRE email\",\"labels\":{\"email_address\":\"${ALERT_EMAIL}\"}}"

export CHANNEL=$(gcloud beta monitoring channels list --project=$DEV_PROJECT \
  --filter='displayName="SRE email"' --format="value(name)")
echo $CHANNEL
echo "export CHANNEL=\"$CHANNEL\"" >> ~/obs-vars.sh
```

`$CHANNEL` should look like `projects/dev-workload-12345/notificationChannels/9876543210`. Quote the filter value with double quotes, because a space in the name breaks single-quoted filters.

### Step 7: Create the monitoring service and SLO

```bash
render() { sed -e "s/__PROJECT_ID__/$DEV_PROJECT/g" -e "s#__CHANNEL__#$CHANNEL#g" "$1"; }

TOKEN=$(gcloud auth print-access-token)
API="https://monitoring.googleapis.com/v3/projects/${DEV_PROJECT}"

curl -s -X POST "${API}/services?serviceId=hello-app" \
  -H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json" \
  -H "x-goog-user-project: $DEV_PROJECT" \
  -d '{"displayName":"hello-app","custom":{}}'

render monitoring/slo-availability.json | curl -s -X POST \
  "${API}/services/hello-app/serviceLevelObjectives?serviceLevelObjectiveId=availability-99-5" \
  -H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json" \
  -H "x-goog-user-project: $DEV_PROJECT" -d @-
```

Each call returns JSON. Look for a `name` field and no `error` field.

### Step 8: Create the alert policies and dashboard

The burn-rate policy requires the SLO from Step 7 to exist first.

```bash
for F in alert-5xx alert-latency alert-slo-burn; do
  render monitoring/$F.json > /tmp/$F.json
  gcloud monitoring policies create --policy-from-file=/tmp/$F.json --project=$DEV_PROJECT
done

gcloud monitoring dashboards create --config-from-file=monitoring/dashboard.json --project=$DEV_PROJECT

gcloud monitoring policies list --project=$DEV_PROJECT --format="table(displayName,enabled)"
```

Three enabled policies should be listed. If `gcloud monitoring` is not recognized, use `gcloud beta monitoring` with the same arguments.

![Alert policies](https://github.com/user-attachments/assets/b3791441-0a64-401e-9438-355497ee88c5)


### Step 9: Generate traffic and cause real incidents

```bash
# 1. Healthy baseline (about 1 minute)
./scripts/generate-traffic.sh ok 120 0.5

# 2. 5xx incident (about 3.5 minutes)
./scripts/generate-traffic.sh error 400 0.5

# 3. Latency incident (about 4 minutes)
./scripts/generate-traffic.sh slow 100 0.5
```

Open **Monitoring > Dashboards > hello-app SRE overview** while the traffic runs. The 5xx requests appear in the left panel. The `/slow` endpoint returns HTTP 200 after a 2 second delay, so the latency spike appears on the right panel and counts as 2xx by design.

![Dashboard during the incident](https://github.com/user-attachments/assets/fe3c8b76-8a0a-4e1c-9046-4da58ca2cdfa)


### Step 10: Verify the alerts, SLO, and logs

**Alert incidents.** Within a few minutes, **Monitoring > Alerting** shows open incidents for the 5xx and latency policies, and an email arrives for each.

![Open alert incidents](https://github.com/user-attachments/assets/1a2bcf91-a8ec-4b02-aa0f-0a022185f70a)


**SLO and error budget.** **Monitoring > Services > hello-app** shows the SLO and the error budget being consumed. It can take several minutes to populate.

![SLO and error budget](https://github.com/user-attachments/assets/9779a248-ada7-457d-8a2a-194592295fdd)


**Logs.** In **Logging > Logs Explorer**, the failing requests are found with:

```
resource.type="cloud_run_revision"
resource.labels.service_name="hello-app"
httpRequest.status>=500
```

![Logs showing the 500 responses](https://github.com/user-attachments/assets/430a988f-e5d8-4b34-9e71-f1c3c45f6acf)


**Recovery.** Healthy traffic closes the incidents, and the 5xx policy also auto-closes after 30 minutes:

```bash
./scripts/generate-traffic.sh ok 200 0.5
```

## Troubleshooting (issues I hit and how I solved them)

| Problem | Cause | Fix |
|---|---|---|
| Variables printed blank, causing errors such as an empty bucket name | Cloud Shell session reset | Saved variables to `~/obs-vars.sh` and restored with `source ~/obs-vars.sh` |
| `Invalid field "filter" ... ambiguous use of 'SRE` when looking up the notification channel | Single quotes around a filter value containing a space are not parsed correctly by the Monitoring filter | Used `--filter='displayName="SRE email"'` with double quotes around the value |
| The latency spike appeared only in 2xx on the dashboard | `/slow` returns HTTP 200 after a delay, so it is a successful request by design. 5xx requests appear in the left panel | Used the left panel for errors and the right panel for latency |
| Dashboard panels were empty right after traffic | Monitoring data lags by 2 to 4 minutes | Widened the time range to the past hour and refreshed |
| Needed to recreate resources to capture a screenshot after tearing down | Teardown removed the service and monitoring configuration | Recreated them from the committed files, which is the benefit of defining everything as code |
| `gcloud monitoring` subcommands not found | Some Monitoring commands live under the beta track | Used `gcloud beta monitoring` |

## Security notes

- No service account keys are created or stored.
- The Cloud Run service is private and requires an identity token.
- The builder account can act as only the runtime account, and source storage access is scoped to one bucket.
- `.gitignore` excludes key files, `.env` files, and the local variables file. It deliberately does not exclude `*.json`, because the monitoring definitions are JSON.
- Environment-specific values (project ID, notification channel) are injected at deploy time and are not committed.

## Cost

Cloud Monitoring does not charge for Google Cloud's built-in metrics, dashboards, SLOs, or alert policies. Cloud Run scales to zero, and Cloud Build and Artifact Registry usage at this scale falls within or near free tier limits, so this demo costs pennies at most.

## Teardown

Run this after you have finished, replacing nothing, since variables come from the saved file. `dev-workload` is managed by the landing zone, so it stays in place.

```bash
source ~/obs-vars.sh
TOKEN=$(gcloud auth print-access-token)
API="https://monitoring.googleapis.com/v3/projects/${DEV_PROJECT}"

# Alert policies
for P in $(gcloud monitoring policies list --project=$DEV_PROJECT \
  --filter="displayName:hello-app" --format="value(name)"); do
  gcloud monitoring policies delete $P --project=$DEV_PROJECT --quiet
done

# Dashboard
for D in $(gcloud monitoring dashboards list --project=$DEV_PROJECT \
  --filter="displayName:hello-app" --format="value(name)"); do
  gcloud monitoring dashboards delete $D --project=$DEV_PROJECT --quiet
done

# SLO, then the monitoring service
curl -s -X DELETE "${API}/services/hello-app/serviceLevelObjectives/availability-99-5" \
  -H "Authorization: Bearer $TOKEN" -H "x-goog-user-project: $DEV_PROJECT"
curl -s -X DELETE "${API}/services/hello-app" \
  -H "Authorization: Bearer $TOKEN" -H "x-goog-user-project: $DEV_PROJECT"

# Notification channel (after the policies that use it)
CH=$(gcloud beta monitoring channels list --project=$DEV_PROJECT \
  --filter='displayName="SRE email"' --format="value(name)")
gcloud beta monitoring channels delete $CH --project=$DEV_PROJECT --quiet

# Service, registry, bucket
gcloud run services delete $SERVICE --region=$REGION --project=$DEV_PROJECT --quiet
gcloud artifacts repositories delete $REPO --location=$REGION --project=$DEV_PROJECT --quiet
gcloud storage rm -r gs://$SRC_BUCKET

# Roles, then service accounts
for ROLE in roles/logging.logWriter roles/artifactregistry.writer roles/run.developer; do
  gcloud projects remove-iam-policy-binding $DEV_PROJECT \
    --member="serviceAccount:${BUILDER_SA}" --role="$ROLE" --quiet >/dev/null
done
gcloud iam service-accounts delete $BUILDER_SA --project=$DEV_PROJECT --quiet
gcloud iam service-accounts delete $RUNTIME_SA --project=$DEV_PROJECT --quiet
```

## License

Released under the [MIT License](LICENSE).
