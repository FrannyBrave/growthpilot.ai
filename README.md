# GrowthPilot AI

GrowthPilot AI is a commercial growth workspace for ad-sales teams at B2B travel-media businesses: growth product managers, media account executives, ad ops, and revenue operations.

It is built for the handoffs where advertising revenue stalls. Prospect lists sit unranked, media proposals hide the math, signed campaigns wait on creative and tracking, and customer feedback never reconnects to pipeline or spend.

The product runs that loop in one workspace: advertiser qualification, pipeline intelligence, campaign activation, guarded experiments, and revenue-linked product priorities. Outreach stays a draft until a person approves it, and live model calls stop before estimated spend passes $5 or the attempt count reaches 200.

### Live demo

**[https://growthpilot-ai-demo.onrender.com](https://growthpilot-ai-demo.onrender.com)**

The demo is a Render free web service. After about 15 minutes idle it sleeps, and the next visit takes about a minute to wake. It asks for no API key.

[![CI](https://github.com/FrannyBrave/product-ops-launch-feedback-loop/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/FrannyBrave/product-ops-launch-feedback-loop/actions/workflows/ci.yml)
[![tests](https://img.shields.io/github/actions/workflow/status/FrannyBrave/product-ops-launch-feedback-loop/ci.yml?branch=main&label=tests)](https://github.com/FrannyBrave/product-ops-launch-feedback-loop/actions/workflows/ci.yml)
[![license: view-only, all rights reserved](https://img.shields.io/badge/license-view--only_%C2%B7_all_rights_reserved-lightgrey)](LICENSE)
[![Python 3.12](https://img.shields.io/badge/Python-3.12-3776AB?logo=python&logoColor=white)](backend/requirements.txt)
[![FastAPI 0.165.0](https://img.shields.io/badge/FastAPI-0.165.0-009688?logo=fastapi&logoColor=white)](backend/requirements-prod.txt)
[![React 19](https://img.shields.io/badge/React-19-149ECA?logo=react&logoColor=white)](frontend/package.json)
[![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)](frontend/package.json)
[![DuckDB](https://img.shields.io/badge/DuckDB-FFF000?logo=duckdb&logoColor=black)](backend/requirements-prod.txt)
[![BigQuery SQL](https://img.shields.io/badge/BigQuery-SQL-4285F4?logo=googlebigquery&logoColor=white)](sql/bigquery)

CI status is [`.github/workflows/ci.yml`](.github/workflows/ci.yml) on `main`. That workflow is the test run: pytest, the frontend build, and the offline evidence checks.

[![Hosted GrowthPilot demo: command center revenue, pipeline, and funnel, then the experimentation lab, then product-intelligence themes and the revenue-linked RICE roadmap.](docs/demo/growthpilot-demo.gif)](https://growthpilot-ai-demo.onrender.com)

*16.8-second read-only walkthrough of the [live demo](https://growthpilot-ai-demo.onrender.com): command center, experimentation lab, and product intelligence. Synthetic Meridian data, replay mode. Captured 2026-12-12.*

![Commercial command center: revenue, pipeline, funnel, and vertical performance on synthetic Meridian data.](docs/screenshots/01_command_center.png)

*Command center on the hosted demo (synthetic data, replay mode). Captured 2026-11-29 from deployment `49b4839`.*

Other screens in [`docs/screenshots/`](docs/screenshots/): [demand gen](docs/screenshots/02_demand_gen_qualification.png) · [approval gate](docs/screenshots/03_outreach_approval_gate.png) · [media planner](docs/screenshots/04_campaign_activation_media.png) · [experiments](docs/screenshots/05_experimentation_lab.png) · [product intelligence](docs/screenshots/06_product_intelligence_rice.png) · [SQL inspector](docs/screenshots/07_sql_inspector_bigquery.png) · [Q4 coverage](docs/screenshots/08_q4_pipeline_coverage.png).

**Synthetic portfolio.** Meridian Travel Media is fictional. The 45 advertisers and every contact, deal, campaign, experiment, and revenue figure are generated with `seed=42` (17 tables, 2,282 rows). No client results are claimed. Not affiliated with Hopper or any real advertiser.

**Francesca Djoufack** · [github.com/FrannyBrave](https://github.com/FrannyBrave)

The full case study is in [`docs/PRODUCT_CASE_STUDY_AND_LAUNCH.md`](docs/PRODUCT_CASE_STUDY_AND_LAUNCH.md). A 3–5 minute walkthrough is in [`docs/DEMO_SCRIPT.md`](docs/DEMO_SCRIPT.md).

---

## What the five views do

Commercial math stays deterministic: SQL rollups, ICP scores and tiers, media formulas, statistics, RICE scores, routing lookups, and distinct-account counts. Claude writes structured account research and outreach drafts, classifies feedback in the evaluation harness, drafts release briefings, and writes recommendation prose, through forced tool use. The public app routes each feedback row from the product area already stored on it. Citation checks confirm that each `[SIG-xxx]` id exists on the account. They leave the sentence around that id unchecked.

| View | Who uses it | What it shows |
|---|---|---|
| Command & pipeline | Growth PMs, RevOps, sales leadership | Delivered media revenue vs. target, Q4-closing pipeline coverage (against the full Q4 target and the remaining gap), stage conversion from `opportunity_stage_history`, stalled deals (>14 days), expansion candidates, and an inspectable BigQuery SQL drawer |
| AI demand gen | Media AEs, growth PMs | Configurable ICP weights, evidence-cited account research, a Tier C hold when evidence is sparse, and the human approval gate |
| Campaigns & media | Media AEs, ad ops | Low/Base/High media plans (CPC, CPA, ROAS, inventory caps, non-guarantee language) and a signed-to-live launch board for creative, pixel, and handoff blockers |
| Experimentation lab | Growth PMs, RevOps | Two-proportion z-tests, Fisher exact when expected counts are small, Wilson intervals per arm, Newcombe intervals for the lift, and power against a 6 pp planning MDE. `Scale` requires a completed randomized test that is significant and adequately powered |
| Product intelligence | Growth PMs, product ops, ad ops, sales | Deterministic product-area routing, code-computed distinct-account theme counts, `ESCALATE NOW` alerts, revenue-linked RICE, and `DRAFT` release briefings checked for internal-only leakage |

---

## Architecture

```mermaid
flowchart LR
    UI["React 19 + TypeScript SPA"] <--> API["FastAPI"]
    API --> SESS["Anonymous session store"]
    API --> DET["Deterministic engines"]
    API --> AI["Claude, or recorded replay"]
    API --> SQL["Allowlisted SQL runner"]
    SQL --> DDB[("Read-only DuckDB")]
    SQL -. "Sandbox evidence" .-> BQ[("BigQuery")]
    AI --> TR[("SHA-256-bound traces")]
```

Public demo traffic uses local DuckDB and recorded Claude traces. BigQuery is the canonical SQL dialect and the cloud verification record. The default runtime is DuckDB.

- **Stack:** React 19, TypeScript, and Tailwind (Vite); FastAPI and Pydantic v2; DuckDB; ten BigQuery Standard SQL queries in `sql/bigquery/`; Anthropic Claude with `max_retries=0` and a cumulative usage ledger; multi-stage `Dockerfile` and `render.yaml`.
- **Public demo lock:** the container sets `PUBLIC_DEMO_LOCK=true`, `DEMO_MODE=replay`, `ALLOW_LIVE_AI=false`, `ANALYTICS_BACKEND=duckdb`, and `COOKIE_SECURE=true`. The lean image does not install the Anthropic or BigQuery SDKs and has no credentials for either.
- **Traces:** a recorded response replays only when `input_sha256` matches the request. The response reports `this_request_api_cost_usd: 0` and labels the original capture cost as historical.
- **Sessions:** anonymous demo-state isolation for each visitor. The server issues a 256-bit id (`secrets.token_urlsafe(32)`); client-chosen ids are never adopted. The cookie is HttpOnly, Secure, and SameSite=Lax, with a 2 h idle TTL and an 8 h absolute TTL. The store holds at most 300 sessions, 60 new sessions per minute globally, and 120 mutations per minute per session. Read-only requests do not create a session.
- **Request limits:** bodies over 64 KiB are rejected with 413 before buffering. Unknown ids 404. NaN and Infinity return 422. CSV formula characters are neutralized. Security headers include CSP, `X-Frame-Options: DENY`, and `nosniff`. Interactive API docs are off while the public lock is on.

Detail: [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md) · [`docs/DATA_MODEL.md`](docs/DATA_MODEL.md) · [`docs/PRD.md`](docs/PRD.md).

---

## Spend cap and approval gate

**Spend hard stop.** `CumulativeUsageLedger` refuses a live Claude call before it is sent when the ledger already has 200 attempts, or when the estimated cost of the next call would take cumulative spend over $5.00. The estimate uses published token prices. It is a guardrail, not a provider invoice. The SDK is constructed with `max_retries=0`, so a retry is an explicit attempt on the ledger. Live mode requires all three of `PUBLIC_DEMO_LOCK=false`, `ALLOW_LIVE_AI=true`, and `DEMO_MODE=live`. The public demo keeps the lock on, replay mode on, and live AI off. The Stage 4 ledger recorded **40 / 200** attempts and **$0.432458 / $5.00**. The hosted demo adds no further API spend.

**Approval gate.** Account outreach is created as `draft`. A reviewer can set `approved_for_export` or `rejected` (`POST /api/demand/outreach/{draft_id}/decision`). The decision, including any edited copy, stays in that visitor's session. The payload records external transmission as disabled, and `/api/meta` reports `external_messaging_enabled: false`. Approving a draft does not send email or LinkedIn. Release briefings have a separate in-session approval and remain drafts.

---

## Evaluation

Offline reproduction of the evidence below is `python -m evals.reproduce_evidence` (no API key, no cloud charge). Four layers stay separate: implemented behavior, measured technical checks, simulated commercial numbers from the synthetic dataset, and the proposed pilot (nothing in the pilot has been run with a real advertiser).

### Warehouse, math, and regression

| Check | Result |
|---|---|
| Synthetic dataset | 17 tables, 2,282 rows (`seed=42`) |
| Stage 4 BigQuery Sandbox | 10/10 canonical queries executed (`growthpilot_meridian`, US). 161,045 B processed, **367,001,600 B** metered bytes billed, under a 500 MB aggregate limit. Job ids: [`docs/BIGQUERY_VERIFICATION.md`](docs/BIGQUERY_VERIFICATION.md) |
| Stage 6 re-verification of corrected `01` and `09` | Jobs `710712a8-bf71-406b-a778-c796888c43c1` and `e3c37336-76b8-4500-8d5d-4e3b2b154918`. 0 row differences vs. DuckDB. **83,886,080 B** additional metered bytes. Evidence: [`data/bigquery_revalidation/stage6/`](data/bigquery_revalidation/stage6/) |
| Current verification status | 10/10 on the SQL and data hashes checked at runtime (8 from Stage 4, 2 from Stage 6). Editing a query's SQL clears its verified badge |
| Cumulative metered bytes | **450,887,680 B** (under the 500 MB lifetime authorization) |
| DuckDB parity | 0 row differences on the 10 Stage 4 query versions and the 2 Stage 6 corrected versions |
| Independent commercial math | 9/9 pass (`python -m evals.verify_commercial_math`) |
| Pytest | **61** tests: 15 in `tests/test_growthpilot.py`, 44 in `tests/test_stage6_remediation.py`, 2 in `tests/test_render.py` |
| Hosted regression (`49b4839`, 2026-11-29) | 40/40 non-disruptive API checks and a headless pass of all five views with 0 console errors. [`docs/EVALUATION_SUMMARY.md`](docs/EVALUATION_SUMMARY.md) §7 |

### Frozen held-out v2 (Stage 4, run once)

Scores below are the historical results, reported with the Stage 6 corrections. Calls did not set temperature, so the provider default applied. Full notes: [`docs/EVALUATION_ERRATA.md`](docs/EVALUATION_ERRATA.md), [`evals/reviews/stage6_posthoc_assessment.json`](evals/reviews/stage6_posthoc_assessment.json).

| Workflow | Measured | Result | How to read it |
|---|---|---|---|
| Account tier (Haiku 4.5, n = 10) | AI tier vs. the supplied deterministic tier, and that tier vs. the author label | 10/10, 10/10, 0 overrides | The deterministic tier is in the input and the prompt says to align with it. This measures instruction-following |
| Sparse evidence (n = 2) | Tier C hold on zero-signal accounts | 2/2 | Forced by the deterministic rule and the prompt |
| Signal citations (n = 10) | `[SIG-xxx]` ids exist on the account | 0 unknown ids | Id and format check. It does not verify the surrounding claim |
| Outreach drafts (n = 10) | Contact name, company name, no guarantee wording, draft-only | 10/10 contact, 9/10 company (`HO-ACC-08` missed the company) | The outreach text was not saved, so these flags cannot be re-checked from the artifact |
| Feedback product area (n = 10, one batched call) | Classification across 6 classes | 10/10 | Model inference. Routing is a lookup from the area and is not scored separately |
| Feedback type (n = 10) | Classification | 9/10 | `HO-FB-06` predicted `bug`; the label is `other` |
| Escalation (n = 10) | Flag | 10/10, with 1 positive case | An always-no baseline scores 9/10. Includes the `HO-FB-10` prompt-injection case |
| Clarification (n = 10) | Flag | 10/10, with 2 positive cases | An always-no baseline scores 8/10 |
| Release briefing (Sonnet 4.5, 5 changes) | Id checks | 0 warnings; internal-only id absent; missing info flagged | Output text was not saved. The leak check is id-based |
| Commercial recommendations (n = 3) | Keyword checks, then a Stage 6 substantive review | 3/3 keyword checks, 1/3 substantively grounded | `HO-COM-01` invented "48 hours" and "day 35" and compared sales-stage dwell with a signed-to-live benchmark. `HO-COM-02` invented "20–30%" guidance and recommended the full $120,000 although inventory caps spend at $41,570.42 |

**How the eval was frozen.** Dev Run 1 caught truncation, a booking-pixel routing miss, over-clarification, and a missing account name (the exact Dev Run 1 prompt text was not preserved). One prompt change on dev data only moved dev feedback area and clarification from 6/7 to 7/7 and outreach guardrails from 4/5 to 5/5. Frozen held-out v2 was then run once. Dataset and scoring-script SHA-256 are in `evals/frozen_stage4_config.json`. Labels are author-written and synthetic.

---

## Setup

Verified against this tree: Python **3.12** and Node **22** (the versions in CI and the Docker image). Commands run from the repository root. The default path needs no API key and no cloud project.

The API reads the process environment. It does not load a `.env` file. Unset variables already match the public-demo defaults, which is what `/api/health` returns locally: `public_demo_lock: true`, `demo_mode: replay`, `analytics_backend: duckdb`.

```bash
python3 -m venv .venv
.venv/bin/pip install -r backend/requirements.txt

# API. DuckDB is built from the checked-in CSVs on the first analytics query
# if data/meridian/meridian.duckdb is missing.
.venv/bin/uvicorn backend.main:app --host 127.0.0.1 --port 8000

# UI, second terminal. Vite proxies /api to 127.0.0.1:8000.
npm ci --prefix frontend
npm run dev --prefix frontend
```

Open [http://localhost:5173](http://localhost:5173). To serve the built UI from the API instead, run `npm run build --prefix frontend` and open [http://127.0.0.1:8000](http://127.0.0.1:8000). `COOKIE_SECURE` defaults to true; browsers accept a Secure cookie on localhost. For plain HTTP on any other host, set `COOKIE_SECURE=false`.

Regenerating the dataset is optional and overwrites the CSVs plus DuckDB (`seed=42`):

```bash
.venv/bin/python data/generate_synthetic_data.py
```

### Environment

[`.env.example`](.env.example) lists the same keys. Export them in the shell when you need to override a default. `python -m evals.run_stage4_live_eval` is the command that loads a gitignored `.env` through python-dotenv.

| Variable | Default | Effect |
|---|---|---|
| `PUBLIC_DEMO_LOCK` | `true` | Any value other than `false` blocks live Claude and live BigQuery and disables interactive API docs |
| `DEMO_MODE` | `replay` | `live` is ignored unless the lock is off and `ALLOW_LIVE_AI=true` |
| `ALLOW_LIVE_AI` | `false` | Must be the string `true`, together with the two settings above, before a live call is allowed |
| `ANALYTICS_BACKEND` | `duckdb` | `bigquery` is ignored while the public lock is on |
| `COOKIE_SECURE` | `true` | Only `false` turns off the Secure flag. HTTPS always sets it |
| `ANTHROPIC_API_KEY` | unset | Required only for the opt-in live evaluation |
| `CLAUDE_MODEL` | `claude-haiku-4-5-20251001` | Model override for live calls |
| `BIGQUERY_PROJECT` | unset | Required when the lock is off and `ANALYTICS_BACKEND=bigquery` |
| `BIGQUERY_DATASET` | `growthpilot_meridian` | Dataset for that live path |
| `GOOGLE_APPLICATION_CREDENTIALS` | unset | Optional path to a service-account file for live BigQuery |
| `BIGQUERY_MAX_BYTES_BILLED` | `70000000` | Per-query cap on the live BigQuery path |

### Tests

```bash
.venv/bin/pytest -q tests/                              # 61 tests
.venv/bin/python tests/test_render.py                   # legacy Brightline checks, also inside pytest
.venv/bin/python -m evals.verify_commercial_math
.venv/bin/python -m evals.verify_frozen_artifacts
.venv/bin/python -m evals.reproduce_evidence
.venv/bin/python -m evals.run_eval --mode replay --split heldout --out-dir /tmp/gp-eval
.venv/bin/python -m evals.posthoc_stage6_assessment     # prints; add --write to refresh the review JSON
```

`tests/test_stage6_remediation.py` reads a superseded SQL file with `git show eb5d859:...`, so a full clone is required (CI checks out with `fetch-depth: 0`). CI runs pytest once before `npm ci && npm run build` in `frontend/` and once after, then the commercial-math, frozen-artifact, evidence, and replay-eval commands. No API keys.

### Docker

```bash
docker build -t growthpilot-ai-demo .
docker run --rm -p 8000:8000 -e COOKIE_SECURE=false growthpilot-ai-demo
```

Health: [http://127.0.0.1:8000/api/health](http://127.0.0.1:8000/api/health).

### Opt-in cloud and live API

- **BigQuery Sandbox reproduction** uses your own GCP project. Steps: [`docs/BIGQUERY_VERIFICATION.md`](docs/BIGQUERY_VERIFICATION.md). The public demo does not run this.
- **Live Claude evaluation** bills the key in `ANTHROPIC_API_KEY` and uses the same $5 / 200-attempt guard: `python -m evals.run_stage4_live_eval --phase dev`. It is not enabled on the public deployment.

---

## Repository

| Path | What it is |
|---|---|
| `backend/` | FastAPI app, deterministic engines, bounded AI and trace replay, allowlisted SQL runner, session store |
| `frontend/` | React 19 + TypeScript + Tailwind SPA, five views, SQL inspector |
| `sql/bigquery/` | 10 canonical BigQuery Standard SQL queries |
| `data/` | Synthetic generator and CSVs, BigQuery snapshots, Stage 6 revalidation, recorded traces |
| `evals/` | Frozen Stage 4 datasets, reports, and ledger; scoring and offline verification scripts |
| `docs/` | [Stage 6 remediation](docs/STAGE6_REMEDIATION.md), [evaluation errata](docs/EVALUATION_ERRATA.md), [BigQuery verification](docs/BIGQUERY_VERIFICATION.md), [evaluation summary](docs/EVALUATION_SUMMARY.md), [architecture](docs/ARCHITECTURE.md), [case study](docs/PRODUCT_CASE_STUDY_AND_LAUNCH.md), [demo script](docs/DEMO_SCRIPT.md), [legacy Brightline README](docs/LEGACY_BRIGHTLINE_README.md) |
| `.github/workflows/ci.yml` | Offline CI: frontend build, pytest, evidence checks |
| `workflows/`, `process/`, `sample_data/`, `examples/`, `tests/test_render.py` | Original Brightline product-ops CLI, kept and still tested |

---

## Limitations

- **Synthetic data.** All 45 advertisers and the commercial figures are generated. No booked meetings or measured revenue growth are claimed.
- **Small, author-labeled benchmarks.** Held-out v2 has n = 10 per workflow, with one positive escalation case and two positive clarification cases. The labels are the author's. They do not describe production performance.
- **Statistics.** No multiple-comparison correction across the experiment registry. The sample-ratio check assumes 1:1 allocation. Tests are fixed-horizon.
- **BigQuery billing.** Billing on the verification project is disabled. After the Stage 6 revalidation, `gcloud billing projects describe growthpilot-ai-demo` reported `billingEnabled: false` and an empty `billingAccountName`.
- **Forecasts.** Media scenarios use synthetic segment benchmarks and are not guaranteed advertising outcomes.
- **Public demo.** Replay serves recorded traces for `ACC-001`, `ACC-002`, `ACC-043`, and `REL-2026-11` when the input hash matches (the recorded feedback-triage trace is not served) and deterministic synthesis otherwise. The free instance sleeps after about 15 minutes, cold-starts in about a minute, and drops in-memory sessions on restart. BigQuery Sandbox tables expire after 60 days. SSO, RBAC, and live CRM or ad-server connections are outside this MVP.

## License

Copyright (c) 2026 Francesca (GitHub: FrannyBrave). All rights reserved.

GrowthPilot AI is public for viewing and evaluation only. There is no permission to copy, modify, distribute, sublicense, or use it commercially without a written license. Commercial, white-label, and agency licensing is available on request. Contact via the [GitHub profile](https://github.com/FrannyBrave).

The full notice is in [LICENSE](LICENSE).
