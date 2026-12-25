# LogPulse — Predictive Incident Intelligence

**Live Demo:** [https://log-pulse-ten.vercel.app](https://log-pulse-ten.vercel.app)

LogPulse is a multi-agent log analytics and incident forecasting platform for **BGL** (supercomputer) and **OpenStack** (cloud) logs. Instead of flooding operators with raw alerts, it mines structured templates, puts every anomaly on trial against historical evidence, correlates root causes, and forecasts failures minutes before they happen.

---

## Structured Workflow

```mermaid
flowchart LR
    A["Raw Logs (BGL / OpenStack)"] --> B["Data Layer: Drain3 + Parquet"]
    B --> C["Sentinel: Anomaly Detection"]
    C --> D["Skeptic: Alert Trial & Verification"]
    D -->|NEEDS_MORE_EVIDENCE| C
    D -->|CONFIRMED| E["Advisor Router (LangGraph)"]
    E --> F["Oracle: Correlation Graph & Time-to-Failure"]
    F --> G["Advisor: Actions & Citation-Grounded Q&A"]
    G --> H["FastAPI + React / Streamlit Dashboard"]
```

### Pipeline Stages
1. **Deterministic Data Layer (`logpulse/data/`)** — Parses raw BGL and OpenStack logs, mines log templates with `drain3`, aggregates time-window metrics, and stores `events`, `templates`, `metrics`, and `incidents` in Apache Parquet without label leakage.
2. **Sentinel (`logpulse/agents/sentinel/`)** — Scans metrics and event sequences for rate spikes, never-seen templates, sequence surprises, error bursts, and latency spikes, attaching `EvidenceRef` citations and early-warning signals.
3. **Skeptic (`logpulse/agents/skeptic/`)** — Puts every anomaly on trial using seasonality, historical precedent, persistence, corroboration, and known-benign checks, issuing a verdict (`CONFIRMED`, `DISMISSED`, or `NEEDS_MORE_EVIDENCE`).
4. **Oracle (`logpulse/agents/oracle/`)** — Groups confirmed anomalies into incidents, builds a NetworkX correlation graph, ranks root causes, matches failure DNA patterns, and forecasts time-to-failure with confidence intervals.
5. **Advisor (`logpulse/agents/advisor/`)** — Orchestrates the LangGraph workflow, generates remediation playbooks, and powers PII-redacted, citation-grounded natural-language Q&A (with deterministic fallback when `LOGPULSE_LLM_MODE=off`).

---

## How to Use the App

### 1. Choose Your Scope in the Top Bar
* **Dataset:** Switch between `BGL · supercomputer` and `OpenStack · cloud`.
* **Time Window:** Toggle between `Sample week` and `Full dataset`.
* **Mode:**
  * **Demo data** *(default on the live Vercel site)* — Loads pre-computed pipeline outputs, replay frames, and evidence graphs directly with zero setup.
  * **Live API** *(local / writable backend)* — Enables the **Run agents** button to execute `Sentinel → Skeptic → Oracle → Advisor` on demand via FastAPI.

### 2. Explore the 9 Dashboard Views
| View | Route | What to Do |
|---|---|---|
| **Overview** | `/` | Inspect overall service health, risk scores, and component status cards. Click any component to filter the dashboard to that component. |
| **Agent workflow** | `/workflow` | Trace the LangGraph execution path and inspect how the Advisor router directed Sentinel, Skeptic, and Oracle. |
| **Anomalies** | `/anomalies` | Review detected rate spikes, unseen templates, and Skeptic trial verdicts (`CONFIRMED` vs `DISMISSED`). |
| **Root cause** | `/incidents` | Explore correlated incidents and the interactive **Evidence Graph** linking trigger events to downstream failures. |
| **Forecast** | `/predictions` | View predicted upcoming failures, time-to-failure windows, confidence intervals, and matched failure patterns. |
| **Actions** | `/recommendations` | Read prioritized, evidence-backed remediation steps for at-risk components. |
| **Replay** | `/replay` | Time-travel step-by-step through a real outage to see early warnings fire minutes before the incident. |
| **Ask LogPulse** | `/ask` | Ask natural-language questions (or click suggestion chips) to get citation-grounded answers. |
| **Report** | `/report` | Review the evaluation scorecard (precision, recall, lead time, false-alarm reduction) and export reports. |

---

## Run Locally

### Option 1: Docker Compose (Recommended)
Requires Docker Compose 2.24+:
```sh
docker compose up --build
```
* **React Dashboard:** `http://127.0.0.1:8080` (or Streamlit at `http://127.0.0.1:8501` depending on compose profile)
* **FastAPI Docs:** `http://127.0.0.1:8000/docs`

### Option 2: Local Python + Vite Dev Mode
```sh
pip install -r requirements.txt
python -m logpulse.cli dashboard
```
This starts the FastAPI server on `:8000` and the Vite React dev server on `:5173` with **Live API** and **Run agents** enabled.

### Optional: Enable Live Gemini Q&A
Gemini is off by default (`LOGPULSE_LLM_MODE=off`), using deterministic citation-grounded responses. To enable live Gemini locally, copy `.env.example` to `.env`, set `LOGPULSE_LLM_MODE=live`, and add your `GEMINI_API_KEY`.

---

## Testing
```sh
pytest -q
```

For deployment instructions (Vercel + Docker), see [docs/DEPLOY.md](docs/DEPLOY.md).
