# komputer-ai — Tipalti Dev Setup Guide
https://github.com/komputer-ai/komputer-ai
This doc covers everything needed to deploy komputer-ai on the Tipalti dev EKS cluster and start running agents.

---

## What Is komputer-ai?

komputer-ai is a Kubernetes-native platform for running persistent Claude AI agents on your cluster.  
Each agent is a Kubernetes pod with a persistent workspace, full bash access, web search, and optional integrations (Slack, Jira, Confluence, etc.).  
Think of it as Claude Code running autonomously on your cluster — you give it instructions, it figures out how to do the task using bash, APIs, and tools.

**Use cases for DevOps:**
- Investigate alerts and write RCAs
- Scan namespaces for misconfigurations
- Generate nightly reports from Jira + post to Slack
- Run multi-step deployment tasks with human-readable output
- Orchestrate multiple sub-agents to work in parallel

---

## Cluster & Account

| | |
|---|---|
| **Cluster** | `tools-eks-cluster` |
| **AWS Account** | `392683568906` |
| **Region** | `us-east-1` |
| **UI** | https://komputer.tools.tipalti-dev.com |
| **API** | https://komputer-api.tools.tipalti-dev.com |

Set your kubectl context before running any commands:
```bash
kubectl config use-context arn:aws:eks:us-east-1:392683568906:cluster/tools-eks-cluster
```

---

## Prerequisites

- `kubectl` access to the tools-eks-cluster
- `helm` v3+
- Ingress controller (nginx) already running in the cluster
- cert-manager with `letsencrypt-prod` ClusterIssuer already configured
- AWS Secrets Manager secret `tools/komputer-ai/api-keys` populated with all keys (see Step 1)

---

## Step 1 — Create the AWS Secrets Manager secret

All credentials live in a single AWS SM secret: `tools/komputer-ai/api-keys`

```bash
aws secretsmanager create-secret \
  --name "tools/komputer-ai/api-keys" \
  --description "komputer-ai agent credentials — Claude, Slack, Google, Atlassian" \
  --region us-east-1 \
  --secret-string '{
    "anthropic-api-key": "sk-ant-...",
    "slack-token": "xoxp-...",
    "gmail-token": "ya29....",
    "google-calendar-token": "ya29....",
    "google-drive-token": "ya29....",
    "confluence-token": "YOUR_ATLASSIAN_TOKEN",
    "jira-token": "YOUR_ATLASSIAN_TOKEN"
  }'
```

**Token sources:**

| Key | Token type | Where to get it |
|---|---|---|
| `anthropic-api-key` | Anthropic API key | https://console.anthropic.com — use the **org/team** workspace, not personal |
| `slack-token` | User OAuth Token (`xoxp-...`) | https://api.slack.com/apps → Your App → OAuth & Permissions |
| `gmail-token` | Google OAuth Access Token (`ya29....`) | https://developers.google.com/oauthplayground → Gmail API v1 scopes |
| `google-calendar-token` | Google OAuth Access Token (`ya29....`) | OAuth Playground → Calendar API v3 scope |
| `google-drive-token` | Google OAuth Access Token (`ya29....`) | OAuth Playground → Drive API v3 scope |
| `confluence-token` | Atlassian API token | https://id.atlassian.com/manage-profile/security/api-tokens |
| `jira-token` | Atlassian API token (same as Confluence) | https://id.atlassian.com/manage-profile/security/api-tokens |

> **Note on Google tokens:** `ya29.` access tokens expire after 1 hour — fine for testing. For production, set up a Google service account with a long-lived JSON key.

---

## Step 2 — Sync secret to Kubernetes

The secret must exist in **two namespaces** — `komputer-ai` (for agent pods) and `default` (for connectors).  
Sync from AWS SM to both using External Secrets Operator or create manually:

```bash
# Get the secret value from AWS SM and create in both namespaces
SECRET=$(aws secretsmanager get-secret-value \
  --secret-id tools/komputer-ai/api-keys \
  --region us-east-1 \
  --query SecretString --output text)

kubectl create namespace komputer-ai

echo $SECRET | kubectl create secret generic api-keys \
  --from-env-file=/dev/stdin -n komputer-ai

echo $SECRET | kubectl create secret generic api-keys \
  --from-env-file=/dev/stdin -n default
```

Or if using External Secrets Operator, create an `ExternalSecret` in each namespace pointing at `tools/komputer-ai/api-keys`.

---

## Step 3 — Install via Helm

```bash
helm install komputer-ai oci://ghcr.io/komputer-ai/charts/komputer-ai \
  -f helm/komputer-ai/values.dev-tools.yaml \
  -n komputer-ai --create-namespace
```

Verify everything is running:
```bash
kubectl get pods -n komputer-ai
kubectl get crd | grep komputer
```

Expected pods: `komputer-ai-operator`, `komputer-ai-api`, `komputer-ai-ui`, `komputer-ai-redis`

---

## Step 4 — Apply connectors
Dont apply connectors as first step, connectors will be appolyed secont stage!
All 6 connectors read from the single `api-keys` secret:

```bash
kubectl apply -f k8s/connectors.yaml
```

Verify:
```bash
kubectl get komputerconnectors -n default
```

| Connector | MCP endpoint | Secret key |
|---|---|---|
| Slack | `mcp.slack.com/mcp` | `slack-token` |
| Gmail | `gmailmcp.googleapis.com` | `gmail-token` |
| Google Calendar | `calendarmcp.googleapis.com` | `google-calendar-token` |
| Google Drive | `drivemcp.googleapis.com` | `google-drive-token` |
| Confluence | `mcp.atlassian.com/v1/mcp` | `confluence-token` |
| Jira | `mcp.atlassian.com/v1/mcp` | `jira-token` |

---

## Step 5 — Install the CLI (optional but recommended)

```bash
go install github.com/komputer-ai/komputer-ai/komputer-cli@latest

komputer login https://komputer-api.tools.tipalti-dev.com
```

---

## Creating Agents

### Option A — kubectl (recommended for GitOps)

Store agent definitions in this repo alongside other K8s manifests:

```yaml
# k8s/agents/my-agent.yaml
apiVersion: komputer.ai/v1alpha1
kind: KomputerAgent
metadata:
  name: my-agent
  namespace: default
spec:
  instructions: |
    Check all deployments in the dev namespace.
    Report any with fewer than 2 replicas and post a summary to #devops-alerts in Slack.
  model: claude-sonnet-4-6
  connectors:
    - slack
    - jira
  lifecycle: AutoDelete   # pod cleans up automatically after task
```

```bash
kubectl apply -f k8s/agents/my-agent.yaml
kubectl get komputeragents -n default
kubectl describe komputeragent my-agent -n default
```

### Option B — CLI

```bash
komputer run my-agent "Check all deployments in dev namespace and report issues to Slack"
komputer watch my-agent                          # live output
komputer run my-agent "Now scale them to 2"      # follow-up task
komputer list
komputer delete my-agent
```

### Option C — UI

Open https://komputer.tools.tipalti-dev.com → click **New Agent** → fill in instructions, model, and connectors.

---

## Agent Lifecycle Options

| Value | Behavior |
|---|---|
| *(empty)* | Runs task once, then **stays alive** waiting for the next task |
| `Sleep` | Runs task once, then **pod pauses** — workspace preserved, resumes on next task |
| `AutoDelete` | Runs task once, then **pod + workspace deleted** — use for one-off jobs |

Schedules (`KomputerSchedule`) are separate — only needed for recurring cron-based runs.

---

## Scheduled Agents

```yaml
# k8s/schedules/nightly-report.yaml
apiVersion: komputer.ai/v1alpha1
kind: KomputerSchedule
metadata:
  name: nightly-report
  namespace: default
spec:
  schedule: "0 8 * * *"
  timezone: "America/New_York"
  instructions: |
    Summarize all Jira tickets closed yesterday.
    Post the summary to #devops-daily in Slack.
  agent:
    model: claude-sonnet-4-6
    connectors:
      - jira
      - slack
    lifecycle: AutoDelete
```

```bash
kubectl apply -f k8s/schedules/nightly-report.yaml
kubectl get komputerschedules -n default
```

---

## Attaching Connectors to an Agent

```yaml
spec:
  connectors:
    - slack
    - jira
    - confluence
    - gmail
    - google-calendar
    - google-drive
```

---

## Triggering Agents from External Systems

Anything that can make an HTTP POST can trigger an agent.

### REST API

```bash
# Create and run an agent
curl -X POST https://komputer-api.tools.tipalti-dev.com/api/v1/agents \
  -H "Content-Type: application/json" \
  -d '{
    "name": "my-agent",
    "instructions": "Check all deployments in dev and report to Slack",
    "model": "claude-sonnet-4-6",
    "connectors": ["slack"],
    "lifecycle": "AutoDelete"
  }'

# Send a new task to an existing (sleeping) agent
curl -X POST https://komputer-api.tools.tipalti-dev.com/api/v1/agents/my-agent/task \
  -H "Content-Type: application/json" \
  -d '{"instructions": "Now check the prod namespace too"}'
```

### GitHub Actions

```yaml
- name: Run post-deploy agent
  run: |
    curl -X POST https://komputer-api.tools.tipalti-dev.com/api/v1/agents \
      -H "Content-Type: application/json" \
      -d '{
        "name": "post-deploy-check",
        "instructions": "Verify the deployment of ${{ github.sha }} is healthy in dev",
        "lifecycle": "AutoDelete"
      }'
```

### AlertManager / PagerDuty Webhook

```yaml
receivers:
  - name: komputer-ai
    webhook_configs:
      - url: https://komputer-api.tools.tipalti-dev.com/api/v1/agents
```

### Slack Slash Command

Wire a Slack App slash command (e.g. `/agent`) to a webhook that POSTs to the komputer API. Team members type `/agent investigate the memory spike on pod X` and an agent spins up.

### Python / Go / TypeScript SDK

```python
from komputer_ai import KomputerClient

client = KomputerClient("https://komputer-api.tools.tipalti-dev.com")
agent = client.agents.create(
    name="my-agent",
    instructions="Investigate the disk usage spike on node X",
    connectors=["slack"],
    lifecycle="AutoDelete"
)
```

---

## Agent Resource Overrides

```yaml
spec:
  podSpec:
    containers:
      - name: agent
        resources:
          requests:
            cpu: "1"
            memory: 1Gi
          limits:
            cpu: "4"
            memory: 4Gi
  storage:
    size: 20Gi
```

Default resources (set in `values.dev-tools.yaml`): 500m–2 CPU, 512Mi–2Gi memory, 10Gi storage.

---

## Useful Commands

```bash
# List all agents
kubectl get komputeragents -n default

# See agent status and cost
kubectl describe komputeragent <name> -n default

# View agent logs (the actual Claude output)
kubectl logs -l komputer.ai/agent=<name> -n default --tail=100

# List all connectors
kubectl get komputerconnectors -n default

# List all schedules
kubectl get komputerschedules -n default

# Upgrade the Helm release after values changes
helm upgrade komputer-ai oci://ghcr.io/komputer-ai/charts/komputer-ai \
  -f helm/komputer-ai/values.dev-tools.yaml \
  -n komputer-ai
```

---

## File Reference

| File | Purpose |
|---|---|
| `helm/komputer-ai/values.dev-tools.yaml` | Helm values for Tipalti dev cluster |
| `k8s/connectors.yaml` | All 6 MCP connector definitions |
| `k8s/agents/` | Store your agent YAML files here |
| `k8s/schedules/` | Store your schedule YAML files here |

---

## Support

- komputer-ai docs: https://github.com/komputer-ai/komputer-ai/tree/main/docs
- komputer-ai examples: https://github.com/komputer-ai/komputer-ai/tree/main/examples
