# A Taxonomy of AI Use Cases for Industrial Companies

> A taxonomy of AI use cases for industrial companies, defined by the
> **requirements the use case places on the company** — not by the task itself.
> Each bucket cleanly separates the *company demands*; when tasks overlap, so do
> the requirements. Change management and adoption — getting people and processes
> to act on the capability — are deliberately out of scope: they cut across every
> bucket and do not help tell one bucket from another.

## Why Requirements, not Tasks

A company rarely needs to "classify tasks" — it needs to *build capabilities*.
Defining the taxonomy by company requirements makes it stable and actionable:

- Each bucket names what you must build, staff and operate.
- Each bucket has a distinct **cost driver** (where the money and the hard
  problems actually go).
- The requirement sets are largely **additive**, so hybrid use cases are easy to
  reason about: a task that overlaps two buckets demands the union of both
  capability sets.

---

## The three Buckets

### Bucket 1 — Analytics: *predict, then decide*

Predictive models turn structured data into insight that drives decisions
(forecasting, churn, pricing, predictive maintenance, quality analytics).

**The company must have**
- **Data foundation** — ingestion, data quality, lineage, warehousing/lakehouse, feature store
- **Analytical engineering** — reproducible training, evaluation, model registry (a strong pre-trained model can shrink this to prompt/fine-tuning engineering)
- **Decision layer** — dashboards/alerts, KPIs
- **Model ops** — drift monitoring, retraining cadence

**Roles:** data engineers, data scientists, analysts, BI.

**Cost drivers & typical failure modes:** bad data infrastructure — no clean data flow means no trustworthy predictions, whatever the model.

**Example in this repo:** [`01-predictive-maintenance/`](01-predictive-maintenance/) — sensor-fleet RUL prediction: efficacy-first TCN (deep, cloud) vs RandomForest baseline → ONNX → online API + batch scorer.

### Bucket 2 — Automation: *do the tedious thing, correctly, at scale*

Automation systems (LLMs and rules) take well-defined, repetitive, high-volume
work off people's plates — and take an action in a workflow (invoice
processing, support triage, document routing).

**The company must have**
- **Well-defined workflows & processes** — automation only works on defined
  processes; standardize first (scattered legacy documentation is a blocker,
  not a nuisance). LLMs tolerate semi-standardized processes, so in practice
  you must standardize enough to *evaluate* the output rather than to run it.
- **Integration capabilities & infrastructure** — connectors, APIs, queues,
  idempotency, workflow observability — plus the runtime to run models,
  including **hosting your own LLM** when data privacy requires it
- **Governance & observability of models/agents** — schema enforcement,
  deterministic validation, human-in-the-loop, audit trails, tracing/monitoring

**Roles:** AI engineers, integration/backend engineers, process owners, compliance.

**Cost drivers & typical failure modes:** integration/ guardrails (the model is the cheap part) + there is no clearly defined process to automate (e.g. legacy documentation scattered across a hundred places) — you must standardize before you automate.

**Example in this repo:** [`02-llm-automation/`](02-llm-automation/) — invoice processing with a small open-source LLM, guardrails and human-in-the-loop.

\* Agentic AI (multi-step, tool-using agents) is an *autonomy extension* of this bucket — same cost driver, amplified, plus tool/action safety, trajectory evaluation and cost/runaway control.

### Bucket 3 — AI as a product: *the model is the feature*

The model lives inside a product and enables new functionality for end-users in
the real world (self-driving, quality inspection on the line, embedded
assistants). It usually runs live, often on the edge.

**The company must have**
- **Model optimization engineering** — quantization, pruning, ONNX/TFLite, latency/power budgets
- **Real-time / edge engineering** — deployment to devices, OTA updates, versioning, rollback
- **Robustness & safety** — edge-case/adversarial testing, graceful degradation, field monitoring, safety cases
- **Domain data ops** — collecting and annotating data *where the product lives*
- **Cross-functional product org** — hardware/software co-design, product management

**Roles:** ML engineers, electrical engineers, product managers, QA/safety.

**Cost drivers & typical failure modes:** computational restraints on edge — the model doesn't fit the device's latency, power or memory budget. And if it does, it's performance does not justify the engineering costs.

**Example in this repo:** [`03-quality-inspection/`](03-quality-inspection/) — steel-defect classification shipped as a product: ONNX API + web UI + prediction telemetry.

---

## Real World Use Cases

### Rolls Royce

Public documents point to four Rolls-Royce use cases spanning every bucket — a reminder that the taxonomy is per-use-case, not per-company. All sources: https://www.microsoft.com/en/customers/story/23201-rolls-royce-azure-databricks, https://ukstories.microsoft.com/features/rolls-royce-using-ai-agents-to-help-keep-more-aircraft-flying-for-longer/, https://www.rolls-royce.com/media/our-stories/discover/2017/totalcare.aspx

- **TotalCare (Analytics)** — sensor-driven predictive maintenance against digital twins, sold as an outcome-based contract. Maps to Bucket 1's data foundation → decision bridge; data access/quality is the named challenge, so it validates F1. Its worst setbacks (Trent 1000, COVID £1.1bn charge) were not AI-caused.
- **Engine design (Automation)** — an LLM explores design parameters across centralized documentation, turning years-long manual design into hours. Maps to Bucket 2: knowledge synthesis and component selection, with integration/centralization as the cost driver; a strong pre-trained model shrinks analytical engineering to near zero.
- **Turbine blade inspection (Analytics)** — a purpose-built defect-detection model (vibration + generative AI) triages ~2M cooling holes/month; inspectors act on its output. Classic Bucket 1 analytics chain, with data abundance as the enabler.
- **Optimiser (Automation, agentic)** — a multi-agent system continuously re-plans maintenance across engines, workscope, facilities and suppliers, under human oversight. Maps to Bucket 2's agentic extension: well-defined process, integration (40+ business systems moved to Azure — the dominant cost driver), governance.

### Airbus

Public documents point to one Analytics use case for Airbus: **Skywise**, a Palantir Foundry data lake where airlines share operational data for free platform access and buy predictive maintenance on top (https://www.airbus.com/en/newsroom/stories/2026-04-with-skywise-airbus-is-re-imagining-the-digital-sky).

- **Skywise (Analytics)** — easyJet's evidence shows validated algorithms flagging component drift to expert-run control centres: classic Bucket 1 (data foundation is the moat and cost driver; decision-support, not workflow automation). It stays Analytics despite being sold as a product (S.Predictive Maintenance+, S.FP+): the model runs in the cloud, not on the aircraft, so no Bucket 3 edge requirements apply. The adoption lag (connected ≠ acting) is a cross-bucket change-management issue, not a taxonomy stress. Sources: https://www.iata.org/contentassets/3f8981eb437e4e16808639bc9d19d5c7/mcc202_day01_1115-1135_smart-use-of-tech-to-reduce-mtc-costs_easyjet_sidhu.pdf, https://ngstage.aviationweek.com/mro/whats-holding-back-predictive-maintenance

### IBM

**Watson for Oncology (Analytics)** — a clinical decision-support system which recommends treatment plans and the clinician decides. The flagship claims from IBM did not hold up: leaked internal slides cited "unsafe and incorrect treatment recommendations" (https://www.statnews.com/2018/07/25/ibm-watson-recommended-unsafe-incorrect-treatments/, free summary: https://www.beckershospitalreview.com/healthcare-information-technology/ibm-s-watson-recommended-unsafe-and-incorrect-cancer-treatments-stat-report-finds/), with training on a few hypothetical cases and specialist preferences rather than real patient data. Watson fits neatly into bucket 1 — predict, then decide: patient data in, treatment recommendation out, clinician decides. No autonomous action (not bucket 2) and no edge/device deployment (not bucket 3); it is cloud decision-support.

- **Validates F1 (bad data infrastructure):** the training-data story is the cleanest public confirmation that models don't fix data.
- **Shows the cross-bucket adoption gap:** IBM sold the unit in 2022 after struggling to integrate the Merge/Truven acquisitions (https://techcrunch.com/2022/01/21/francisco-partners-scoops-up-remains-of-ibms-watson-health-unit).
- **Caveat:** failure evidence is largely journalism/leaked docs; the peer-reviewed record shows high concordance but no outcome evidence.

### Air Canada

**Support Q&A chatbot (Automation)** — an LLM-based customer-facing chatbot on the airline's website; workflow automation of support, not analytics or a product.

**What it is and its purpose.** The chatbot answered customer questions about airline policy, i.e. the tedious, high-volume support work bucket 2 exists to automate. A customer asked whether a bereavement-fare refund could be claimed retroactively.

**How it maps.** Pure bucket 2 — well-defined process (a published policy), a support workflow, and the hard part is *governance*: the model is cheap, the guardrail is what failed. No analytics (bucket 1) or edge product (bucket 3) requirements.

**Why it failed.**
- **The model was ungrounded:** it produced an answer that disagreed with the source of truth (the policy page) and no mechanism caught the discrepancy.
- **The governance layer was absent:** the failure was not the model being wrong per se, but the absence of the "deterministic validation / audit trails / human-in-the-loop" requirement — nothing verified the bot's answer against policy before it reached the customer.

---

## Individual Project Details

### Quickstart (each project)

```bash
# Project 1 - predictive maintenance
cd 01-predictive-maintenance
uv sync
uv run python -m src.data.prepare
uv run python -m src.models.baseline         # (optional) baseline comparison
uv run python -m src.models.engine.train \
  --config src/models/engine/config/rul_tcn.yaml
uv run uvicorn src.serving.app:app --reload        # POST /predict

# Project 2 - invoice automation (needs Ollama)
cd 02-llm-automation
uv sync
uv run uvicorn src.serving.app:app --reload        # POST /invoices/process
# or: docker compose -f infra/docker-compose.yml up --build

# Project 3 - defect inspection
cd 03-quality-inspection
uv sync
uv run python -m src.data.synthetic --per-class 150
uv run python -m src.models.train --epochs 12
uv run uvicorn src.serving.app:app --reload        # web UI on :8000
```

Every project also ships a `docker compose` deployment and its own `README`.

### What's inside each project

Each project follows the same layout so the arc42/C4/ADR story is comparable:

```
<project>/
├── docs/
│   ├── arc42.md          # full arc42 doc with C4 diagrams (mermaid)
│   └── adr/              # numbered ADRs capturing the trade-offs
├── src/                  # data, features, models, serving
├── infra/                # docker-compose.yml, schema.sql
├── tests/                # pytest suite (uv run pytest)
├── pyproject.toml        # uv-managed dependencies (+ uv.lock)
└── README.md             # how to run end-to-end
```
What happened

In November 2022, Moffatt booked a flight after his grandmother's death. The chatbot told him he could get a partial refund under the bereavement policy if he applied within 90 days. law360 CBS News
He later learned from Air Canada employees that retroactive applications weren't permitted. The tribunal also noted an inconsistency between the chatbot and the airline's own webpage. thesedonaconference
The tribunal ordered Air Canada to pay a total of $812 CAD, including damages, prejudgment interest and fees. The damages were the difference between what he paid and a discounted bereavement fare. foxbusiness mondaq

How the AI was integrated

It was a customer-facing Q&A chatbot on the airline's website, i.e. workflow automation of support rather than analytics or a product. This is a different category from your Rolls-Royce classification.
The architecture is not established. One commentary notes that Moffatt used it in 2022, before ChatGPT. The MIT AI Incident Database describes it as an LLM-based chatbot that fabricated the rules, but that is the database's characterization, not something the tribunal found. I'd treat "hallucination" as a plausible but unverified label. techhq airisk.mit.edu
An Air Canada executive told the Globe and Mail that the initial AI investment was much higher than the cost of paying workers to handle simple queries (as relayed by Ars Technica via downes.ca). That is a useful data point for the business-case side. downes

Failure modes

Ungrounded or inconsistent answers. The bot's answer contradicted the airline's own policy page. The tribunal found Air Canada did not take reasonable care to ensure its chatbot was accurate. thesedonaconference
No accountability design. Air Canada argued, in effect, that the chatbot was a separate legal entity responsible for its own actions. The tribunal rejected this: the chatbot is just part of the website. Air Canada owed a duty of care and could not separate itself from the chatbot. skift americanbar
Missing escalation or verification. The tribunal expected users to cross-check pages themselves, and it rejected that expectation: Moffatt couldn't be expected to know which section of the webpage was accurate and which wasn't. law360

Outcome

The immediate cost was tiny, but the precedent mattered: companies remain liable for what their AI tools say, although the authors note it is a tribunal decision, not a court ruling. americanbar
Air Canada reportedly removed the chatbot soon afterwards but still uses other AI tools for customer service. Sources mostly say it "appeared" to be disabled, so I'd phrase it cautiously. san

Sources for your list

The decision itself: Moffatt v. Air Canada, 2024 BCCRT 149 (copy on the Sedona Conference site)
Business Law Today (ABA), Feb 2024
McCarthy Tétrault / Barry Sookman analysis
Ars Technica (via downes.ca) for the executive's cost remarks
MIT AI Incident Database, entry 639

Do you want me to pull the primary decision (paragraphs 27-32 on liability) for a closer read of the reasoning?