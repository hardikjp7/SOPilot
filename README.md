# SOPilot

**Every step, cited.**

<kbd>Python</kbd> <kbd>FastAPI</kbd> <kbd>React</kbd> <kbd>Vite</kbd> <kbd>OpenAI API</kbd>

SOPilot is a retrieval-augmented assistant for security operations. It turns a raw security alert into a containment checklist grounded in approved playbooks. Each proposed step cites its source; unsupported steps are removed, and missing procedures trigger explicit escalation rather than invented guidance. An analyst reviews and approves the resulting incident ticket.

- **Input:** Raw security alert (JSON)
- **Output:** Verified containment checklist and analyst-reviewed incident ticket
- **Safeguards:** Exact playbook citations, verification, explicit fallbacks, human approval and an audit trail

**Demo video:** [Watch the demo](https://drive.google.com/file/d/1GCINA5mhnCNQp0dYepw1n0Pp__-JNTDE/view?usp=sharing)

## Contents

- [Problem and solution](#problem-and-solution)
- [Screenshots](#screenshots)
- [How it works](#how-it-works)
- [Architecture and models](#architecture-and-models)
- [OpenAI integration](#openai-integration)
- [Responsible AI and security boundaries](#responsible-ai-and-security-boundaries)
- [Evaluation](#evaluation)
- [Getting started](#getting-started)
- [API reference](#api-reference)
- [Data and testing](#data-and-testing)
- [Repository structure](#repository-structure)
- [Documentation](#documentation)
- [Limitations and future work](#limitations-and-future-work)
- [Hackathon context](#hackathon-context)
- [Team and license](#team-and-license)

## Problem and solution

SOC analysts often move between alert details, response runbooks and vulnerability information while investigating an incident. Finding a plausible action is not enough: analysts also need to verify its source, determine whether it applies and document the response.

SOPilot brings these tasks into one review flow:

| Capability | What it does |
|---|---|
| Alert parsing | Extracts indicators of compromise (IoCs), attack type and severity from raw JSON. |
| Playbook and CVE retrieval | Uses hybrid semantic and BM25 search over local knowledge, with a function tool for CVE lookups. |
| Grounded checklist | Produces ordered actions and rationales with playbook IDs, step IDs and exact source text. |
| Verification | Checks citation references and source text, assesses support in a separate model pass, and removes unsupported steps. |
| Explicit fallbacks | Returns `no_matching_sop` when no sufficiently strong procedure is found, or `low_confidence` when too few steps remain verified. |
| Incident ticket | Drafts a timeline, root-cause **hypothesis**, IoCs, cited actions, assets and CVEs; supports Markdown export. |
| Analyst approval | Requires an analyst name. Approved tickets become read-only in the application. |
| Audit trail | Records pipeline stages, model identifiers, timestamps, hashes and structured run details. |

## Screenshots

| Intake and evidence | Checklist and review |
|---|---|
| ![Alert intake](docs/screens/01-intake.png)<br>**Intake:** Load a sample or paste alert JSON. | ![Parsed alert](docs/screens/02-parsed-alert.png)<br>**Parsed alert:** Review classification, evidence and IoCs. |
| ![Grounded checklist](docs/screens/03-checklist-grounded.png)<br>**Grounded checklist:** Review actions and source citations. | ![Citation side panel](docs/screens/04-citation-panel.png)<br>**Citation panel:** Inspect the exact playbook text. |
| ![Low-confidence checklist](docs/screens/05-low-confidence.png)<br>**Low confidence:** Review retained steps manually. | ![No-match response](docs/screens/06-no-match.png)<br>**No match:** Escalation without improvised steps. |
| ![Analyst approval form](docs/screens/07-approval.png)<br>**Approval:** Review the draft and identify the analyst. | ![Approved incident ticket](docs/screens/08-ticket-approved.png)<br>**Approved ticket:** View the read-only approval record. |
| ![Audit trail](docs/screens/09-audit.png)<br>**Audit:** Inspect recorded pipeline stages. | **Note:** Screenshots use synthetic data. Evaluation results and limitations are documented below. |

## How it works

The pipeline follows a fixed orchestration order. Ticket generation happens before analyst approval; audit records are written throughout the run.

```mermaid
flowchart TD
    A["Raw security alert JSON"] --> P["Parse"]
    P --> R["Retrieve"]
    R --> M{"Confident approved SOP match?"}
    M -->|Yes| G["Generate checklist"]
    G --> V["Verify citations and support"]
    V --> C["Grounded or low-confidence checklist"]
    M -->|No| N["No matching SOP: escalate"]
    C --> D["Generate draft incident ticket"]
    N --> D
    D --> H["Analyst review and approval"]
    H --> T["Approved ticket and audit record"]
```

| Stage | Processing |
|---|---|
| Parse | Extract indicators, mask identities before classification and validate the parsed alert. |
| Retrieve | Embed the query and rank playbook steps using hybrid semantic and keyword scores. |
| Generate | Draft actions constrained to retrieved steps; request a CVE lookup when relevant. |
| Verify | Validate citations, assess support, remove unsupported steps and enforce the minimum verified-step threshold. |
| Approve | An analyst reviews the draft and supplies a non-empty name. |
| Ticket and audit | Persist the draft, approval decision and stage records. |

<details>
<summary>Request sequence across frontend, backend, vector store and model gateway</summary>

```mermaid
sequenceDiagram
    actor Analyst
    participant UI as React frontend
    participant API as FastAPI backend
    participant GW as Model gateway
    participant VS as Chroma
    participant DB as SQLite
    Analyst->>UI: Load or paste a synthetic alert
    UI->>API: POST /api/run
    API->>GW: Parse with MODEL_FAST and strict schema
    GW-->>API: Parsed alert
    API->>GW: Embed query with MODEL_EMBED
    GW-->>API: Query vector
    API->>VS: Retrieve playbook steps
    VS-->>API: Chunks and scores
    API->>API: Hybrid ranking and fallback checks
    alt No confident match
        API->>DB: Save fallback run and stage audit
        API-->>UI: RunResponse with no_matching_sop
    else Approved procedure retrieved
        API->>GW: Generate with MODEL_MAIN and retrieved steps
        opt Model requests CVE lookup
            GW-->>API: lookup_cve function call
            API->>API: Read local synthetic CVE record
            API->>GW: Return function result
        end
        GW-->>API: Structured draft checklist
        API->>API: Validate citation IDs and source text
        API->>GW: Assess support with MODEL_FAST
        GW-->>API: Support verdicts
        API->>DB: Save verified run and stage audit
        API-->>UI: RunResponse with checklist and timings
    end
    UI-->>Analyst: Display evidence, status and citations
```

</details>

## Architecture and models

| Component | Responsibility |
|---|---|
| React, Vite and strict TypeScript | Alert intake, checklist, citation review, approval and audit UI. |
| TanStack Query | Frontend query and mutation state. |
| FastAPI and Pydantic | API, schema validation, orchestration and persistence. |
| Chroma | Persistent playbook-step and CVE vectors in `data/chroma`; collection `soc_chunks`. |
| SQLite | Run, ticket and stage-audit storage in `data/app.db`. |
| Model gateway | Routes response and embedding calls through [the LLM adapter](backend/app/llm.py). |

Model identifiers below are routing names configured in `.env.example`; they are not necessarily provider-native model names.

| Role | Environment variable | Example routing name |
|---|---|---|
| Checklist and ticket generation | `MODEL_MAIN` | `genailab-maas-gpt-5.4` |
| Classification and support verification | `MODEL_FAST` | `genailab-maas-gpt-5.4-mini` |
| Model-call fallback | `MODEL_FALLBACK` | `azure/genailab-maas-gpt-4.1` |
| Embeddings | `MODEL_EMBED` | `azure/genailab-maas-text-embedding-3-large` |

The pipeline uses deterministic orchestration around model calls: schemas define boundaries, citations constrain the evidence, verification checks generated steps, and an analyst controls approval. The fixed pipeline does **not** make model outputs deterministic.

## OpenAI integration

| Capability | Use in SOPilot | Implementation |
|---|---|---|
| Responses API | Classification, checklist generation, support assessment and ticket generation. | [llm.py](backend/app/llm.py) |
| Structured outputs | Enforces Pydantic-derived response schemas, followed by application validation. | [llm.py](backend/app/llm.py), [schemas.py](backend/app/schemas.py) |
| Function calling | `lookup_cve` returns a local CVE record or an explicit not-found result. | [cve.py](backend/app/cve.py), [generate.py](backend/app/generate.py) |
| Embeddings | Indexes knowledge-base chunks and embeds retrieval queries. | [ingest.py](backend/app/ingest.py), [retrieval.py](backend/app/retrieval.py) |
| Second-model verification | A separate fast-model pass assesses support for generated steps. | [verify.py](backend/app/verify.py) |

Codex was used during development under the repository rules in [AGENTS.md](AGENTS.md).

## Responsible AI and security boundaries

| Control | Behavior |
|---|---|
| Evidence-grounded output | Checklist steps must cite allowed playbook IDs and exact source text. |
| Retrieval fallback | Unknown attack types or insufficient retrieval score/margin produce `no_matching_sop` with no steps. |
| Verification | Unsupported steps are removed; partial support is flagged; too few retained steps produces `low_confidence`. |
| Human approval | A non-empty analyst name is required; approved tickets become read-only. |
| Prompt-injection handling | Alert content is treated as untrusted data; prompts instruct models not to follow embedded instructions. |
| Identity masking | Emails and usernames are masked before classification and restored afterward. IP redaction is configurable; this is not a guarantee of anonymized storage. |
| Auditability | Stage records include timestamps, model identifiers, hashes and structured details. |
| Hypothesis labelling | Root cause is labelled as a hypothesis with confidence and a stated basis. |
| Synthetic corpus | Seed data uses fictional events and reserved/example indicators. |

SOPilot provides reviewable guidance. Valid citations and a model support verdict do not prove that an action is correct for a real environment. The application is a demo, not a production incident-response platform.

## Evaluation

The recorded evaluation covers **12 synthetic cases**: 5 clean, 2 reworded, 1 ambiguous, 2 no-match, 1 injection and 1 missing-fields case. The without-verifier and with-verifier branches use the same generated draft. Recorded retrieval thresholds were `RETRIEVAL_MIN_SCORE=0.29` and `RETRIEVAL_MIN_MARGIN=0.03`.

| Metric | Without verifier | With verifier |
|---|---:|---:|
| Playbook match accuracy | 83.33% | 83.33% |
| Citation validity | 100.00% | 100.00% |
| Unsupported-step rate | 0.00% | 0.00% |
| Correct fallback rate | 100.00% | 100.00% |
| p50 latency | 5,234 ms | 6,069 ms |
| p95 latency | 11,231 ms | 12,933 ms |
| Returned steps | 32 | 32 |
| Completed / failed cases | 12 / 0 | 12 / 0 |

**Interpretation:** Citation validity checks indexed IDs, playbook membership, exact source text and retrieved-input membership; it does not mean every expected outcome passed. Unsupported-step labels come from the production verifier, not independent human review. Correct fallback is measured only on cases expected to fall back.

Two reworded cases returned false fallbacks because retrieval scores or margins were below the configured thresholds. These are retrieval-quality misses, not execution or citation-gate failures. See the [full evaluation report](eval/report.md) for the method, case details and recorded results.

## Getting started

### Prerequisites

- Python **3.11 or newer**.
- Node **20.19+ within the 20.x line, or 22.12+**, with npm.
- A configured model gateway supporting Responses, structured outputs, function calling and embeddings for live mode.
- Run backend commands from the repository root (the directory containing `pyproject.toml`).

The clean installs, ingestion, build, tests and live startup were verified on Linux in isolated environments. The Windows PowerShell commands below are equivalents and were not natively tested on Windows.

### 1. Configure the backend

Create a local root `.env` using [.env.example](.env.example). Set your gateway URL and credentials locally; do not commit secrets. For example:

```env
LLM_BASE_URL=https://<your-gateway>/
LLM_KEY=<your-key>
```

Ensure the model-routing aliases match your gateway.

### 2. Install dependencies and build the index

**Linux / macOS**

```bash
python3.11 -m venv .venv
.venv/bin/python -m pip install -e ".[dev,vectors]"
MOCK=0 ANONYMIZED_TELEMETRY=false .venv/bin/python -m backend.app.ingest --rebuild
```

**Windows PowerShell**

```powershell
py -3.11 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -e ".[dev,vectors]"
$env:MOCK = "0"
$env:ANONYMIZED_TELEMETRY = "false"
.\.venv\Scripts\python.exe -m backend.app.ingest --rebuild
```

### 3. Start the backend

The following thresholds reproduce the recorded evaluation configuration.

**Linux / macOS**

```bash
export MOCK=0
export RETRIEVAL_MIN_SCORE=0.29
export RETRIEVAL_MIN_MARGIN=0.03
export ANONYMIZED_TELEMETRY=false
.venv/bin/python -m uvicorn backend.app.main:app --host 127.0.0.1 --port 8000 --no-access-log --log-level warning
```

**Windows PowerShell**

```powershell
$env:MOCK = "0"
$env:RETRIEVAL_MIN_SCORE = "0.29"
$env:RETRIEVAL_MIN_MARGIN = "0.03"
$env:ANONYMIZED_TELEMETRY = "false"
.\.venv\Scripts\python.exe -m uvicorn backend.app.main:app --host 127.0.0.1 --port 8000 --no-access-log --log-level warning
```

The verified corpus contains **65 chunks**: 50 playbook steps and 15 CVE records. Check `http://localhost:8000/api/health`; a healthy live setup should report `status: "ok"`, `mock: false` and a positive `index_chunks` value. Rebuild the index if the embedding model changes.

### 4. Start the frontend

Open a second terminal in `frontend/`.

**Linux / macOS**

```bash
npm ci
export VITE_USE_MOCK=false
export VITE_API_BASE_URL=http://localhost:8000/api
npm run dev -- --host localhost --port 5173 --strictPort
```

**Windows PowerShell**

```powershell
npm ci
$env:VITE_USE_MOCK = "false"
$env:VITE_API_BASE_URL = "http://localhost:8000/api"
npm run dev -- --host localhost --port 5173 --strictPort
```

Open [http://localhost:5173](http://localhost:5173). The header should show **Live** and the index chunk count. The development CORS origin is `http://localhost:5173`.

### Mock and live modes

| Mode | Settings | Behavior |
|---|---|---|
| Live full stack | Backend `MOCK=0`; frontend `VITE_USE_MOCK=false` | Uses the configured API, model gateway and index. |
| Backend fixtures over HTTP | Backend `MOCK=1`; frontend `VITE_USE_MOCK=false` | Backend returns canned responses; this does not measure live model quality. |
| Frontend fixtures | Frontend `VITE_USE_MOCK=true` | Uses the local mock client without a backend. |

Restart the relevant process after changing mode settings. Use live mode for end-to-end tests and evaluation.

### Reset the demo

Stop the backend, then run from the repository root:

```bash
.venv/bin/python scripts/reset_demo.py
```

PowerShell:

```powershell
.\.venv\Scripts\python.exe scripts/reset_demo.py
```

The reset clears runs, tickets and audit records while preserving the vector index. Restart the backend and reload the UI afterward.

For all configuration options and defaults, see [.env.example](.env.example). Process environment variables override values in the local configuration file.

<details>
<summary>Troubleshooting</summary>

| Symptom | Fix |
|---|---|
| Connection or timeout to the gateway | Check the network or VPN and `LLM_BASE_URL`. |
| SSL certificate error | Set `TLS_VERIFY=false` for this gateway only, or use your CA bundle. |
| 401 or 403 | Re-enter the key in `.env` and restart the backend. |
| `index_chunks` is 0 | Run the ingest command, then restart the backend. |
| CORS error in the browser | Run the frontend on `http://localhost:5173`. |
| Port 8000 or 5173 busy | Stop the other process or change the port in both places. |

</details>

## API reference

The API base path is `/api`. POST requests use JSON bodies; errors use the documented `error` envelope with sanitized messages.

| Method | Endpoint | Request | Response |
|---|---|---|---|
| GET | `/health` | — | Status, mode and index chunk count |
| GET | `/samples` | — | Sample IDs, names and alert objects |
| POST | `/alerts/parse` | `{ "alert": object }` | Parsed alert |
| POST | `/run` | `{ "alert": object }` | Run ID, parsed alert, checklist and timings |
| POST | `/checklist` | `{ "parsed": ParsedAlert }` | Retrieved and verified checklist |
| POST | `/ticket` | `{ "run_id": string }` | Draft incident ticket |
| POST | `/approve` | `{ "ticket_id": string, "analyst_name": string }` | Approved ticket; conflict if already approved |
| GET | `/tickets/{ticket_id}/export.md` | Ticket ID in path | Markdown export |
| GET | `/search?q=&k=` | Query and result limit | Scored playbook hits |
| GET | `/audit?run_id=` | Run ID | Stage audit rows |

Interactive API documentation, if enabled in the FastAPI configuration, is available through the usual FastAPI docs route.

## Data and testing

The seed corpus is fictional and contains:

- **5 playbooks:** phishing (`PB-PHI`), ransomware (`PB-RAN`), credential stuffing (`PB-CRD`), DDoS (`PB-DOS`) and public S3 buckets (`PB-S3`).
- **15 synthetic CVE records** in a local feed.
- **6 sample alerts**, including ambiguous and unknown/no-match cases.

Each playbook step is indexed as a chunk. The approved format and metadata requirements are defined in the [technical contract](docs/spec.md). The CVE feed is not a live threat-intelligence service.

The recorded freeze passed **253 backend tests** (with 1 packaging test deselected), **390 frontend tests across 28 files**, the production build and **2 live end-to-end tests**. The backend count includes the opt-in real-gateway smoke test; see [FREEZE.md](FREEZE.md) for its scope.

**Backend tests** (from the repository root):

```bash
SOPILOT_LIVE_GATEWAY=1 .venv/bin/python -m pytest -q -k 'not test_package_version_allowlist_and_no_secrets'
```

PowerShell:

```powershell
$env:SOPILOT_LIVE_GATEWAY = "1"
.\.venv\Scripts\python.exe -m pytest -q -k "not test_package_version_allowlist_and_no_secrets"
```

**Frontend tests and build** (from `frontend/`):

```bash
npm test
npm run build
npx playwright install chromium
npm run e2e
```

End-to-end tests require the live backend and populated index. To record a new evaluation without overwriting the frozen evidence, see the command in [eval/report.md](eval/report.md) or the evaluation instructions in the repository.

## Repository structure

```text
.
├── AGENTS.md                 # Development and integration rules
├── github_readme.md          # GitHub-facing overview
├── FREEZE.md                 # Recorded verification and demo commands
├── pyproject.toml             # Backend dependencies and pytest configuration
├── .env.example               # Backend configuration template
├── backend/
│   ├── app/                   # API, pipeline, model adapter and persistence
│   └── tests/                 # Backend regression and gateway tests
├── frontend/
│   ├── src/                   # React UI, API clients, hooks and fixtures
│   ├── e2e/                   # Live Playwright checks
│   ├── scripts/               # Screenshot and demo verification tools
│   └── public/                # Static frontend assets
├── data/
│   ├── playbooks/             # Approved synthetic response procedures
│   ├── cves/                  # Fictional vulnerability feed
│   ├── alerts/                # Sample raw alerts
│   ├── eval/                  # Evaluation cases
│   └── mock/                  # Canned backend responses
├── eval/                      # Evaluator and recorded reports
├── golden/                    # Archived contract response examples
├── scripts/                   # Ingestion, smoke, export and reset tools
└── docs/                      # Contract, schemas, screenshots and fix notes
```

Generated dependencies, caches, build output and runtime databases are omitted.

## Documentation

| Document | Purpose |
|---|---|
| [Technical spec](docs/spec.md) | Contract, pipeline rules, API and storage |
| [Backend hotfix log](docs/BACKEND-HOTFIXES.md) | Reproduced issues and fixes |
| [Evaluation report](eval/report.md) | Evaluation method, results and expected-outcome misses |
| [Golden response](golden/run-ransomware.json) | Archived example response |

Schema, field, enum or endpoint changes require a contract version bump and coordinated frontend types and fixtures. Backend fixes require a reproducing test and an entry in the fixes log.

## Limitations and future work

- **Local-first demo:** No authentication or multi-tenancy. Add access control and tenant isolation before shared deployment.
- **Small synthetic corpus:** Five playbooks and fictional CVEs. Expand approved procedures and evaluate a governed threat-feed integration.
- **Retrieval misses:** Reworded inputs can fall below retrieval cutoffs. Expand labelled evaluation before changing thresholds.
- **Verifier evaluation:** Support labels come from the production verifier. Add independent analyst review and adversarial evaluation.
- **Variable model behavior:** Live outputs and latency vary. Measure repeated runs on a larger corpus.
- **Data retention:** Raw alert JSON is persisted in SQLite. Define retention, access and redaction policies before using real incident data.
- **TLS configuration:** The example configuration disables certificate verification. Enable verification with an appropriate trust configuration.

These are proposed directions, not implemented features. SOPilot does not claim production readiness or measured reductions in incident-response time.

## Hackathon context

SOPilot was prepared for the **OpenAI x TCS Global Hackathon 2026**, a virtual event held in **November 2026**, in the **Codex Challenge** track. Theme: **From Challenge to Solution with OpenAI**. Problem **4A**: **SOC Incident Runbook and Threat Intel Assistant**.

### Time and environment constraints

Across the whole event period, the hackathon environment was provided for **only about 6 hours in total**. The project was planned around that limit:

| Constraint | How the project responded |
|---|---|
| Very limited environment time | A spec-first workflow: the contract in [docs/spec.md](docs/spec.md) and the rules in [AGENTS.md](AGENTS.md) were written first, so each build session started with clear, testable tasks. |
| Backend and frontend built in separate environments | A versioned contract ([changelog](docs/CHANGELOG-contract.md)), shared TypeScript types, and archived real responses in [golden/](golden/) let the UI be built and verified without the live backend. |
| Time too short for manual iteration | Tests as acceptance criteria for every module, and a one-command demo start and reset (`scripts/`). |
| Little time to curate data | A small, fully synthetic corpus: 5 playbooks, 15 CVEs and 6 sample alerts, with a 12-case evaluation set. |
| Limited budget for model calls | A deterministic pipeline with a mock mode and a classification cache, so development and UI work did not need a live model on every run. |

Everything listed in this README was built, tested and recorded within that window. Items that did not fit are listed under [Limitations and future work](#limitations-and-future-work).

## Security notes

- Use synthetic data only. Runtime storage retains alert JSON; the application is not configured for production incident data.
- Keep gateway credentials in the local root `.env`. Never place them in frontend variables, examples, screenshots or committed files.
- `TLS_VERIFY=false` disables gateway certificate verification. Use certificate verification with a suitable trust configuration outside this demo setup.
- Ignore rules exclude `.env`, local dependencies, the vector index and runtime data (`data/app.db`, `data/chroma`, `logs/`) from version control. Check `git status` before publishing.

## Team and license

| Contributor | Role |
|---|---|
| [Hardik Parmar](https://www.linkedin.com/in/hardikjp7/) | Backend and integration |
| [Vatsal Madaliya](https://www.linkedin.com/in/vatsal-m-35351b200/) | Frontend |

**License:** [Apache License 2.0](LICENSE)

**Acknowledgements:** [OpenAI](https://openai.com/) and [TCS](https://www.tcs.com/) for the hackathon context.