# AI Taxonomy — Case Studies from Public Company Use Cases

> Applying publicly disclosed AI use cases to the taxonomy (defined by the
> **requirements the use case places on the company**), to test whether the
> buckets hold up in the real world — and what real failures teach us about our
> failure modes.

**Method.** Cases were selected because they are *publicly disclosed* and
attributable to a named company. A `[verify]` marker means the claim is widely
reported but the specific source was not re-fetched while writing this document.
Confirmed primary sources are listed at the bottom. Verdicts: ✅ fits ·
⚠️ partial/stress · ❌ reveals a gap.

---

## 1. Case map

| Company / use case | Bucket | Verdict | Cost driver validated | Failure mode shown |
|---|---|---|---|---|
| Rolls-Royce TotalCare (engine monitoring) | 1 | ✅ | data→decision bridge | — |
| Airbus Skywise (open aviation analytics) | 1 | ✅ | data foundation | — |
| Walmart demand forecasting | 1 | ✅ | data foundation | — |
| Netflix recommendations | 1 | ✅ | data foundation + decision layer | — |
| **IBM Watson Health** (failure) | 1 | ⚠️ | data availability | **F1: bad data infrastructure** |
| **Zillow Offers** (failure) | 1 | ❌ | decision layer | **gap: decision overreach / trust** |
| JP Morgan COiN (contract review) | 2 | ✅ | process definition + integration | — |
| Klarna AI assistant (CS automation) | 2 | ✅ | integration + guardrails | — |
| Siemens invoice/document automation | 2 | ✅ | process definition + integration | — |
| Salesforce Agentforce (agentic platform) | 2 | ✅ | integration + governance | — |
| **Air Canada chatbot** (failure) | 2 | ⚠️ | governance | **gap: process defined but not enforced at the action layer** |
| **RPA initiatives** (failure/struggle) | 2 | ✅ | process definition | **F2: no clearly defined process** |
| Waymo One (autonomous ride-hailing) | 3 | ✅ | robustness + edge engineering | — |
| Tesla Autopilot / FSD | 3 | ⚠️ | robustness/safety | **gap: field robustness/safety** |
| John Deere See & Spray / autonomous tractor | 3 | ✅ | edge efficiency + robustness | — |
| Caterpillar autonomous mining trucks | 3 | ✅ | edge engineering + safety | — |
| Mobileye (ADAS/edge compute) | 3 | ✅ | computational efficiency on edge | — |
| **Amazon Just Walk Out** (retreat) | 3 | ✅ | edge cost | **F3: computational restraints on edge** |

---

## 2. Bucket 1 — Analytics: *predict, then decide*

### Rolls-Royce TotalCare (success)
Rolls-Royce sells jet engines under "power-by-the-hour" contracts where it
retains ownership and monitors the fleet remotely, using sensor data to predict
maintenance needs before failure. This is the archetypal analytics requirement:
a **data foundation** (engine telemetry flowing into R-R) plus a
**data→decision bridge** (maintenance decisions taken on predicted health).
`[verify]` — Rolls-Royce public materials.

### Airbus Skywise (success)
An open aviation data platform: airlines bring their operational data together
for predictive maintenance and reliability analytics. Success depends on the
**data foundation** (standardised data sharing) before any modelling happens —
exactly the bucket-1 cost driver. `[verify]` — Airbus public materials.

### Walmart demand forecasting (success)
Walmart has long run demand forecasting at SKU/store scale. The published
narrative emphasises data plumbing (point-of-sale, weather, inventory) feeding
forecast models — i.e. the bottleneck is **clean, integrated data**, not model
sophistication. `[verify]` — Walmart executive talks.

### Netflix recommendations (success)
A consumer analytics case, but the lesson transfers: Netflix Tech Blog documents
how **data pipelines and candidate-generation** dominate, and the models sit
behind a **decision layer** (the UI/ranking you actually see). A clean example
that "predict" is upstream of "decide". `[verify]` — Netflix Tech Blog.

### IBM Watson Health (failure) — maps to **F1**
Publicly, Watson for Oncology struggled to gain clinician trust and was sold off
in 2022. The reported root causes are **data availability/quality** (learning
from a small set of curated cases, not the full clinical corpus) and clinical
workflow integration. This aligns with **F1: bad data infrastructure** — you
cannot buy your way out of a data problem with a better model.

### Zillow Offers (failure) — reveals a **gap**
Zillow's algorithm-driven home buying was shut down in late 2021 after large
losses; Zillow publicly attributed the failure to its inability to forecast
home prices accurately enough. Note what this is **not**: not F1 (data was
plentiful), not F2/F3. It is a *decision-layer* failure — a model used to take
high-stakes, high-volume automated *actions* without an error tolerance /
escalation path. It suggests an additional bucket-1 failure mode:
**"decision overreach — the model acts (not just informs) without guardrails."**
`[verify]` — Zillow Q3 2021 shareholder letter.

---

## 3. Bucket 2 — Automation: *do the tedious thing, correctly, at scale*

### JP Morgan COiN (success)
In 2017 JPMorgan reported a contract-intelligence tool that reviewed ~12,000
commercial loan agreements in seconds — work previously requiring ~360,000
lawyer-hours. The value came from a **clearly defined, standardised process**
(contract clauses) plus **integration** with the document estate. `[verify]` —
widely reported, 2017.

### Klarna AI assistant (success) — **confirmed primary source**
Klarna's press release (Feb 27, 2024): 2.3M conversations in the first month,
two-thirds of all customer-service chats, doing the work of ~700 agents, CSAT
"on par" with humans, 25% drop in repeat inquiries, ~$40M profit improvement,
24/7 across 23 markets. This is bucket 2 at scale: the hard parts were
**integration** (refunds, returns, disputes against the live system) and
**guardrails** (humans still available; resolution accuracy monitored).

### Siemens invoice/document automation (success)
Siemens has publicly discussed automating internal invoice and document
processing. The pattern mirrors our `02-llm-automation` example: standardise the
process, integrate with the ERP, keep validation and human review. `[verify]` —
Siemens press/public talks.

### Salesforce Agentforce (success)
Agentforce (announced 2024) is an enterprise platform for deploying autonomous
agents into customer workflows. The company requirement it exposes is bucket 2's
full stack: **integration** with CRM/data, **governance** (permissioning,
sharing) and **change management** (customers redesigning processes around
agents). `[verify]` — Salesforce press.

### Air Canada chatbot (failure) — reveals a **gap / refinement to F2**
In 2024 a Canadian tribunal held Air Canada liable for its chatbot promising a
bereavement-fare refund the airline's actual policy didn't allow. The process
*was* defined; the bot just didn't honour it. So this is not the plain **F2
"no defined process"** — it is *process defined but **not enforced at the
action layer** (no policy guardrail on the agent)*. Refinement: bucket 2's
governance requirement is the real boundary between useful automation and
liability. `[verify]` — CBC/Reuters coverage, Feb 2024.

### RPA initiatives (failure) — maps to **F2**
Industry studies consistently report a large share of robotic-process-automation
programmes stagnate or fail; the most-cited root cause is **attempting to
automate undocumented or unstable processes**. This is the cleanest real-world
match for **F2: no clearly defined process** — exactly the failure mode we
wrote down.

---

## 4. Bucket 3 — AI as a product: *the model is the feature*

### Waymo One (success) — **confirmed primary source**
Waymo's own press page describes the world's first fully autonomous ride-hailing
service, operating in Phoenix, San Francisco and Los Angeles, with published
safety research. This is bucket 3 in its purest form: the model *is* the
product, and the company requirements are **edge engineering, robustness and
safety** (sensor stack, disengagement/monitoring, safety case).

### Tesla Autopilot / FSD (partial / stress)
The most ambitious consumer deployment of real-time driving AI. It validates
bucket 3 but stresses the **robustness/safety** requirement harder than the
compute requirement: the product shipped in stages with driver monitoring,
safety recalls and regulatory scrutiny. It suggests bucket 3 may need a second
failure mode alongside compute (see section 6). `[verify]` — Tesla public
disclosures.

### John Deere See & Spray / autonomous tractor (success)
Computer vision that targets herbicide only where weeds are — an edge vision
product with hard **latency and power** constraints running on farm equipment.
Publicly marketed. Validates **computational efficiency + robustness on edge**.
`[verify]` — Deere & Co. public materials.

### Caterpillar autonomous mining trucks (success)
Hundreds of autonomous haul trucks operate in real mines (e.g., Rio Tinto's
fleet). Safety-critical, real-time, on rugged edge hardware — the definition of
bucket 3's requirement set. `[verify]` — Caterpillar / miner disclosures.

### Mobileye (success)
Ships ADAS/autonomy silicon and vision models into hundreds of car models.
The whole business is an argument that **efficiency and robustness on edge
hardware** is a first-order product requirement, not a tuning detail. `[verify]`
— Mobileye public materials.

### Amazon Just Walk Out (retreat) — maps to **F3**
In 2024 Amazon removed Just Walk Out vision-based checkout from many of its
stores in favour of Dash Carts; reporting attributes this largely to the **cost
and complexity of the ceiling-mounted vision stack** (computational load,
hardware footprint) versus simpler alternatives. This is the most direct
real-world instance of **F3: computational restraints on edge**. `[verify]` —
industry press, April 2024.

---

## 5. Failure-mode comparison

| Real failure | Our failure mode | Aligns? | Lesson |
|---|---|---|---|
| IBM Watson Health | F1 — bad data infrastructure | ✅ | Data availability is the analytics killer; models don't fix data. |
| Zillow Offers | F1/F2/F3? | ❌ **no** | Missing a bucket-1 failure mode: **decision overreach** (acting on predictions without guardrails). |
| RPA programmes | F2 — no clearly defined process | ✅ | Standardise before you automate — confirmed by industry data. |
| Air Canada chatbot | F2 | ⚠️ partial | Refine F2: process must be **enforced at the action layer**, not just defined. |
| Amazon Just Walk Out | F3 — computational restraints on edge | ✅ | Edge cost is a real product killer, confirmed. |
| Tesla FSD (scrutiny) | F3 | ⚠️ partial | Bucket 3 also fails on **field robustness/safety**, not only compute. |
| GE Predix / Siemens MindSphere | any? | ❌ **no** | Cross-cutting **integration & adoption gap** — platforms built but not adopted into operations. |

**The taxonomy's failure modes are mostly confirmed, with two clear gaps and
one refinement:**

1. **New — bucket 1: "decision overreach."** The model informs decisions that
   *execute autonomously* (buy a house, auto-pay) without an error budget or
   escalation. Zillow is the poster child; it is distinct from "bad data
   infrastructure."
2. **New — cross-cutting: "integration & adoption gap."** Building the model is
   not the hard part; getting it used inside operations is (GE Predix, MindSphere,
   Watson's workflow problem). This is especially the failure mode of
   *platform/hybrid* (bucket 1+3) offerings.
3. **Refine — bucket 2:** split F2 into *"process not defined"* (RPA) and
   *"process defined but not enforced at the action layer"* (Air Canada chatbot)
   — the latter is a **governance/guardrail** failure.
4. **Refine — bucket 3:** add *"field robustness & safety"* as a sibling of
   F3 compute (Tesla FSD).

These are candidates for the taxonomy, not laws — but every one of them is
sponsored by a real, public failure.

---

## 6. What the taxonomy handled well

- **Every success case mapped cleanly to a bucket**, and no success case
  required a new bucket — the three archetypes are sufficient for the wins.
- **Hybrid tasks predicted by the overlap rule are real:** GE Predix /
  MindSphere (1+3), Watson (1 with a 2-flavoured integration problem), edge
  predictive maintenance (1+3). In each case the company *did* need the union of
  both capability sets.
- **The cost drivers predicted the failure modes**: automation died on process
  definition (RPA), analytics on data (Watson), product on edge cost (Just Walk
  Out) — each maps to the cost driver we already assigned to its bucket.

---

## 7. Sources & verification

**Confirmed by direct fetch while writing this document:**
- Klarna AI assistant press release (Feb 27, 2024): klarna.com/international/press/klarna-ai-assistant-handles-two-thirds-of-customer-service-chats-in-its-first-month
- Waymo press/media page (first fully autonomous ride-hailing service; Phoenix, SF, LA): waymo.com/press

**Publicly reported but not re-fetched here (`[verify]` before reuse):**
- Zillow Offers wind-down (Zillow Q3 2021 shareholder letter, Nov 2021)
- JPMorgan COiN contract intelligence (2017 press coverage)
- Air Canada chatbot liability (CBC/Reuters, Feb 2024)
- Amazon Just Walk Out / Dash Cart store changes (industry press, 2024)
- GE Predix investment/adoption reporting (MIT Technology Review 2016; later analyses)
- IBM Watson Health divestiture (2022 press coverage)
- Rolls-Royce TotalCare, Airbus Skywise, Walmart forecasting, Netflix Tech Blog,
  John Deere See & Spray, Caterpillar autonomous trucks, Mobileye, Salesforce
  Agentforce, Tesla FSD — all public company materials / major press.

> Note: some news sites block automated fetching, so the `[verify]` items above
> are presented from memory of widely-reported facts. Please confirm against the
> primary source before citing externally.
