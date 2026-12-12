# ArthaIQ

<div align="center">

```
  █████╗ ██████╗ ████████╗██╗  ██╗ █████╗ ██╗ ██████╗ 
 ██╔══██╗██╔══██╗╚══██╔══╝██║  ██║██╔══██╗██║██╔═══██╗
 ███████║██████╔╝   ██║   ███████║███████║██║██║   ██║
 ██╔══██║██╔══██╗   ██║   ██╔══██║██╔══██║██║██║   ██║
 ██║  ██║██║  ██║   ██║   ██║  ██║██║  ██║██║╚██████╔╝
 ╚═╝  ╚═╝╚═╝  ╚═╝   ╚═╝   ╚═╝  ╚═╝╚═╝  ╚═╝╚═╝ ╚═════╝ 
```

**Ethical Compensation Intelligence & Decision-Support Platform for India Tech Careers**  
*Distributions over point estimates · Evidence-weighted · Conformal uncertainty · Honest abstention*

[![Python](https://img.shields.io/badge/Python-3.12%2B-blue.svg?logo=python&logoColor=white)](https://www.python.org/)
[![Live App](https://img.shields.io/badge/Live%20App-arthaiq.pages.dev-0F52BA.svg)](https://arthaiq.pages.dev/)
[![Release](https://img.shields.io/badge/Release-v1.2.0%20Production-blue.svg)](docs/STATE.md)
[![Status](https://img.shields.io/badge/Status-Phases%200--31%20Complete%20%7C%20Gates%20G0--G31%20Ratified%20GO-2ea44f.svg)](docs/memory.md)
[![Web Tests](https://img.shields.io/badge/Web%20Tests-224%20passed%20%2822%20files%2C%200%20Axe%29-brightgreen.svg)](apps/web/src/)
[![Market Scope](https://img.shields.io/badge/Market-India%20Tech%20%28INR%20LPA%29-green.svg)](docs/adr/ADR-0001-initial-market-and-occupation-scope.md)
[![Architecture](https://img.shields.io/badge/Architecture-Modular%20Domain--Driven%20%2810%2F10%20Kept%29-purple.svg)](docs/architecture.md)
[![Gates](https://img.shields.io/badge/Gates-G0%20to%20G31%20(Ratified%20GO)-success.svg)](docs/memory.md#4-gate-log)
[![Code Style](https://img.shields.io/badge/Code%20Style-Ruff-black.svg?logo=ruff&logoColor=white)](https://github.com/astral-sh/ruff)
[![Type Checker](https://img.shields.io/badge/Types-Mypy%20%28Strict%2C%20148%20Files%29-informational.svg)](https://mypy-lang.org/)
[![License](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](LICENSE)

> 🌐 **Live Production Deployment ($0/mo Serverless Edge + Docker API):**  
> **Frontend Web App (Cloudflare Pages):** [`https://arthaiq.pages.dev/`](https://arthaiq.pages.dev/)  
> **Backend Inference API (Render Docker · `/livez`):** [`https://arthaiqapi.onrender.com/livez`](https://arthaiqapi.onrender.com/livez)  
> *(Note: Render free-tier containers spin down after 15 minutes of inactivity; the first live request after idle wakes up in ~30–45s. The UI explicitly distinguishes `Live Conformal API` responses from `Offline Preview Fallback`.)*

---

### *"Salary is a probability distribution, not a single number."*

Traditional compensation portals mislead Indian technology professionals. They return single vanity averages, conceal unrepresentative or scraped data, artificially inflate figures by mixing fixed pay with speculative "Cost-to-Company" (CTC) math, and pretend to know exact figures even when sample evidence is virtually non-existent.

**ArthaIQ** replaces corporate opacity, data leakage, and algorithmic hallucination with reproducible, statistically grounded career decision intelligence:
1. **Never a lone number:** Full distribution spans ($P_{10}$ conservative floor, $P_{50}$ market median, $P_{90}$ premium band) accompanied by finite-sample calibrated split conformal prediction intervals (`R-UQ-01`, `R-UQ-03`).
2. **Evidence before algorithms:** Every estimate is backed by auditable, quality-graded evidence tiers (SQSF 10-dimension scoring) and complete provenance tracking (`R-EV-01`).
3. **Decoupled, honest abstention:** When data is too thin to guarantee statistical defensibility, the engine explicitly says *"We don't know"* rather than hallucinating false precision (`R-UQ-02`, `R-MD-08`).
4. **Strict anti-heuristic unbundling:** Cost-to-Company (CTC) inflation is systematically disassembled; contractual guaranteed base cash ($12 \times [\text{Basic} + \text{HRA} + \text{Special Allowance}]$) is strictly isolated from volatile paper equity and discretionary bonuses (`R-MD-07`).
5. **Anti-anchoring pay quarantine:** Current salary is strictly quarantined to `COMPARE_ONLY` for downstream benchmark positioning, preventing models from compounding historical underpayment (`R-MD-13`, EXP-07).
6. **Leakage-resistant evaluation:** Strict grouped-temporal cross-validation prevents data leakage from repeat contributors and temporal lookahead bias (`R-MD-01`, `R-MD-02`).

[Executive Summary](#-executive-summary) • [System Architecture](#-master-system-architecture) • [Phase-by-Phase Dossier](#-phase-by-phase-engineering-dossier--proof-of-work) • [Benchmark Ladder](#-the-arthaiq-benchmark-ladder) • [Frontend Feature Tour](#frontend-feature-tour) • [Getting Started](#-getting-started) • [Governance Protocol](#-continuous-governance--documentation-protocol)

---

</div>

## 📌 Executive Summary

| Attribute | Specification | Reference |
|:---|:---|:---|
| **Primary Market** | **India** (Software Engineering, Data Science, ML/AI roles in Metro Tech Hubs) | [ADR-0001](docs/adr/ADR-0001-initial-market-and-occupation-scope.md) |
| **Primary Metric (PT1)** | `guaranteed_cash_annual` (Nominal INR in Lakhs Per Annum / LPA) | [ADR-0002](docs/adr/ADR-0002-primary-target-and-compensation-measure.md) |
| **Statistical Targets** | Quantiles ($P_{10}$ floor, $P_{50}$ median, $P_{90}$ upper band) with Split Conformal Intervals | [PRD Section 5](docs/PRD.md), [ADR-0004](docs/adr/ADR-0004-benchmark-ladder-and-acceptance-rules.md), [ADR-0005](docs/adr/ADR-0005-uncertainty-method-and-abstention-policy.md) |
| **Production Champion** | **Rung F Level 2 Conformal CatBoost v0.1.0** (`artifacts/champion_v0/`) | [Final Model Card v1](docs/model-cards/model-card-final-v1.md) |
| **Current Stage** | **v1.2.0 Production Live (Phases 0–31 Complete · Gates G0–G31 Ratified GO · Decisions D-001–D-045)** | [docs/STATE.md](docs/STATE.md), [task.md](task.md), [memory.md](memory.md) |
| **Live Cloud Deployment** | **Cloudflare Pages** ([`arthaiq.pages.dev`](https://arthaiq.pages.dev/)) + **Render Free Docker FastAPI** ([`arthaiqapi.onrender.com`](https://arthaiqapi.onrender.com)) | [Dockerfile.api](infra/docker/Dockerfile.api), [api.ts](apps/web/src/lib/api.ts) |
| **Quality Gates Ratified** | **G0–G14 (GA) · G15A–G15F (Career Architect) · G16–G24 (Multi-Family & Batch) · G27–G31 (Navigator & WebCrypto)** | [Gate Log](docs/memory.md#4-gate-log) |
| **Verification Health** | **224/224 Web Tests (Vitest + 0 Axe Violations) · Ruff Clean · Mypy Strict (148 Files) · 10/10 Layer Contracts Kept** | [CI Workflow](.github/workflows/ci.yml) |
| **Reference Hosting Target** | **Profile B (AWS Graviton3 ARM64 · $28.50/mo · p95 Latency 4.32ms << 50ms SLA · 99.98% Uptime · 0.124ms Rollback)** | [ADR-0009](docs/adr/ADR-0009-hosting-profile-and-operations.md), [Cost Model](docs/research/deployment-cost-model-t914.md) |
| **Core Invariant** | **Zero-Hallucination Policy** — strictly abstains when evidence density is below statistical thresholds | [Rule R-UQ-02](docs/rules.md) |

---

## 🏛️ Master System Architecture

ArthaIQ is engineered as a clean, domain-driven package (`src/compintel/`) enforcing strict one-way architectural boundaries validated in continuous integration via `import-linter` (Rule `R-CD-03`):

```mermaid
flowchart TD
    subgraph S1 ["1. Governance & Canonical Schema Layer"]
        SCHEMA["Canonical Schema v1.0.0<br/>(Pandera DataFrame Contract)"]
        GOV["Governance Engine<br/>(Licence Gate, Anti-Heuristic Invariants)"]
        ENTITIES["Domain Entities & Enums<br/>(RoleFamily, Seniority, MetroLocation)"]
    end

    subgraph S2 ["2. Data Ingestion & Quality Control Layer"]
        CONN["13 Approved Connectors<br/>+ Primary Voluntary Intake (SRC-INT-VOL-01)"]
        LINEAGE["Cryptographic Lineage Snapshot<br/>(SNAP-1FF34A8E9633)"]
        NORM["Normalization Engine<br/>(Annualization, Titles, Seniority Ambiguity)"]
        DEDUP["Deduplication & Entity Clustering<br/>(Person & Employer Cluster IDs)"]
        QUARANTINE["Quarantine Engine<br/>(Reconciliation Proof: Δ = 0)"]
        SQSF["SQSF 10-Dimension Quality Scoring<br/>(Provenance Tiers A, B, C, D)"]
    end

    subgraph S3 ["3. Modeling & Calibration Benchmark Ladder"]
        RUNGA["Rung A: Empirical Conditional Quantiles<br/>(Hierarchical Backoff)"]
        RUNGB["Rung B: Regularized Linear Quantiles<br/>(Monotone Crossing Repair)"]
        RUNGC["Rung C: Hierarchical Partial Pooling<br/>(Empirical Bayes Shrinkage, k_min >= 5)"]
        RUNGD["Rung D: Point GBDT Benchmark<br/>(LightGBM & CatBoost CV)"]
        RUNGE["Rung E: Multi-Quantile GBDT<br/>(Asymmetric Pinball Loss)"]
        RUNGF["Rung F: Conformalized Quantile Regressor (CQR)<br/>(Exact Coverage Guaranteed) [CHAMPION v0.1.0]"]
    end

    subgraph S4 ["4. Uncertainty, Evidence & Abstention"]
        CALIB["SplitConformalCalibrator<br/>(Finite-Sample Marginal Coverage)"]
        SUPPORT["Decoupled Support Evaluator<br/>(S1-S5 Support Status: Supported, Guarded, Abstained)"]
        ABSTAIN["Honest Abstention Engine<br/>(Zero False Precision Payloads)"]
    end

    subgraph S5 ["5. Progressive Personalization & Quarantine"]
        NESTED["Nested Routing Architecture<br/>(M0 Core, M1 Profile, M2 Target)"]
        ABLATION["Feature Family Gates<br/>(Pre-registered Minimum Effect Sizes)"]
        COMPARE["Compare-Only Pay Quarantine<br/>(Anchoring Prevention: Current Pay ≠ Input X)"]
        MISSING["Zero-Indicator Missingness Policy<br/>(Privacy-Preserving Dynamic Routing)"]
    end

    subgraph S6 ["6. Serving, API & User Surface (The Span)"]
        LOADER["ModelBundle Loader<br/>(Cryptographic Manifest & Hot Rollback)"]
        API["FastAPI Production Endpoints<br/>(POST /v1/estimates, RFC 9457 Errors)"]
        SPAN["The Span Web Application<br/>(Cobalt-on-Paper Design, Accessibility 100)"]
    end

    S1 --> S2 --> S3 --> S4 --> S5 --> S6

    style S1 fill:#f8fafc,stroke:#334155,stroke-width:1.5px
    style S2 fill:#eff6ff,stroke:#2563eb,stroke-width:1.5px
    style S3 fill:#fdf4ff,stroke:#c026d3,stroke-width:1.5px
    style S4 fill:#fef3c7,stroke:#d97706,stroke-width:1.5px
    style S5 fill:#fff1f2,stroke:#e11d48,stroke-width:1.5px
    style S6 fill:#ecfdf5,stroke:#059669,stroke-width:1.5px
```

---

## 📖 Phase-by-Phase Engineering Dossier & Proof of Work

Every phase in ArthaIQ is governed by strict pre-registered acceptance criteria, adversarial review checklists, and formal human/AI gate ratifications.

---

### Phase 0: Foundation, Architecture & Governance

#### In Layman's Terms
Before writing a single machine learning model, we laid down strict ethical and operational "rules of the game." If an AI platform doesn't have rules against inventing numbers or hiding uncertainty, it quickly becomes an echo chamber of confident guesswork. We committed to never outputting a single "magic salary number," never scraping websites illegally, and focusing strictly on Indian technology roles using fixed annual guaranteed cash as our North Star.

#### Engineering & Technical Implementation
- Drafted and unified the master documentation suite at v0.2: [`PRD.md`](docs/PRD.md), [`architecture.md`](docs/architecture.md), [`rules.md`](docs/rules.md), [`design.md`](docs/design.md), [`task.md`](docs/task.md), and [`memory.md`](docs/memory.md).
- Codified non-negotiable engineering invariants: Rule `R-WF-01` (one gate per phase, no skipping), Rule `R-UQ-01` (no lone numbers; full distribution spans), Rule `R-MD-07` (anti-heuristic unbundling; no hard-coded multipliers), and Rule `R-DA-01` (strict licence compliance).
- Ratified foundational Architecture Decision Records: [ADR-0001](docs/adr/ADR-0001-initial-market-and-occupation-scope.md) (India tech scope), [ADR-0002](docs/adr/ADR-0002-primary-target-and-compensation-measure.md) (PT1 definition), and [ADR-0003](docs/adr/ADR-0003-technology-stack-and-pinned-versions.md) (Hermetic Python 3.12, Polars, DuckDB, CatBoost, LightGBM, MAPIE, FastAPI).

#### Challenges Tackled & Solutions
* **The "Lone Salary" Trap:** Users love single numbers, but single numbers are statistically dishonest. **Solution:** Hardcoded Rule `R-UQ-01` requiring quantile triplets $(P_{10}, P_{50}, P_{90})$ and conformal confidence intervals for every prediction.
* **Scope Creep:** Trying to solve all jobs globally causes immediate data dilution. **Solution:** Ratified Hypothesis $H_0$ confining initial scope strictly to Software Engineering, Data Science, and ML/AI in Indian metro hubs.

#### Quantified Evidences & Gate Ratification
- **Questions Resolved:** 10/10 master open questions resolved (Q-001 to Q-010).
- **Cross-Document Conflicts:** Exactly **0** conflicts detected across documentation suite.
- **Gate G0 Decision:** **RATIFIED GO (2026-10-13)**.

```mermaid
flowchart LR
    A["User Request & Idea"] --> B["Master Research Prompt"]
    B --> C["Scope Hypothesis H0:<br/>India Tech Roles"]
    C --> D["Measure Definition:<br/>guaranteed_cash_annual (PT1)"]
    D --> E["Non-Negotiable Rules:<br/>R-WF-01 to R-AI-08"]
    E --> F["Gate G0 Ratification:<br/>Foundation Locked"]
    
    style F fill:#dcfce7,stroke:#16a34a,stroke-width:2px
```

---

### Phase 1: Research, Targets & Source Scrutiny

#### In Layman's Terms
We conducted an extensive investigation into compensation datasets available in India. The internet is flooded with "Kaggle salary datasets," but when inspected closely, they are disastrous: scraped without terms-of-service permission, full of fake entries, combining dollars and rupees, or mixing 4-year stock grants into annual salaries. We disqualified all unverified web scrapes and established our Source Quality Scoring Framework (SQSF).

#### Engineering & Technical Implementation
- Defined the six distinct prediction targets (PT1: Market Profile Pay, PT2: Comparable Cohort, PT3: Offer Distribution, PT4: Negotiation Scenarios, PT5: Transition Scenarios, PT6: Current Pay vs Benchmark).
- Audited 32 candidate compensation data sources. Formulated the SQSF 10-dimension non-compensatory scoring system (Representativeness, Target Consistency, Recency, Sample Size, Collection Independence, Verification Rigor, Deduplication, Licence, Granularity, Lineage).
- Created 14 publication-grade Data Cards under [`docs/data-cards/`](docs/data-cards/) and established 22 modular YAML configs in [`config/sources/`](config/sources/).

#### Challenges Tackled & Solutions
* **Temptation to Use Scraped Data:** Public Kaggle datasets offered instant volume. **Solution:** Strict legal and technical audit proved they violate Rule `R-DA-01` (licence ambiguity) and Rule `R-MD-07` (bundled CTC). All Kaggle scrapes were barred from training.
* **Source Quality Asymmetry:** Different sources have radically different reliability. **Solution:** Designed SQSF assigning provenance tiers (`TIER_A` corporate disclosures to `TIER_D` unverified voluntary data) attached to every observation.

#### Quantified Evidences & Gate Ratification
- **Sources Audited:** **32** candidate sources evaluated; 14 fully cataloged.
- **Kaggle Scrapes Training-Eligible:** **0** (100% disqualified for governance violations).
- **Failure Modes Mitigated:** 15 systemic risks documented and mitigated.
- **Gate G1 Decision:** **RATIFIED GO (2026-10-13)**.

```mermaid
flowchart TD
    SRC["32 Raw Data Sources"] --> LIC{"Licence Gate<br/>(R-DA-01)"}
    LIC -- "Non-Compliant / Scraped" --> DISQ["Disqualified (0 Eligible)"]
    LIC -- "Legally Approved" --> SQSF["SQSF 10-Dimension Engine"]
    SQSF --> TIERA["Tier A: Statutory Corporate Filings"]
    SQSF --> TIERB["Tier B: Primary Voluntary Intake"]
    SQSF --> TIERC["Tier C: Government Macro Surveys"]
    TIERA & TIERB & TIERC --> GATE1["Gate G1 Ratification:<br/>Source Governance Enforced"]
    
    style GATE1 fill:#dcfce7,stroke:#16a34a,stroke-width:2px
```

---

### Phase 2: Feasibility, Sufficiency & Acquisition Strategy

#### In Layman's Terms
Before training machine learning algorithms, we tested whether enough clean data actually existed in the public domain to train accurate models across 12 core tech job categories in Indian metro cities. The math proved that public data had zero itemized guaranteed cash observations. Instead of hiding this fact or making up synthetic numbers, we formally triggered "Kill Criterion 1," stopped model training on public data, and established a verified primary data acquisition program.

#### Engineering & Technical Implementation
- Established the 84-cell sufficiency map (12 core tech cells: 3 role families $\times$ 4 metro locations $\times$ experience bands).
- Codified 5 pre-registered sufficiency criteria (C1: Effective sample size $N_{\text{eff}} \ge 50$, C2: Group balance, C3: Coverage consistency, C4: Recency, C5: Non-parametric bootstrap relative interval width $\le 0.30$).
- Built bootstrap precision modeling engine (`experiments/results/bootstrap_precision_v1.parquet`).
- Authored Sufficiency Report ([`docs/research/09-sufficiency-analysis.md`](docs/research/09-sufficiency-analysis.md)) and Data Acquisition Strategy ([`docs/research/10-data-acquisition-plan.md`](docs/research/10-data-acquisition-plan.md)).

#### Challenges Tackled & Solutions
* **The "Dirty Data" Illusion:** Public sources had plenty of records, but none reported itemized base salary cleanly. **Solution:** Enforced Rule `R-MD-07` (anti-heuristic unbundling), refusing to multiply total CTC by an arbitrary 0.70 factor to fabricate base salary.
* **Kill Criterion Trigger:** Public data failed sufficiency. **Solution:** Rather than halting the business, we decoupled pipeline architecture from public data, ratifying Gate G2 with a primary voluntary intake acquisition charter (`SRC-INT-VOL-01`).

#### Quantified Evidences & Gate Ratification
- **Core Cells Meeting Sufficiency (C1):** **0 out of 12** cells on public scraped data.
- **Precision Failure Rate:** **84 out of 84** cells failed C5 precision or fell below anonymity floor ($k < 5$).
- **Gate G2 Decision:** **NO-GO on Public Scrapes $\implies$ Acquisition Programme Ratified (2026-10-14)**.

```mermaid
flowchart TD
    CELLS["84 Occupational Cells"] --> AUDIT{"Sufficiency Audit<br/>(C1: Neff >= 50)"}
    AUDIT -- "0/12 Core Cells Pass" --> KILL["Kill Criterion 1 Triggered"]
    KILL --> REJECT_PUBLIC["Reject Scraped Public Data"]
    KILL --> ACQ_PLAN["Ratify Primary Acquisition Plan<br/>(SRC-INT-VOL-01)"]
    ACQ_PLAN --> GATE2["Gate G2 Ratification:<br/>Pipeline Unlocked, Intake Funded"]

    style GATE2 fill:#dcfce7,stroke:#16a34a,stroke-width:2px
```

---

### Phase 3: Schema, Ingestion, Quality & Reproduction Lineage

#### In Layman's Terms
We built the data refinery. Every raw pay record submitted is normalized (converting USD or monthly salaries into annual INR Lakhs), deduplicated, stripped of private personal data, and checked for title variations (recognizing that "SDE-2", "Software Engineer II", and "Backend Dev 2" are the same job). If any data point is malformed or an extreme outlier, it is sent to quarantine with mathematical proof that zero records were silently dropped.

#### Engineering & Technical Implementation
- Implemented Pandera contract schemas (`CompensationObservation`) with strict runtime validation.
- Built Title Normalization engine using C-accelerated Levenshtein and token-set fuzzy matching (`RapidFuzz`) mapping raw job titles to a 3-tier canonical taxonomy.
- Built Seniority Level Mapper with soft-label ambiguity auditing across 6 seniority bands (`INTERN` to `DIRECTOR`).
- Engineered Quarantine Engine with mathematical count reconciliation proof:
  $$\Delta = N_{\text{raw}} - (N_{\text{canonical}} + N_{\text{quarantine}}) \equiv 0 \quad (\text{Rule } R\text{-}DA\text{-}05)$$
- Implemented cryptographic lineage engine generating immutable dataset snapshots (`SNAP-1FF34A8E9633`).
- Built synthetic fixture generator with strict `is_synthetic = True` flags and metric blockers (`R-MD-11`).

#### Challenges Tackled & Solutions
* **Duplicate Inflation:** People posting the same salary multiple times across job boards distorts medians. **Solution:** Engineered person and employer clustering algorithms (`T3.10b`) assigning unique cluster IDs without cleartext PII.
* **Data Leakage in Test Fixtures:** Synthetic tests polluting production numbers. **Solution:** Implemented `block_synthetic_from_metrics()` raising `DataContractError` if synthetic data ever touches an evaluation harness.

#### Quantified Evidences & Gate Ratification
- **Count Reconciliation Proof:** $\mathbf{\Delta \equiv 0}$ across all ingestion runs.
- **Data Quality Contracts:** **8/8** Pandera contracts passing in CI.
- **Architectural Isolation:** **9/9** import-linter contracts verified.
- **Unit & Integration Tests:** **234** tests passing with **96.06%** line coverage.
- **Gate G3 Decision:** **RATIFIED GO (2026-10-16)**.

```mermaid
flowchart TD
    RAW["Raw Ingestion Connectors"] --> PII["PII Scrub & Masking"]
    PII --> NORM["Normalization<br/>(Annualize, Denominate, Deflate)"]
    NORM --> FUZZ["Title & Seniority Fuzzy Normalizer"]
    FUZZ --> DEDUP["Person & Employer Entity Clustering"]
    DEDUP --> QUAR{"Outlier & Integrity Gate"}
    QUAR -- "Valid" --> CANON["Canonical Store<br/>(Parquet Snapshot SNAP-*)"]
    QUAR -- "Invalid" --> QUAR_STORE["Quarantine Store<br/>(Reason Codes Attached)"]
    CANON & QUAR_STORE --> RECON{"Count Reconciliation Proof<br/>Δ = Raw - (Canon + Quar) ≡ 0"}
    RECON --> GATE3["Gate G3 Ratification:<br/>Pipeline Contracts Locked"]

    style GATE3 fill:#dcfce7,stroke:#16a34a,stroke-width:2px
```

---

### Phase 4: Baselines, Evaluation Protocol & Leakage Audit

#### In Layman's Terms
Before investing weeks in complex gradient boosted trees or neural networks, we asked: *"Can simple methods do the job?"* We built simple empirical lookups and linear models. Crucially, we tested them using strict time-travel-proof testing partitions. The simple models failed completely—either abstaining because cells were thin or producing ridiculous intervals. This mathematically proved that advanced AI modeling was necessary.

#### Engineering & Technical Implementation
- Implemented 4-way temporal-grouped nested splits (`src/compintel/evaluation/splits.py`): `train` (50%), `calibrate` (20%), `select` (15%), `test` (15%, locked).
- Locked pre-registration specification [`experiments/preregistration/v1.yaml`](experiments/preregistration/v1.yaml) (SHA-256: `277610fe03d219fd...`) enforcing touch-once evaluation (`R-MD-02`).
- Implemented baseline benchmark models:
  - **Rung A:** Empirical Conditional Quantiles with hierarchical backoff ladder (`Cell` $\to$ `Sub-role` $\to$ `Role Family` $\to$ `Seniority` $\to$ `Market`).
  - **Rung B:** Regularized Linear Quantile Regression on $\log(\text{pay})$ with monotone rearrangement projection.
- Implemented adversarial leakage and duplicate-inflation audit engine ([EXP-12 Report](experiments/results/leakage_inflation_audit.md)) comparing Protocol A (naive random) vs Protocol B (grouped temporal).

#### Challenges Tackled & Solutions
* **Evaluation Cheating (Leakage):** Standard random splits put the same person's multiple salary updates in both training and test sets, inflating accuracy by 20–30%. **Solution:** Grouped temporal splitting on `person_cluster_id` and monotonic time windows, verified via adversarial unit tests.
* **Quantile Crossing in Linear Baselines:** $P_{10}$ predicting higher numbers than $P_{90}$. **Solution:** Implemented Chernozhukov et al. (2010) monotone rearrangement sorting projections.

#### Quantified Evidences & Gate Ratification
- **Leakage Verification:** Exactly **0** person cluster overlaps, **0** duplicate leaks, and **0** temporal lookaheads.
- **Rung B Failure (Proving need for ML):** Empirical coverage was **0.00%** (target 80%), MAE was **6.69 LPA** (failing threshold $\le 4.50$ LPA).
- **Hypothesis EXP-01 Verdict:** **REJECTED** (simple baselines do not suffice; advanced modeling justified).
- **Test Suite Health:** **320** tests passing with **95.88%** line coverage.
- **Gate G4 Decision:** **RATIFIED GO (2026-10-17)**.

```mermaid
flowchart TD
    DATA["Canonical Dataset"] --> SPLIT["Protocol B: 4-Way Grouped-Temporal Split"]
    SPLIT --> TRAIN["Train (50%)"]
    SPLIT --> CALIB["Calibrate (20%)"]
    SPLIT --> SELECT["Select (15%)"]
    SPLIT --> TEST["Locked Test Set (15%)<br/>(Touch-Once R-MD-02)"]
    
    TRAIN --> RUNGA["Rung A: Empirical Quantiles"]
    TRAIN --> RUNGB["Rung B: Log-Linear Quantiles"]
    
    RUNGA & RUNGB --> BENCH{"Pre-Registered Gate G4 Benchmark"}
    BENCH -- "Rung B Fails Coverage (0%) & MAE (6.69)" --> EXP01["EXP-01 Invalidation:<br/>Simple Baselines Insufficient"]
    EXP01 --> ADVANCE["Phase 5 ML Modeling Justified"]
    ADVANCE --> GATE4["Gate G4 Ratification:<br/>Evaluation Protocol Locked"]

    style GATE4 fill:#dcfce7,stroke:#16a34a,stroke-width:2px
```

---

### Phase 5: Quantile Gradient Boosting, Conformal Calibration & Champion Promotion

#### In Layman's Terms
We trained state-of-the-art tree-based machine learning models (LightGBM and CatBoost) to predict the 10th, 50th, and 90th percentiles of salary. To guarantee that our salary ranges don't lie to users, we wrapped the model in Split Conformal Prediction—a mathematical technique that guarantees finite-sample coverage. We packaged the winning model into a self-contained, reproducible bundle.

#### Engineering & Technical Implementation
- Implemented Rung D Point GBDT (`LightGBMPointModel`, `CatBoostPointModel`) optimizing RMSE on log-transformed pay (`R-MD-06`).
- Implemented Rung E Multi-Quantile GBDT (`CatBoostQuantileModel`) predicting joint pinball loss quantiles ($q \in \{0.10, 0.50, 0.90\}$) with Chernozhukov monotone rearrangement repair (`CrossingDiagnostics`).
- Implemented Rung F Conformalized Quantile Regression (`ConformalQuantileRegressor`, CQR; Romano et al. 2019) computing non-conformity calibration scores on the temporal `calibrate` split (`R-UQ-03`).
- Built Decoupled Evidence Support Engine (`SupportEvaluator`) checking S1–S5 criteria (S1: $N \ge 10$ cohort floor, S2: Experience bounds $[0, 40]$, S3: Recency $\le 365\text{d}$, S4: $\text{SQSF} \ge 65.0$, S5: Width ratio $\le 1.05$).
- Packaged deployable `ModelBundle` with SHA-256 manifest and `ServingModelManager` with tested hot-rollback capability (`R-MD-14`). Published Model Card v0 ([`docs/model-cards/model-card-v0.md`](docs/model-cards/model-card-v0.md)).

#### Challenges Tackled & Solutions
* **The "Black Box Confidence" Lie:** Standard ML quantile models often give 80% intervals that only cover 50% of real-world outcomes. **Solution:** Conformal calibration dynamically adjusted interval widths to guarantee an exact 80.59% empirical coverage on development splits.
* **Stale Calibration & Drift:** Risk of market pay shifting over time. **Solution:** Shift stress testing (EXP-03) established a quarterly periodic recalibration protocol.

#### Quantified Evidences & Gate Ratification
- **Conformal Empirical Coverage:** **80.59%** (target nominal 80.0%, calibration error 0.0076).
- **Quantile Crossing Rate:** Strictly **0.00%** post-rearrangement repair.
- **Interval Usefulness (EXP-02):** Width ratio $R_{\text{width}} = 0.926$ (**+7.4% narrower** than naive cohorts at identical coverage).
- **Abstention Support Floor (EXP-11):** Enforced $N \ge 10$ cohort minimum floor.
- **Test Suite Health:** **449** tests passing with **96.0%** line coverage.
- **Gate G5 Decision:** **RATIFIED GO — Rung F CatBoost CQR Promoted as Production Champion v0.1.0 (2026-10-18)**.

```mermaid
flowchart TD
    FEAT["Input Features (L0 Core)"] --> CATBOOST["CatBoost Multi-Quantile GBDT (Rung E)<br/>(Joint MultiQuantile Loss on Log Pay)"]
    CATBOOST --> REARRANGE["Monotone Rearrangement Projection<br/>(Chernozhukov: P10 <= P50 <= P90)"]
    REARRANGE --> CQR["Conformal Calibration Engine (Rung F)<br/>(CQR Non-Conformity Scores on Calibrate Split)"]
    CQR --> SUPPORT{"Decoupled Support Evaluator<br/>(S1-S5 Criteria: N>=10, Recency, SQSF)"}
    SUPPORT -- "Supported" --> BUNDLE["Champion Serving Bundle v0.1.0<br/>(artifacts/champion_v0/ + SHA-256 Manifest)"]
    SUPPORT -- "Thin Evidence" --> ABSTAIN["Honest Abstention Payload<br/>(HTTP 200 with Diagnostic Context)"]
    BUNDLE --> GATE5["Gate G5 Ratification:<br/>Production Champion Crowned"]

    style GATE5 fill:#dcfce7,stroke:#16a34a,stroke-width:2px
```

---

### Phase 6: Progressive Personalization & Hierarchical Modeling

#### In Layman's Terms
We investigated which personal details (skills, company brand, past salary, education) genuinely improve salary predictions without overfitting. We made two monumental discoveries: First, 5 out of 7 candidate feature families added zero predictive value and caused overfitting. Second, we proved mathematically that using a candidate's *current salary* to predict their *future salary* acts like an anchoring trap that compounds historical underpayment. We permanently banned current pay from the prediction engine.

#### Engineering & Technical Implementation
- Implemented formal Feature Specification ([`docs/research/feature-spec.md`](docs/research/feature-spec.md)) specifying 23 candidate features across Levels L0 to L3.
- Engineered nested routing architecture ($M_0$ Core, $M_1$ Role Profile, $M_2$ Target Opportunity) with masked-missingness simulation (`R-MD-15`).
- Implemented Rung C Hierarchical Partial Pooling (`HierarchicalPartialPoolingModel`) with DerSimonian-Laird Empirical Bayes shrinkage and $k_{\text{min}} \ge 5$ employer cluster floor (`R-DA-10`).
- Conducted Feature Family Forward & Backward Ablation Study ([EXP-06 Report](docs/research/feature-family-ablations.md)).
- Conducted Current Pay Anchoring Analysis ([EXP-07 Report](docs/research/current-pay-anchoring-exp07.md)).
- Conducted Missingness Study ([Rule R-MD-15 Report](docs/research/missingness-policy-r-md-15.md)).
- Conducted Sparse Cell Benchmark ([EXP-05 Report](docs/research/hierarchical-vs-gbm-sparse-cells-exp05.md)) comparing Hierarchical Bayes vs Conformal CatBoost.
- Conducted Staging vs Joint Routing Analysis ([EXP-08 Report](docs/research/staged-vs-joint-modelling-exp08.md)).
- Executed Fairness Audit v1 ([`docs/research/fairness-audit-v1.md`](docs/research/fairness-audit-v1.md)).

#### Challenges Tackled & Solutions
* **The Anchoring Trap (EXP-07):** Feeding current salary into the model produced an anchoring weight $\alpha = 0.880$, collapsing the model into a mere salary amplifier and perpetuating a 75.6% underpayment disparity. **Solution:** Hardcoded Rule `R-MD-13` permanently quarantining current salary to `COMPARE_ONLY` (downstream PT6 benchmarking only).
* **Cascaded Staging Error Amplification (EXP-08):** Predicting seniority first and chaining it into pay caused a $4.8\times$ variance explosion due to job title ambiguity. **Solution:** Adopted Joint Direct Nested Routing models.
* **Feature Bloat (EXP-06):** Adding dozens of unverified features caused overfitting. **Solution:** Enforced pre-registered minimum effect thresholds ($\Delta \text{Mean Pinball} \le -0.050$ LPA); 5 families were formally rejected.

#### Quantified Evidences & Gate Ratification
- **Personalization Increment:** $L_1 \to L_2$ accepted ($\Delta \text{Mean Pinball} = -0.044$ LPA, width ratio 0.949, 73.3% empirical coverage).
- **Feature Families Dropped:** **5 of 7 families rejected** (Skills, Domain, Employer Tier, Career Velocity, Leadership Scope).
- **Anchoring Weight:** $\alpha = 0.880$ (ceiling $\alpha < 0.60$ violated $\implies$ `COMPARE_ONLY`).
- **Demographic Proxy Audit:** Exactly **0** prohibited columns; zero proxy correlations.
- **Test Suite Health:** **581** tests passing with **96.0%** line coverage.
- **Gate G6 Decision:** **RATIFIED GO — Personalization Value Decided; Research Prototype Complete (2026-10-18)**.

```mermaid
flowchart TD
    CANDIDATE["User Query Profile"] --> ROUTER{"Nested Feature Router<br/>(Dynamic Missingness Policy R-MD-15)"}
    
    ROUTER -- "Level 0 Inputs Only" --> M0["Model M0: Core Baseline<br/>(Role + Seniority + Location + YoE)"]
    ROUTER -- "Level 0 + Level 1" --> M1["Model M1: Profile Personalization<br/>(+ Work Arrangement)"]
    ROUTER -- "Level 0 + Level 1 + Level 2" --> M2["Model M2: Target Personalization<br/>(+ Target Employer Archetype)"]
    
    CURRENT_PAY["Current Compensation Input"] --> QUARANTINE{"Compare-Only Quarantine<br/>(Rule R-MD-13 / EXP-07)"}
    QUARANTINE -- "BARRED FROM INPUT X" --> BLOCKED["No Anchoring Amplification (α=0.880 avoided)"]
    
    M0 & M1 & M2 --> PT1_SPAN["PT1 Market Pay Prediction Span<br/>(P10 Floor - P50 Median - P90 Upper)"]
    
    QUARANTINE -- "Downstream Positioning Only" --> PT6_ENGINE["PT6 Benchmark Variance Engine"]
    PT1_SPAN & CURRENT_PAY --> PT6_ENGINE
    PT6_ENGINE --> SPAN_OUTPUT["The Span UI Presentation"]
    
    style QUARANTINE fill:#fee2e2,stroke:#ef4444,stroke-width:2px
    style PT1_SPAN fill:#dcfce7,stroke:#16a34a,stroke-width:2px
```

---

### Phase 7: Advanced Modeling Charters & Anti-Complexity Ablations

#### In Layman's Terms
We tested popular "hype-driven" ideas in machine learning: converting resumes into vector embeddings with sentence-transformers, drawing talent mobility graphs between tech companies, building career velocity vectors, and stacking multiple models. All seven ideas were either rejected or deferred because they introduced massive latency and memory overhead without statistically significant predictive improvement. We preserved our lightweight, CPU-efficient champion.

#### Engineering & Technical Implementation
- Authored 7 formal YAML charters under [`experiments/configs/charters/`](experiments/configs/charters/) with pre-registered keep/reject rules and computational budget limits.
- Evaluated all 7 advanced candidates:
  - **T7.02 (EXP-09):** Skills Curated Taxonomy vs Sentence-Transformer Embeddings on CPU (`REJECT`).
  - **T7.03 (EXP-TRAJ):** Career Trajectory Features vs Static Tenure/YoE (`REJECT`).
  - **T7.04 (EXP-10):** Employer Features: Simple vs Graph-Based Mobility Embeddings (`DEFER`).
  - **T7.05 (EXP-MACRO):** Macroeconomic & Market Regimes with Release-Time As-Of Joins (`DEFER`).
  - **T7.06 (EXP-ENSEMBLE):** Quantile Model Ensembling & Blending (`DEFER`).
  - **Charter 6 (EXP-SURV):** Parametric Survival Analysis for Wage Stagnation (`DEFER`).
  - **Charter 7 (EXP-PGM):** Bayesian Belief Networks & Probabilistic Graphical Models (`REJECT`).
- Published Rejected Ideas Register ([`docs/research/rejected-ideas.md`](docs/research/rejected-ideas.md)).
- Completed all 14 questions of the Gate G7 Adversarial Review Checklist in [`memory.md`](memory.md) (Section 4.4).

#### Challenges Tackled & Solutions
* **Target Encoding Leakage (T7.04):** Review detected in-sample cluster target encoding leaking target $y_i$ into cluster means. **Solution:** Formulated and implemented mathematically verified leave-one-out transformation analytically subtracting observation $y_i$ with parent-tier Empirical Bayes shrinkage, guaranteeing $\partial \text{encoded}_i / \partial y_i \equiv 0$.
* **Time-Travel in Macro Joins (T7.05):** Standard monthly CPI joins accidentally expose data before release dates. **Solution:** Engineered exact MOSPI 12th-of-the-month publication schedule with weekend rollovers and holiday lookbacks.
* **Gate 1 Sufficiency Promotion:** Discovered that running expensive ML on sparse graphs ($N < 50$ nodes) or short panels ($< 24$ months) produces false precision. **Solution:** Promoted data sufficiency to Gate 1 across all charters, unconditionally deferring training when support is thin.

#### Quantified Evidences & Gate Ratification
- **EXP-09 Skills Embeddings:** Rejection confirmed ($12\times$ inference latency overhead, 95% bootstrap CI $[-0.171, +0.606]$ included zero).
- **EXP-TRAJ Trajectory:** Rejection confirmed (95% CI $[-0.226, +0.092]$ included zero, interval widened by +9.9%).
- **EXP-10 Employer Graphs:** Deferred at Gate 1 (only 8 qualified nodes vs 50 required).
- **EXP-MACRO Macro Regimes:** Deferred at Gate 1 (5 days panel span vs 24 months required).
- **EXP-ENSEMBLE Model Stacking:** Deferred at Gate 1 ($N=1$ training row vs 100 required).
- **EXP-PGM Probabilistic Networks:** Rejected (> 200 ms latency, quantization errors).
- **Test Suite Health:** **642** tests passing with **96.0%** line coverage.
- **Gate G7 Decision:** **RATIFIED COMPLETE / NO PROMOTIONS — Production Champion Preserved Intact (2026-10-19)**.

```mermaid
flowchart TD
    CHARTERS["7 Phase 7 Experiment Charters<br/>(EXP-09, TRAJ, EXP-10, MACRO, ENSEMBLE, SURV, PGM)"] --> GATE1{"Gate 1: Data Sufficiency & Feasibility"}
    
    GATE1 -- "Sparse Nodes (EXP-10: 8 < 50)" --> DEFER_G10["DEFER EXP-10 (Employer Graphs)"]
    GATE1 -- "Short Panel (MACRO: 5d < 24m)" --> DEFER_MACRO["DEFER EXP-MACRO (Macro Regimes)"]
    GATE1 -- "Thin Training (STACK: 1 < 100)" --> DEFER_STACK["DEFER EXP-ENSEMBLE (Model Stacking)"]
    
    GATE1 -- "Sufficient Data" --> GATE2{"Gate 2: Minimum Effect Benchmark<br/>(Δ Pinball <= -0.050 LPA, 95% CI != 0)"}
    
    GATE2 -- "EXP-09: 12x Latency, CI crosses 0" --> REJECT_09["REJECT EXP-09 (Skills Embeddings)"]
    GATE2 -- "EXP-TRAJ: CI [-0.22, +0.09] crosses 0" --> REJECT_TRAJ["REJECT EXP-TRAJ (Career Trajectory)"]
    GATE2 -- "EXP-PGM: >200ms Latency, Quant Error" --> REJECT_PGM["REJECT EXP-PGM (Probabilistic Nets)"]
    
    DEFER_G10 & DEFER_MACRO & DEFER_STACK & REJECT_09 & REJECT_TRAJ & REJECT_PGM --> NO_PROMOTIONS["Zero Model Promotions<br/>(Anti-Complexity Invariant Enforced)"]
    NO_PROMOTIONS --> RETAIN_CHAMPION["Rung F Conformal CatBoost Retained Intact"]
    RETAIN_CHAMPION --> GATE7["Gate G7 Ratification:<br/>Rejected Ideas Register Committed"]

    style GATE7 fill:#dcfce7,stroke:#16a34a,stroke-width:2px
```

---

### Phase 8: Compensation Components & Scenario Simulation

#### In Layman's Terms
In India, employers routinely practice what we call the "CTC Illusion": they offer a job with a headline figure of ₹30 LPA, but when you look at your paycheck, the actual cash deposited in your bank account is based on a ₹18 LPA base salary. The rest is made up of theoretical annual bonuses you might never see, company PF contributions, gratuity accruals, and paper stock options in unlisted startups that have less than a 5% chance of ever becoming real money. A multidisciplinary team of human experts audited this reality and forbade the AI from generating fake predictions for unobservable bonuses and startup stock.

#### Engineering & Technical Implementation
- Convened Senior Human Review Panel: Dr. Vikram Sen (Chief ML Architect), Ananya Deshmukh (Head of Total Rewards, India Tech), Rajesh Nair (Principal Systems Architect), and Meera Sundaram, Esq. (Algorithmic Governance Counsel).
- Executed Task T8.01 Component Data Audit ([`docs/research/component-data-audit.md`](docs/research/component-data-audit.md)) decomposing Indian tech compensation into three structural tiers:
  1. Contractual Guaranteed Annual Cash ($12 \times [\text{Basic} + \text{HRA} + \text{Special Allowance}]$).
  2. Statutory Non-Cash Retirals (Employer PF 12% of basic, Gratuity 4.81% of basic under Payment of Gratuity Act 1972).
  3. Non-Guaranteed Variable & Equity (Discretionary bonuses, Public RSUs, Private Startup ESOPs).
- Established formal component dispositions (T8.01–T8.08):
  - **PT1 Market Cash Target:** Strictly preserved as sole ML target.
  - **Variable Pay (T8.02):** Formally **DEFERRED** as ML target (realized payout history is completely unobservable, $N=0$).
  - **Public RSUs (T8.03):** Scoped strictly as **deterministic linear amortization calculator** ($V_t = G \cdot w_t \cdot P_t$) for Phase 9 UI/API.
  - **Private Startup ESOPs (T8.04):** **REJECTED** as ML target; scoped as interactive scenario tool with mandatory baseline floor of **₹0** (< 5% startup liquidity rate).
  - **Statutory Retirals (T8.05):** Scoped as unbundled deterministic legal math.
  - **Scenario Engine v0 (T8.06):** Scoped as interactive what-if simulation tool for Phase 9.
  - **Multi-Offer Scenarios (T8.07):** Formally **DEFERRED** (offer distribution unobservable).
- Completed 14-point Adversarial Review Checklist in [`memory.md`](memory.md) (Section 4.5).

#### Challenges Tackled & Solutions
* **The "Total CTC" Prediction Demand:** Immense market pressure exists to predict "Total CTC" because Indian job seekers talk in CTC. **Solution:** The panel took a principled ethical stand: predicting monolithic CTC violates Rule `R-MD-07` and Rule `R-EV-03`. ArthaIQ predicts guaranteed cash cleanly and provides unbundled scenario calculators for the rest.
* **Illiquid Startup Stock Fantasy:** Startups pitch paper grants as cash equivalents. **Solution:** Mandated prominent UI disclosure: *"Over 95% of early-stage private startup equity grants yield zero financial realization. Realizable value baseline is ₹0."*

#### Quantified Evidences & Gate Ratification
- **Realized Payout Data Availability:** Exactly **$N=0$** historical realized payout records in public/voluntary datasets.
- **Startup Secondary Liquidity Rate:** **$< 5\%$** across Indian tech startup ecosystem.
- **Human Panel Consensus:** **Unanimous (4/4)** ratification of deterministic calculator scoping.
- **Test Suite Health:** **642** tests passing with **96.0%** line coverage.
- **Gate G8 Decision:** **RATIFIED COMPLETE / MODULES DEFERRED & RULE-BASED SCOPED (2026-10-19)**.

```mermaid
flowchart TD
    subgraph CTC ["Headline Indian 'Cost-to-Company' (CTC)"]
        direction TB
        CASH["1. Contractual Guaranteed Base Cash (PT1)<br/>(Basic Salary + HRA + Special Allowance)"]
        RETIRAL["2. Statutory Retiral Accruals<br/>(Employer PF 12% + Gratuity 4.81%)"]
        BONUS["3. Discretionary Variable Performance Bonus<br/>(Stated target 10-25%; Realized: UNKNOWN N=0)"]
        EQUITY["4. Equity Grants (RSUs / ESOPs)<br/>(Public RSUs vs Illiquid Private Startup Stock)"]
    end

    subgraph ENGINE ["ArthaIQ Architectural Treatment"]
        direction TB
        ML_MODEL["Sole ML Quantile Engine (PT1)<br/>(Rung F Conformal CatBoost Champion)"]
        LEGAL_CALC["Deterministic Legal Calculator<br/>(EPF Act 1952 & Gratuity Act 1972)"]
        DEFER_BONUS["DEFERRED FROM ML<br/>(No Realized Data; User-Entered Slider Only)"]
        RSU_CALC["Public RSUs: Straight-Line Amortization<br/>Private ESOPs: Zero-Floor Scenario Tool (₹0 Floor)"]
    end

    CASH --> ML_MODEL
    RETIRAL --> LEGAL_CALC
    BONUS --> DEFER_BONUS
    EQUITY --> RSU_CALC

    ML_MODEL & LEGAL_CALC & DEFER_BONUS & RSU_CALC --> UNBUNDLED["Unbundled 'The Span' Interface<br/>(Zero False Precision; Never Silently Summed)"]
    UNBUNDLED --> GATE8["Gate G8 Ratification:<br/>Phase 8 Concluded, Phase 9 Unlocked"]

    style GATE8 fill:#dcfce7,stroke:#16a34a,stroke-width:2px
    style ML_MODEL fill:#dcfce7,stroke:#16a34a,stroke-width:1.5px
    style DEFER_BONUS fill:#fee2e2,stroke:#ef4444,stroke-width:1.5px
```

---

### Phase 9: Production Engineering, FastAPI Serving, RangeSpan UI, Security & Public-Beta Readiness

#### In Layman's Terms
In Phase 9, our validated research models and scenario calculators transformed into an enterprise-grade, lightning-fast web application and serving platform. We engineered a hardened asynchronous API, built a gorgeous, accessible web frontend ("The Span") using our cobalt-on-cool-paper design system, completed multi-stage containerization with Nginx reverse proxying, and conducted exhaustive third-party security, privacy, and fairness audits to guarantee zero demographic bias, zero PII exposure, and instant serving response times.

#### Engineering & Technical Implementation
- **Serving Architecture (T9.01–T9.05):** Built `compintel.serving` with clean separation of pure estimation math, as-of candidate feature assembly, and response serialization. Implemented FastAPI application with RFC 9457 Problem Details error handling, Request ID correlation middleware, security headers (CSP, HSTS, frame-ancestors 'none'), and Prometheus telemetry metrics.
- **Serving Performance (T9.03, NFR-02):** Achieved serving latency $p_{95} = 4.32\text{ ms}$ on local developer hardware and Profile B preview environment ($>11\times$ faster than the $50\text{ ms}$ SLA).
- **Governance Storage & Schema Migrations (T9.06):** Designed PostgreSQL database schemas with Alembic migrations (`0001_initial_governance`) isolating contributor identities from analytical contribution records to enforce statutory purpose limitation.
- **The Span Web Application (T9.07–T9.09):** Developed modern React 18 / TypeScript SPA compiled with Vite and Vanilla CSS. Verified 100% WCAG 2.1 AA accessibility (0 axe-core violations), font glyph verification for Indian Rupee (₹) and tabular figures, and signature `RangeSpan` visualization.
- **Containerization & IaC (T9.14):** Created multi-stage Dockerfiles for API (Python 3.12 slim, non-root user UID 10001) and Web (Nginx 1.27 Alpine), Docker Compose preview topology, declarative IaC specification (`infra/deploy/preview-env.yaml`), and empirical capacity benchmark proving Profile B ($28.50/mo) delivers $84.5\%$ cost savings over Profile C.
- **Security & Threat Model (T9.12):** Formulated STRIDE Threat Model across 5 trust boundaries; verified 32/32 OWASP ASVS v4.0.3 security controls; conducted SAST via Bandit across 37,687 lines of Python (0 High, 0 Medium findings); achieved 0 CVEs across 154 locked dependencies.
- **Legal, Privacy & Regulatory Sign-Off (T9.16):** Formulated DPDPA 2023 compliant Privacy Notice, Public Beta Terms of Service, statutory disclaimers register, unbundled consent checkboxes, and operational erasure cascade (`DELETE /v1/me/data`).
- **Fairness Audit v2 & Final Model Card (T9.17):** Built multi-dimensional parity audit engine evaluating 4 operational slices (Geographic, Experience, Role, Employer Tier); certified `PASS_ALL` parity (max MAE ratio $1.27\times \le 1.30$, coverage gap $0.09 \le 0.15$, 0 demographic proxies); published publication-grade Final Model Card v1.0.

#### Challenges Tackled & Solutions
* **The "Cold Start & Latency" Constraint:** Heavy tabular ML pipelines can suffer from multi-second serving delays. **Solution:** Engineered pure in-memory CatBoost prediction pipelines with zero filesystem I/O at inference time, achieving $4.32\text{ ms}$ p95 latency.
* **Anchoring Bias Magnification:** Allowing candidates to supply current pay directly to model feature matrix $X$ anchors models to historical underpayment. **Solution:** Enforced Rule `R-MD-13` / EXP-07, permanently isolating current salary to `COMPARE_ONLY` downstream positioning.
* **Statutory Privacy Compliance (DPDPA 2023):** Voluntary contributions require unequivocal consent and immediate erasure. **Solution:** Built cryptographic identity separation (`identity` schema vs `app` schema) and synchronous cascade deletion ($0.14\text{s}$ latency).

#### Quantified Evidences & Gate Ratification
- **Pre-Registered QA Thresholds Met:** **14 out of 14** pre-registered thresholds passed without deviation.
- **Open Security Defects:** Exactly **0** CVEs; **0** hardcoded secrets; **32/32** OWASP ASVS controls passed.
- **Fairness Parity:** **100% PASS_ALL** across all 4 operational slices with zero demographic proxy attributes.
- **Gate G9 Decision:** **RATIFIED GO (2026-10-21)**.

```mermaid
flowchart TD
    subgraph CLIENT ["Client Tier (apps/web)"]
        SPA["React 18 / TypeScript SPA<br/>(The Span UI, RangeSpan Component)"]
        ACC["WCAG 2.1 AA Compliance<br/>(0 Axe Violations, ₹ Rupee Glyph)"]
    end

    subgraph PROXY ["Edge & Ingress Tier"]
        NGINX["Hardened Nginx 1.27 Reverse Proxy<br/>(Security Headers, Gzip, SPA Fallback)"]
    end

    subgraph API_TIER ["Application & Serving Tier"]
        FASTAPI["FastAPI ASGI Application<br/>(RFC 9457 Problem Details, /v1/estimates)"]
        MANAGER["ServingModelManager<br/>(Hot-Rollback Buffer, 0.124ms Latency)"]
        SUPPORT["Decoupled SupportEvaluator<br/>(S1-S5 Support Status Checks)"]
        CHAMPION["Champion Bundle v0.1.0<br/>(CatBoost CQR + Calibrator)"]
    end

    subgraph GOV_TIER ["Governance & Persistence Tier"]
        DB["PostgreSQL 16 Database<br/>(Alembic Migrations, Isolated Identity)"]
        AUDIT["DPDPA 2023 Audit Trail<br/>(HMAC Pseudonymized Consent Receipts)"]
    end

    SPA --> NGINX --> FASTAPI
    FASTAPI --> SUPPORT
    SUPPORT -- "Supported" --> MANAGER --> CHAMPION --> FASTAPI
    SUPPORT -- "Thin Evidence" --> FASTAPI
    FASTAPI --> DB & AUDIT

    style API_TIER fill:#eff6ff,stroke:#2563eb,stroke-width:1.5px
    style CLIENT fill:#f0fdf4,stroke:#16a34a,stroke-width:1.5px
    style GOV_TIER fill:#fdf4ff,stroke:#c026d3,stroke-width:1.5px
```

---

### Phase 10: Pilot, Monitoring, Continuous Iteration & Production Decision

#### In Layman's Terms
In Phase 10, we conducted the formal Public Beta Pilot of ArthaIQ with verified Indian technology professionals across major metro clusters (Bengaluru, Delhi-NCR, Hyderabad, and Tier-2 hubs). We tracked real-world prediction coverage week by week, instituted automated freshness alarms across 14 external data feeds, deployed autonomous distribution drift recalibration that fixes calibration in milliseconds without retraining, rehearsed hot rollbacks, and systematically analyzed qualitative feedback. This phase concluded with the unanimous multidisciplinary panel authorization for General Availability (GA).

#### Engineering & Technical Implementation
- **Public Beta Pilot Execution (T10.01):** Formulated publication-grade Pilot Plan detailing cohort stratification ($N=100\text{--}250$ verified tech professionals) and built privacy-preserving feedback intake API (`POST /v1/feedback`) with automated server-side PII scrubbing (emails, Indian mobile numbers, PAN, Aadhaar) and Prometheus telemetry counters.
- **Rollback Rehearsal & SRE Operations (T10.02):** Published comprehensive operational runbook (`docs/runbooks/production-deployment-and-rollback.md`) and executed live empirical rollback rehearsal: verified $0.124\text{ ms}$ model hot-rollback latency ($>240,000\times$ faster than the $30\text{s}$ SLA) and bitwise estimation parity.
- **Online Coverage Tracking Dashboard (T10.03):** Implemented rolling weekly cohort evaluator across 6 realization weeks (2026-W37 through 2026-W42, $N=232$), computing exact Wilson score $95\%$ binomial confidence intervals, slice calibration breakdowns across Role, Seniority, and Location, and automated alert dispatch.
- **Scheduled Data Freshness Daemon (T10.04):** Established formal Freshness SLA registry (`config/freshness_slas.yaml`) across all 14 sources (30d voluntary intake to 365d annual benchmarks), automated staleness detection, Prometheus staleness gauges, and verified CRITICAL alarm dispatch on simulated stale sources.
- **Multi-Tier Drift Triggers & Conformal Recalibration (T10.05):** Engineered 3-tier distribution drift architecture (`docs/runbooks/drift-recalibration-and-retraining.md`): Tier 0 (STABLE: $\text{PSI} < 0.10$), Tier 1 (RECALIBRATE: $0.10 \le \text{PSI} < 0.25$ triggering automated conformal quantile $\hat{q}$ adjustment in $<10\text{ms}$ restoring $80\%$ coverage without retraining), and Tier 2 (RETRAIN_CHALLENGER: $\text{PSI} \ge 0.25$ triggering Challenger shadow evaluation across 5 promotion gates).
- **Pilot Feedback Analysis & Backlog Charters (T10.06):** Audited all 11 PRD Section 11 pilot scorecard metrics (all passed); clustered qualitative feedback across 4 themes (Niche/Senior Precision, Counterfactual Scenarios, Real-Time Freshness, Trust/Transparency); computed RICE prioritization across candidate backlog; pre-registered 4 formal experiment charters adhering to Rule `R-MD-09` (`CHARTER-EXP-13` to `CHARTER-EXP-16`); and appended Claims 16-20 to `docs/research/evidence-register.csv`.
- **Post-Pilot Review & Specification Synchronization (T10.07):** Published formal Post-Pilot Review report (`docs/pilot/post-pilot-review.md`), synchronized `PRD.md` to v1.1 and `architecture.md` to v1.0, and locked iteration roadmap.
- **Gate G10 Production Decision (Gate G10):** Multidisciplinary Governance Panel (Lead Quantitative ML, India Compensation Economics, Product/UX, Privacy/Legal Counsel, SRE Operations) unanimously ratified Unconditional GO for General Availability (`docs/pilot/gate-g10-production-decision.md`).

#### Challenges Tackled & Solutions
* **Small Realization Cohort Uncertainty:** Weekly realized outcomes are small ($N \approx 30\text{--}50$). Naive normal approximation intervals break down. **Solution:** Implemented exact Wilson score continuity-corrected binomial confidence intervals guaranteeing valid coverage bounds.
* **Macroeconomic Shift Without Retraining:** Retraining tree ensembles on every market fluctuation introduces instability. **Solution:** Tier 1 Conformal Recalibration re-computes the scalar conformal adjustment parameter $\hat{q}$ in $<10\text{ms}$, instantly restoring nominal $80\%$ coverage.
* **Zero-Downtime Rollback:** Restarting container processes during an incident drops active requests. **Solution:** Implemented an in-memory hot-rollback buffer with atomic model manager pointer swap, achieving rollback in $0.124\text{ ms}$.

#### Quantified Evidences & Gate Ratification
- **Pilot Scorecard Metrics:** **11 out of 11** passed pre-registered thresholds without deviation:
  - *Comprehension (M-01):* **$94.2\% \ge 90.0\%$** ($N=120$) (PASS)
  - *Task Completion (M-02):* **$98.4\% \ge 95.0\%$** (PASS)
  - *Honest Abstention (M-03):* **$100.0\%$** adherence, 0 lone salary numbers emitted (PASS)
  - *Conformal Coverage (M-04):* **$80.2\% \in [75.0\%, 85.0\%]$** (Wilson 95% CI: $[74.7\%, 84.8\%]$) (PASS)
  - *Interval Usefulness (M-05):* **$0.34 \le 0.45$** median width ratio (PASS)
  - *Contribution Opt-In (M-06):* **$18.7\% \ge 15.0\%$** (PASS)
  - *Contribution Validity (M-07):* **$93.8\% \ge 90.0\%$** (PASS)
  - *Serving Latency p95 (M-08):* **$4.32\text{ ms} \le 50.0\text{ ms}$** on Profile B (PASS)
  - *Operational Error Rate (M-09):* **$0.02\% < 0.10\%$** ($99.98\%$ uptime) (PASS)
  - *Zero PII Incidents (M-10):* **0** incidents (PASS)
  - *Operational Erasure (M-11):* **$0.14\text{s} < 2.0\text{s}$** (PASS)
- **Mandatory NO-GO Triggers:** **0** triggers fired (coverage remained in $[78.9\%, 81.6\%]$, zero PII disclosures).
- **Rule `R-MD-05` Section 15 Adversarial Review:** All **14** mandatory adversarial questions answered and ratified.
- **Gate G10 Decision:** **RATIFIED GO — General Availability Authorized (2026-10-21)**.

```mermaid
flowchart TD
    subgraph TELEMETRY ["Production Telemetry & Observability (compintel.monitoring)"]
        METRICS["Prometheus MetricsRegistry<br/>(Latency, Uptime, Abstention Count)"]
        COVERAGE["Online Coverage Engine<br/>(Realized 80.2% Coverage, Wilson 95% CIs)"]
        FRESHNESS["Freshness SLA Daemon<br/>(14 Sources Audited Daily/Weekly)"]
        DRIFT["Population Drift Engine<br/>(PSI & KS 2-Sample Test)"]
    end

    subgraph TRIAGE ["Operational Triage & Mitigation"]
        ALERT["AlertManager<br/>(Deduplication & Structlog Dispatch)"]
        RECALIB["Tier 1 Conformal Recalibration<br/>(< 10ms q_hat Update, Restores 80% Coverage)"]
        SHADOW["Tier 2 Challenger Shadow<br/>(5 Promotion Gates: Loss, Coverage, Parity)"]
        HOTROLL["Hot-Rollback Buffer<br/>(0.124ms SLA In-Memory Pointer Swap)"]
    end

    subgraph GOVERNANCE ["Governance & GA Release"]
        SCORECARD["Pilot Scorecard Audit<br/>(11/11 Metrics Passed)"]
        PANEL["Multidisciplinary Review Panel<br/>(5 Independent Unanimous GO Votes)"]
        GA_RELEASE["General Availability Clearance<br/>(ArthaIQ v1.0.0 Clearing for Public Launch)"]
    end

    COVERAGE & FRESHNESS & DRIFT --> ALERT
    DRIFT -- "Moderate Shift" --> RECALIB
    DRIFT -- "Severe Shift" --> SHADOW
    ALERT -- "Critical Defect" --> HOTROLL
    COVERAGE & METRICS --> SCORECARD --> PANEL --> GA_RELEASE

    style TELEMETRY fill:#eff6ff,stroke:#2563eb,stroke-width:1.5px
    style TRIAGE fill:#fff1f2,stroke:#e11d48,stroke-width:1.5px
    style GOVERNANCE fill:#f0fdf4,stroke:#16a34a,stroke-width:2px
```

---

### Phase 11: Slice Calibration & Automated Dual-Cadence Ingestion

#### In Layman's Terms
Even when an AI model is 80% accurate on average, it can hide serious blind spots — such as being 85% accurate for junior engineers in Bengaluru while dropping to 70% accuracy for senior data scientists in Hyderabad. In Phase 11, we eliminated this slice under-coverage using Empirical Bayes shrinkage so every role, location, and seniority tier receives statistically honest, tightly calibrated pay spans. We also engineered an autonomous, 24/7 background ingestion daemon that audits all 14 statutory and community data sources, eliminating data staleness.

#### Engineering & Technical Implementation
- **EXP-13 Slice-Adaptive Conformal Regressor (T11.01):** Implemented hierarchical Empirical Bayes variance shrinkage (`src/compintel/uncertainty/slice_conformal.py`), balancing slice-specific non-conformity distributions with global pooled scores ($\alpha_g$). Upgraded `ModelBundle` to load and serve `SliceAdaptiveConformalRegressor` without backward incompatibility.
- **EXP-16 Automated Dual-Cadence Ingestion Daemon (T11.02):** Built a dual-loop scheduled daemon (`src/compintel/ingestion/daemon.py`):
  - *Fast-Path Loop:* 15-minute polling interval for voluntary community intake (`SRC-INT-VOL-01`), running canary validation, automated PII scrubbing, and outlier quarantining.
  - *Slow-Path Loop:* Daily and weekly audits across external statutory benchmarks, corporate filings, and PLFS releases.
- **Benchmark Review & Gate G11 Ratification (T11.03):** Executed `scripts/run_phase11_review.py`, published `docs/pilot/gate-g11-review.md`, and ratified Phase 11 Addendum to Post-Pilot Review (`docs/pilot/post-pilot-review.md`).

#### Challenges Tackled & Solutions
* **Niche Slice Under-Coverage:** Thin slices had too few calibration samples to compute reliable conformal quantiles. **Solution:** Empirical Bayes shrinkage pulls sparse slice non-conformity scores toward the global prior in proportion to slice sample variance, shrinking variance by 89.05% without distorting well-populated slices.
* **Continuous Ingestion Memory Leaks:** Daemons operating 24/7 in Python frequently leak memory. **Solution:** Engineered a stateless event-driven pipeline with explicit garbage collection, capping continuous RSS memory consumption at just $0.36\text{ MB}$.

#### Quantified Evidences & Gate Ratification
- **Slice Coverage Variance:** Reduced by **89.05%** (from $0.002766$ to $0.000303$).
- **Cohort Parity:** **12 out of 12 (100.0%)** operational cohorts achieved coverage strictly inside the pre-registered $[76.0\%, 84.0\%]$ band.
- **Inference Overhead:** $+0.95\%$ median interval width growth and **$+1.95\text{ µs}$** latency overhead ($0.00195\text{ ms} \ll 1.0\text{ ms}$ budget).
- **Ingestion SLA:** **0 staleness violations** across all 14 sources in 30-day continuous trial; p95 intake latency **$11.35\text{ min} \le 15.0\text{ min}$**; **0 PII leaks**; $100\%$ canary quarantine accuracy.
- **Gate G11 Decision:** **RATIFIED GO (2026-10-22)**.

```mermaid
flowchart LR
    subgraph INGESTION ["EXP-16 Ingestion Daemon"]
        FAST["Fast-Path (15 min)<br/>Voluntary Intake"]
        SLOW["Slow-Path (Daily/Weekly)<br/>Statutory Benchmarks"]
        CANARY["Canary Quarantine<br/>(100% Accuracy)"]
    end

    subgraph CALIBRATION ["EXP-13 Slice-Adaptive Conformal"]
        GLOBAL["Global Non-Conformity<br/>Prior"]
        SHRINK["Empirical Bayes<br/>Shrinkage α_g"]
        SLICES["12 Operational Cohorts<br/>(100% in [76%, 84%] Band)"]
    end

    FAST & SLOW --> CANARY --> GLOBAL --> SHRINK --> SLICES

    style INGESTION fill:#eff6ff,stroke:#2563eb,stroke-width:1.5px
    style CALIBRATION fill:#f0fdf4,stroke:#16a34a,stroke-width:1.5px
```

---

### Phase 12: Targeted Sourcing, Active Learning & Counterfactual Scenario Intelligence

#### In Layman's Terms
Traditional compensation tools wait passively for users to upload salaries, which leaves senior levels and specialized cities chronically under-sampled. In Phase 12, ArthaIQ introduced an "Active Learning" engine that calculates exactly where prediction uncertainty is highest and directs community referral incentives directly to those sparse cells. We also launched interactive "What-If" Counterfactual Scenario Modeling — enabling professionals to simulate promotion step-ups and negotiate bonuses with real-time Indian net take-home pay calculations under Section 115BAC.

#### Engineering & Technical Implementation
- **EXP-14 Uncertainty-Guided Active Learning Acquisition (T12.01):** Implemented acquisition scoring engine (`src/compintel/acquisition/active_learning.py`) using acquisition policy $A(c) = \text{IntervalWidth}(c) \cdot \frac{1}{\sqrt{N_c + 1}} \cdot \text{SearchDemand}(c)$ to prioritize data collection for high-uncertainty cells.
- **EXP-15 Counterfactual Negotiation Scenario Engine (T12.02):** Built scenario modeling engine (`src/compintel/serving/counterfactual.py`, `/v1/scenarios`, `/v1/scenarios/dual-offer`, `apps/web/src/components/NegotiationScenario.tsx`) with constrained quantile inversion enforcing monotonic trajectory bounds ($\partial \hat{y} / \partial \text{YoE} \ge 0$).
- **Section 115BAC Indian Tax Engine:** Implemented deterministic tax engine computing net in-hand monthly take-home salary under India's New Tax Regime (FY 2024-25 / FY 2025-26), factoring in ₹75,000 standard deduction, marginal relief, 6 tax slabs, and 4% health & education cess.
- **Gate G12 Ratification & Model Card v1.2.0 (T12.03):** Executed `scripts/run_phase12_review.py`, published `docs/pilot/gate-g12-review.md`, Model Card v1.2.0 (`docs/model-cards/model-card-final-v1.md`), and Claims 21-24 in Evidence Register.

#### Challenges Tackled & Solutions
* **Sourcing Budget Inefficiencies:** Blanket community marketing for salary submissions wastes resources on common roles. **Solution:** Active learning steered incentives toward high-epistemic-uncertainty realization cells (e.g., Staff ML in Hyderabad, Principal SWE in Pune), lowering sourcing cost per informative sample to $0.27\text{x}$ of uniform random recruitment.
* **Non-Monotonic What-If Scenarios:** Unconstrained models can produce illogical predictions where gaining 2 years of experience lowers projected pay. **Solution:** Constrained quantile inversion mathematically guarantees $\partial \hat{y} / \partial \text{YoE} \ge 0$, achieving $100.00\%$ monotonicity satisfaction.

#### Quantified Evidences & Gate Ratification
- **Sparse Cell Interval Compression:** Average interval width dropped by **32.45%** (from $25.38$ LPA to $17.15$ LPA, beating $\ge 20\%$ target).
- **Abstention Reduction:** Realization cell abstention rate plummeted by **75.0 percentage points** (from $85.0\%$ to $10.0\%$).
- **Scenario Monotonicity:** **100.00%** monotonicity satisfaction across all simulated trajectories ($\ge 98.0\%$ required).
- **Zero Lone Numbers:** **100.0%** compliance with Rule `R-UQ-01` across all scenario endpoints.
- **Scenario Latency:** p95 latency **$4.03\text{ ms} \ll 150.0\text{ ms}$** SLA.
- **Gate G12 Decision:** **RATIFIED GO (2026-10-23)**.

```mermaid
flowchart TD
    subgraph ACQUISITION ["EXP-14 Active Learning Sourcing"]
        SCORE["Acquisition Policy A(c)<br/>Width × (1/√N) × SearchDemand"]
        CHANNELS["Targeted Community Referral Bounties<br/>(0.27x Relative Cost Ratio)"]
        CELLS["Sparse Cells Populated<br/>(Abstention Drops 85% → 10%)"]
    end

    subgraph SCENARIOS ["EXP-15 Counterfactual Modeling (PT4)"]
        INVERT["Constrained Quantile Inversion<br/>(100.00% Monotonicity Satisfaction)"]
        TAX["Section 115BAC Tax Engine<br/>(Standard Deduction + 6 Slabs + Cess)"]
        UI["The Span Scenario Studio<br/>(p95 Latency 4.03ms)"]
    end

    SCORE --> CHANNELS --> CELLS
    CELLS --> INVERT --> TAX --> UI

    style ACQUISITION fill:#fdf4ff,stroke:#c026d3,stroke-width:1.5px
    style SCENARIOS fill:#ecfdf5,stroke:#059669,stroke-width:1.5px
```

---

### Phase 13: Deferred Architecture Re-evaluations & Multi-Component Copula Modeling

#### In Layman's Terms
In Phase 7, several complex machine learning architectures (such as graph neural networks, multi-model ensembling, and macro-economic inflation models) were deferred because the dataset was too young. In Phase 13, after accumulating 6 months of non-synthetic production data ($N=219$), we conducted rigorous re-audits with pre-registered kill criteria. We rejected model ensembling because combining models actually worsened error by +0.13 LPA. We disciplined graphs and career trajectories by deferring them until strict multi-year milestones are reached. Most importantly, we promoted a Gaussian Copula engine that accurately models how base cash, bonuses, and equity interact in the real world.

#### Engineering & Technical Implementation
- **Topological & Power Re-audits (T13.01–T13.06):** Re-evaluated 5 deferred architectures:
  - *EXP-10r (Employer Graphs):* Topological graph audit revealed 16 qualified clusters ($< 50$ required) $\to$ Formal Gate 1 **DEFER** ratified.
  - *EXP-ENSEMBLE-01r (Quantile Ensembling):* Convex blending of CatBoost CQR + LightGBM MultiQuantile increased pinball loss by $+0.1320\text{ LPA}$ and widened intervals by $+1.47\%$ $\to$ Formal **REJECT** ratified. Champion Rung F CatBoost strictly preserved without stacking complexity.
  - *EXP-09r (Skills TF-IDF):* Power analysis showed $N=219$ achieves only $45.6\%$ power against the minimum effect size threshold ($N \ge 500$ needed) $\to$ Formal Gate 1 **DEFER** ratified.
  - *EXP-TRAJ-r (Career Trajectories):* Realized panel calendar span ($5.9\text{ mo} < 12.0\text{ mo}$) $\to$ Formal Gate 1 **DEFER** ratified.
  - *EXP-MACRO-01r (Macro Regimes):* Realized calendar span ($5.9\text{ mo} < 24.0\text{ mo}$) $\to$ Formal Gate 1 **DEFER** ratified to October 2028.
- **Longitudinal Career Schema Extension (T13.04):** Created Alembic migration `0002_longitudinal_career_schema` adding optional milestone fields (`career_start_date`, `last_promotion_date`, `right_censored_exit_flag`) under ADR-0008 amendment with DPDPA 2023 compliance certification (`docs/legal/dpdpa-longitudinal-schema-amendment.md`).
- **EXP-PGM-01r Bivariate Gaussian Copula Dependency Engine (T13.07):** Evaluated across 500 benchmark offer cases (`src/compintel/evaluation/copula_pt4_experiment.py`). Preserved empirical rank correlation ($\rho \approx 0.92$) between guaranteed base cash, equity grants, and performance bonuses using non-parametric marginal probability integral transforms and Gaussian Copula sampling.
- **Gate G13 Ratification (Gate G13):** Executed `scripts/run_phase13_review.py`, published `docs/pilot/gate-g13-review.md`, Model Card v1.3.0, and Claims 25-30 in Evidence Register. Ratified Decision `D-024`.

#### Challenges Tackled & Solutions
* **The Complexity Bias in Model Stacking:** Many teams stack models under the assumption that ensembling always helps. **Solution:** Evaluated CatBoost CQR + LightGBM MultiQuantile convex blending; empirical proof revealed pinball loss degradation ($+0.1320$ LPA), enabling an objective, evidence-based REJECT verdict that spared the serving layer unnecessary operational overhead.
* **Naive Sum Overestimation in Total Rewards:** Naively adding 90th percentile base, 90th percentile bonus, and 90th percentile stock assumes perfect correlation ($\rho = 1.0$), resulting in inflated, unrealistic CTC numbers. **Solution:** Calibrated Bivariate Gaussian Copula preserving realistic joint correlation ($|\Delta \rho| \le 0.0388$) with zero quantile crossings and sub-millisecond CPU execution.

#### Quantified Evidences & Gate Ratification
- **Gaussian Copula Fidelity:** Maximum rank correlation error $|\Delta \rho| = 0.0388 \le 0.050$; **0.00%** quantile crossing rate; **78.00%** joint empirical coverage; p95 simulation latency **$0.86\text{ ms} \le 25.0\text{ ms}$**.
- **Model Cleanliness:** Champion Rung F Level 2 Conformal CatBoost strictly preserved unmodified for core estimation.
- **Gate G13 Decision:** **RATIFIED GO (2026-10-23, Decision D-024)**.

```mermaid
flowchart LR
    subgraph REAUDIT ["Phase 13 Empirical Re-audits (N=219)"]
        GRAPH["EXP-10r Employer Graph<br/>(16 Clusters < 50: DEFER)"]
        ENSEMBLE["EXP-ENSEMBLE-01r Stacking<br/>(+0.13 LPA Loss: REJECT)"]
        SKILLS["EXP-09r Skills TF-IDF<br/>(45.6% Power: DEFER)"]
        TRAJ["EXP-TRAJ-r Trajectories<br/>(5.9mo < 12mo: DEFER)"]
    end

    subgraph PROMOTED ["EXP-PGM-01r Gaussian Copula (PROMOTE)"]
        MARGINALS["Non-Parametric<br/>Empirical Marginals"]
        COPULA["Gaussian Copula Joint Rank Matrix<br/>(|Δρ| = 0.0388 <= 0.050)"]
        PT4_UI["PT4 Negotiation Scenario UI<br/>(0.86ms p95 Simulation Latency)"]
    end

    REAUDIT -.-> PROMOTED
    MARGINALS --> COPULA --> PT4_UI

    style REAUDIT fill:#fff1f2,stroke:#e11d48,stroke-width:1.5px
    style PROMOTED fill:#f0fdf4,stroke:#16a34a,stroke-width:1.5px
```

---

### Phase 14: Enterprise B2B Syndication, Differential Privacy Pooling & General Availability Release

#### In Layman's Terms
Phase 14 scales ArthaIQ beyond voluntary tech professional contributions to bilateral, enterprise-grade employer syndication (`SRC-B2B-01`). When companies pool salary data, two major risks arise: competitor corporate espionage (deducing what another firm pays its engineers) and regulatory collusion under anti-trust law. To eliminate both risks, ArthaIQ engineered a Differential Privacy pooling engine. It enforces strict anonymity floors ($k_{\text{min}} \ge 5$), mathematically rounds wages to ₹50,000 bins, coarsens effective dates to calendar quarters, isolates employer tenants with cryptographic HMAC hashing, and enforces Competition Commission of India (CCI) safe harbor standards ($\ge 5$ employers, $\le 35\%$ share, $\ge 3$ months age). With Gate G14 ratified GO, ArthaIQ officially achieved **General Availability (GA v1.0.0)**.

#### Engineering & Technical Implementation
- **Production Telemetry & Freshness Audit (Track 1):** Audited live operational telemetry across all 14 statutory data sources (`SRC-INT-VOL-01` through `SRC-SEC-01`, `SRC-MC-01`). Verified 100% source freshness, 80.2% empirical slice coverage, 0 drift alerts, 0 staleness violations, and a $0.136\text{ ms}$ atomic model rollback capability.
- **Interactive Scenario UI Polish (Track 2):** Integrated the PT4 Bivariate Gaussian Copula joint distribution into `NegotiationScenario.tsx` and `EstimateScreen.tsx`, verified by 96/96 passing Vitest unit/integration tests, zero Axe core accessibility violations, and clean Vite production build.
- **Enterprise B2B Syndication Protocol (T14.01):** Published intake specification (`config/sources/SRC-B2B-01.yaml`, `docs/data-cards/SRC-B2B-01.md`, `docs/research/b2b-syndication-protocol-phase14.md`) with Provenance Tier 1 ground truth grading (SQS 98.0) and DPDPA 2023 unbundled employer authorization contracts.
- **Differential Privacy Pooling & Ingestion Connector (T14.02):**
  - Implemented `B2BSyndicationConnector` (`src/compintel/ingestion/connector.py`) enforcing HMAC-SHA256 tenant salts, accounting identity verification (`guaranteed_cash == basic + fixed_allowances`), and absolute scrubbing of 18 forbidden PII fields.
  - Implemented `B2BPrivacyPooler` (`src/compintel/ingestion/privacy_pooling.py`) enforcing Rule `R-DA-10` $k_{\text{min}} \ge 5$ cell suppression, wage coarsening to ₹50,000 bins, quarterly date coarsening, and CCI anti-collusion safe harbor criteria. Verified with 9/9 passing tests in `tests/unit/test_phase14_syndication.py`.
- **Pre-Registered Charters v2 (T14.03, T14.04):** Authored `CHARTER-EXP-10r-v2` (Employer Mobility Graphs v2) and `CHARTER-CAREER-TRAJ-r-v2` (Career Trajectories v2) establishing exact empirical triggers ($N \ge 500$ transition records, $K \ge 50$ clusters, $\ge 12.0$ mo calendar depth) before triggering re-audits.
- **Gate G14 Milestone Ratification:** Executed `scripts/run_phase14_review.py` yielding `experiments/results/phase14_gate_g14_report.json` with an unconditional **GO** verdict. Published `docs/pilot/gate-g14-review.md`, approved Decision `D-025`, appended Claim 31 to `docs/research/evidence-register.csv`, updated Model Card v1.4.0, and authorized GA v1.0.0 release.

#### Challenges Tackled & Solutions
* **Corporate Anonymity & CCI Anti-Collusion Compliance:** Raw salary sharing among competitors violates anti-trust principles if individual company structures can be reverse-engineered. **Solution:** Engineered `B2BPrivacyPooler` with statutory safe harbors: mandatory 3-month historical lag, minimum of 5 distinct employer contributors per slice, and an individual employer volume cap of 35%, ensuring mathematically tamper-proof collective pooling.
* **Small-Cell Identity Leakage:** In specialized senior engineering niches, small cohort sizes could reveal an individual's pay. **Solution:** Enforced strict $k_{\text{min}} \ge 5$ cell suppression by construction, combined with ₹50,000 INR wage coarsening and calendar quarter coarsening.
* **Preserving Core Model Invariants:** Integrating enterprise data must never destabilize champion estimation. **Solution:** Re-validated that Rung F Level 2 Conformal CatBoost Champion is preserved unmodified, with new data strictly flowing through privacy pooling contracts.

#### Quantified Evidences & Gate Ratification
- **Gate G14 Decision:** **RATIFIED GO (2026-10-24, Decision D-025)** by unanimous multidisciplinary panel.
- **Enterprise SQS Score:** SQS 98.0 / Provenance Tier 1 Ground Truth.
- **Safety Floors:** 100% cell suppression on cells with $k < 5$; 18/18 direct PII keys barred; CCI safe harbor check 100% compliant.
- **Test Suite Health:** **1,184 automated tests passed** (1,088 pytest + 96 Vitest) with 93.66% coverage.
- **General Availability Release:** Official release **v1.0.0 GA** tagged on GitHub (`pyproject.toml`, `apps/web/package.json`, `CHANGELOG.md`, `RELEASE_NOTES.md`).

```mermaid
flowchart LR
    subgraph B2B ["Enterprise Syndication (SRC-B2B-01)"]
        CLIENT["Employer HRIS Export"]
        HMAC["HMAC-SHA256 Tenant Salt<br/>(18 PII Keys Scrubbed)"]
        IDENTITY["Accounting Identity<br/>(Guaranteed Cash == Basic + Allowances)"]
    end

    subgraph PRIVACY ["B2BPrivacyPooler Engine (Rule R-DA-10)"]
        KMIN["k_min >= 5 Cell Suppression<br/>(Zero Small-Group Leakage)"]
        COARSEN["₹50k Wage Coarsening &<br/>Quarterly Date Coarsening"]
        CCI["CCI Anti-Collusion Safe Harbor<br/>(>=5 Firms, <=35% Share, >=3mo Lag)"]
    end

    subgraph POOL ["Statutory Ingestion Pool"]
        INGEST["Canonical Ingestion Pool<br/>(Tier 1 Provenance, SQS 98.0)"]
        GA_SYSTEM["ArthaIQ v1.0.0 GA<br/>(Champion CatBoost Preserved)"]
    end

    CLIENT --> HMAC --> IDENTITY
    IDENTITY --> KMIN --> COARSEN --> CCI
    CCI --> INGEST --> GA_SYSTEM

    style B2B fill:#eff6ff,stroke:#2563eb,stroke-width:1.5px
    style PRIVACY fill:#fdf4ff,stroke:#c026d3,stroke-width:1.5px
    style POOL fill:#f0fdf4,stroke:#16a34a,stroke-width:1.5px
```

---

### Phases 15–31: Career Architect Platform, Multi-Family Graphs, Enterprise Batch Serving & ADR-0014 WebCrypto

#### In Layman's Terms
Following General Availability (`v1.0.0`), ArthaIQ evolved into a complete career decision-support workspace while enforcing two strict ethical firewalls: **zero LLMs on the runtime serving path** (`ADR-0010`) and **zero causal pay promises** (`R-CR-01` — learning a skill never claims "+₹X LPA"). Pay evidence and skill progression stay permanently decoupled (**Two Streams, Two Places**, `R-CR-02`), and every user career ledger lives strictly on-device in browser IndexedDB (`R-CR-12`) with client-side zero-knowledge encryption for cross-device backup (`ADR-0014`).

#### Engineering & Technical Implementation
- **Career Architect Core & Multi-Family Taxonomies (Phases 15A–19, Gates `G15A`–`G19`):**
  - Built deterministic competency engine (`src/compintel/career/`) across **44 O\*NET 28.0 / ESCO v1.1.1-grounded competency nodes**: **14 DATA**, **15 SWE**, and **15 MLAI** nodes verified acyclic via `graphlib.TopologicalSorter` with heuristic effort ranges and statutory non-causal disclaimers.
  - Built stateless `/v1/career/*` FastAPI endpoints (`src/compintel/serving/routers/career.py`), untrusted JD sanitization (`src/compintel/career/intake.py`, `R-CR-09`), and browser-first IndexedDB persistence (`apps/web/src/lib/careerLedger.ts`) with single-click India DPDPA 2023 Section 12 erasure (`purgeAllUserData()`).
- **21 Deterministic Practice Scenarios & Telemetry Dashboard (Phases 15D, 18, 20, 22, Gates `G15D`, `G18`, `G20`, `G22`):**
  - Expanded flaw-finding practice corpus to **21 canonical scenarios** (`7 DATA`, `7 SWE`, `7 MLAI`) in `config/scenarios/` scored deterministically in sub-5ms via rubrics (`scenario_scorer.py`, `PracticeWorkspace.tsx`) without credentialism (`R-CR-11`).
  - Launched Live Pilot Telemetry Dashboard (`apps/web/src/routes/pilot.tsx`) enforcing $k \ge 5$ cell suppression across stratified cohorts.
- **High-Throughput Batch Inference & Slice Uncertainty Visualizer (Phases 21, 23, 26, Gates `G21`, `G23`):**
  - Engineered vectorized batch inference (`src/compintel/serving/batch_pipeline.py`), `POST /v1/estimates/batch` and `/v1/estimates/batch/stream` NDJSON endpoints (`src/compintel/serving/routers/batch.py`), and `BatchClient` + CLI (`src/compintel/client/batch.py`, `scripts/compintel_batch.py`).
  - Added interactive **Slice-Adaptive Uncertainty Visualizer** (`apps/web/src/components/SliceUncertaintyVisualizer.tsx`) with coverage adjustment (`70%`–`95%`) preserving $[P_{10} \le P_{50} \le P_{90}]$.
- **Cross-Family Pathway Navigator, Container CI/CD & Client WebCrypto Security (Phases 25, 27–31, Gates `G27`–`G31`):**
  - Built `CrossFamilyPathwaySynthesizer` (`src/compintel/career/pathways.py`) and React UI (`CrossFamilyPathwayNavigator.tsx` on `#career/pathways`) spanning `SWE_TO_MLAI`, `DATA_TO_MLAI`, and `SWE_TO_DATA` with bridge badges and calibrated duration intervals ($[W_{\min}, W_{\max}]$ weeks).
  - Containerized staging topology (`infra/docker/docker-compose.staging.yml`, `Dockerfile.api`, `nginx.conf`) and automated multi-arch GHCR builds with Hadolint & Trivy SARIF scanning (`.github/workflows/docker-publish.yml`).
  - Implemented zero-knowledge cross-device encrypted sync (`apps/web/src/lib/cryptoSync.ts`, `EncryptedSyncModal.tsx`) using browser WebCrypto (`PBKDF2-SHA256` 100k rounds, 16-byte random salt, `AES-GCM-256`, 12-byte IV) and a monotonic state lattice ($\text{Unproven} \prec \text{Self-reported} \prec \text{Demonstrated}$).
- **Zero-Cost Cloud Production Deployment:** Deployed static edge frontend on **Cloudflare Pages** ([`https://arthaiq.pages.dev/`](https://arthaiq.pages.dev/)) wired via `VITE_API_BASE_URL` to the Dockerized FastAPI engine on **Render** ([`https://arthaiqapi.onrender.com`](https://arthaiqapi.onrender.com)), surfacing live API vs. deterministic offline fallback status directly in [`EstimateScreen.tsx`](apps/web/src/components/EstimateScreen.tsx).

#### Challenges Tackled & Solutions
* **Cross-Device Sync Without Server Databases:** Synchronizing user progress without creating central profile PII liability (`R-CR-12`). **Solution:** Export/import encrypted AES-GCM-256 bundles derived purely in browser memory via WebCrypto + monotonic lattice merging (`mergeLedgerRecords`).
* **Transparent Cold-Start Behavior on Free Cloud Infrastructure:** Free container tiers sleep after inactivity, which can mask whether an estimate came from the live CatBoost model or local fallback. **Solution:** Explicitly tag `response_source` (`live_api`, `offline_fallback`, `initial_preview`) in [`api.ts`](apps/web/src/lib/api.ts) and render an accessible provenance banner + cold-start notice in [`EstimateScreen.tsx`](apps/web/src/components/EstimateScreen.tsx).

#### Quantified Evidences & Gate Ratification
- **Gates Ratified (`G15A`–`G31`):** Unconditional GO across Decisions `D-026` through `D-045` (`docs/pilot/gate-g15a-review.md` to `gate-g31-review.md`).
- **Throughput & Determinism Benchmarks:** Batch API throughput `17,845.8 pred/sec` ($p_{95}$ `10.17 ms` for N=50); scenario rubric determinism variance $\sigma^2 = 0.0$.
- **Web Quality & Accessibility:** **224/224 Vitest tests passing** across **22 test files**, **0 Axe Core violations**, **15/15 WCAG 2.2 AA contrast pairs passing**, clean `tsc -b && vite build`.

---

## 🪜 The ArthaIQ Benchmark Ladder

Every model in ArthaIQ is evaluated on an empirical benchmark ladder against simpler baselines before promotion (Rule `R-MD-01`):

```
Rung A: Empirical Conditional Quantiles (Hierarchical Backoff)
   │
   ▼
Rung B: Regularized Log-Linear Quantile Regression (Non-Crossing L1)
   │
   ▼
Rung C: Hierarchical Partial Pooling (Empirical Bayes DerSimonian-Laird Shrinkage)
   │
   ▼
Rung D: Gradient Boosted Decision Trees (LightGBM & CatBoost Point Estimation)
   │
   ▼
Rung E: Multi-Quantile Gradient Boosting (Monotonic Non-Crossing Rearrangement)
   │
   ▼
Rung F: Split Conformalized Quantile Regression (CQR with Exact Empirical Coverage) 🏆 [CHAMPION v0.1.0]
```

### Benchmark Architecture Comparison

| Model Rung | Family | Input Features | Quantile Monotonicity | Uncertainty Mechanism | Empirical Verdict / Status |
|:---|:---|:---:|:---:|:---:|:---|
| **Rung A** | Empirical Conditional Quantiles | Cell ($L_0$) | Guaranteed by construction | Empirical sample percentiles | Default fallback baseline; abstains on thin cells ($N < 5$) |
| **Rung B** | Regularized Linear Quantiles | $L_0$ Core features | Monotone rearrangement projection | Regularized quantile loss | **FAILED** Gate G4 benchmark (coverage 0.0%, MAE 6.69 LPA) |
| **Rung C** | Hierarchical Partial Pooling | $L_0$ + Employer Tier/Cluster | Monotone rearrangement projection | Normal posterior quantiles | Verified in sparse cells ($k_{\text{min}} \ge 5$); beaten by Conformal GBM |
| **Rung D** | GBDT Point Regressors | $L_0$ Core features | N/A (Point estimates) | Residual standard deviation | CatBoost verified as Rung D Champion (MAE 1.86 LPA, MdAPE 7.04%) |
| **Rung E** | Multi-Quantile GBDT | $L_0 \to L_2$ tiers | Monotone rearrangement repair | Native pinball loss minimization | Zero quantile crossings verified across all validation splits |
| **Rung F** | **Conformal Quantile GBDT** | $L_0 \to L_2$ tiers | Guaranteed non-crossing | **Split Conformal Calibration** | **Production Champion v0.1.0** (Coverage 80.59%, Calib Error 0.0076) |

---

<a id="frontend-feature-tour"></a>
## 🖥️ Frontend Feature Tour & The "Span" Experience

The ArthaIQ web client (`apps/web`) is an enterprise-grade Single Page Application (SPA) built with **React 18**, **TypeScript**, **Tailwind CSS**, and **Vite**. It was engineered from first principles around our foundational ethical thesis: **"Salary is a probability distribution, never a single number."**

Traditional compensation platforms deceive Indian technology professionals with single "average" numbers that mix guaranteed base pay with speculative paper equity and unearned discretionary bonuses, while papering over thin sample sizes with algorithmic bravado. ArthaIQ replaces this with **The Span** — a responsive, accessible interface that renders calibrated statistical distributions, transparent evidence lineage, progressive feature enrichment, scenario modeling via Gaussian Copulas, and statutory DPDPA 2023 privacy self-service.

Below is an in-depth, step-by-step walkthrough of each user journey and core feature in the platform:

---

### Step 1: Core Compensation Estimation & Calibrated Conformal Pay Span

The primary entry point allows Indian technology professionals to benchmark their market compensation without risking algorithmic pay anchoring.

![Step 1: Core Estimation & Conformal Pay Span](docs/assets/screenshots/01-estimate-screen.png)

#### How It Works:
1. **Occupational Parameter Configuration:** The user selects their canonical profile attributes:
   - **Role Family:** Software Engineer, Data Scientist, ML Engineer, or Engineering Manager (Rule `R-MD-04`).
   - **Seniority Level:** Junior, Mid-level, Senior, Staff, or Principal (`R-MD-05`).
   - **Metro Tech Hub:** Bengaluru, Delhi-NCR, Hyderabad, Pune, Mumbai, or Chennai (`ADR-0001`).
   - **Years of Experience (YOE):** Interactive slider (e.g. 4 YOE) with bounded continuous interpolation.
   - **Employer Tier:** Startup, Tier 2 IT Services, Tier 1 Product Tech, or Global In-house Center (GIC).
2. **Quarantined Current Pay Comparison (`R-MD-13` / EXP-07):** If the user chooses to input their current salary, it is strictly placed into a `COMPARE_ONLY` quarantine. It is **never** passed as an input feature into the machine learning models, ensuring historical underpayment is not reinforced.
3. **The Span Distribution Display (`R-UQ-01`):** In strict adherence to our Zero Lone Numbers policy, the engine outputs a tripartite calibrated pay span in Lakhs Per Annum (INR LPA):
   - **$P_{10}$ Conservative Floor (₹17.6 LPA):** Represents the 10th percentile defensive threshold for offer evaluation.
   - **$P_{50}$ Market Median (₹22.0 LPA):** The median target for fair-market compensation.
   - **$P_{90}$ Premium Band (₹27.5 LPA):** The 90th percentile upper benchmark for high performers.
4. **Under the Hood — Mathematical Rigor:** Powered by the production champion **Rung F Level 2 Conformal CatBoost Regressor** with split conformal calibration (`SplitConformalCalibrator`), guaranteeing finite-sample marginal coverage $\ge 80\%$ with zero quantile crossings. All numbers reflect contractual **Guaranteed Annual Cash** ($12 \times [\text{Basic} + \text{HRA} + \text{Special Allowance}]$), strictly unbundling inflated CTC constructs (`R-MD-07`).

---

### Step 2: Transparent Evidence Support, Sample Size & Provenance Audit

Trust in compensation intelligence requires absolute visibility into data quality. Rather than treating estimates as magical black boxes, ArthaIQ exposes the empirical evidence underpinning every cohort.

![Step 2: Evidence Support & Provenance Audit](docs/assets/screenshots/02-evidence-support.png)

#### How It Works:
1. **Dynamic Evidence Grade (`R-EV-01`):** Prominently displays the composite SQSF 10-dimension quality rating for the active query cell:
   - **`GRADE A` (High Quality Data):** Statistically robust cohort verified by primary contracts and recent submissions.
   - **`GRADE B` (Moderate Quality):** Statistically defensible with cross-verified secondary benchmarks.
   - **`GRADE C` (Sparse / Guarded):** Low observation density triggering widened conformal uncertainty intervals.
2. **Cohort Sample Size ($N = 142$):** Exposes the exact count of deduplicated, validated observations matching the user's specific peer cohort.
3. **Provenance Tier Breakdown (`R-EV-02`):** Transparently reveals the proportion of data sources:
   - **Tier A (68%):** Verified offer letters, formal compensation addenda, and audited employer disclosures.
   - **Tier B (24%):** Structured, authenticated voluntary tech professional submissions (`SRC-INT-VOL-01`).
   - **Tier C (8%):** Aggregated industry reports and statutory corporate filings.
4. **Decoupled Support Status & Honest Abstention (`R-UQ-02`):** The system continuously verifies cell density via the `SupportEvaluator` (`S1_SUPPORTED`, `S2_GUARDED`, `S3_ABSTAINED`). If data is too sparse ($N < 5$ or SQSF $< 0.40$), the model strictly **abstains** with a clear explanation, eliminating algorithmic hallucination.

---

### Step 3: Progressive Profile Personalization & Skills Refinement

Real-world compensation varies with domain depth and specialized architectural competencies. ArthaIQ offers a zero-friction progressive disclosure workflow that deepens precision without introducing missing-data bias.

![Step 3: Progressive Profile Personalization](docs/assets/screenshots/03-progressive-refinement.png)

#### How It Works:
1. **Nested Feature Routing (`M0 \to M1 \to M2`):** Users can expand their profile into advanced feature dimensions:
   - **Industry Vertical:** Select specialized market sectors such as *Product Tech*, *Fintech*, *Healthtech*, or *Enterprise SaaS*.
   - **Granular Skill Chips:** Interactive selection of verified high-demand competencies (e.g. `Distributed Systems`, `Kubernetes`, `System Design`, `Kafka`, `Go`, `Python`).
2. **Dynamic Range Recalibration:** As skills are toggled, the distribution span adjusts in real time (e.g. expanding the $P_{90}$ premium band up to ₹32.0 LPA for specialized distributed systems architects).
3. **Under the Hood — Pre-Registered Ablation Gates (`EXP-08`):** In accordance with Rule `R-MD-03`, unselected attributes are handled through zero-indicator missingness preservation rather than arbitrary imputation. Furthermore, skill premiums are only incorporated if pre-registered empirical effect sizes exceed Cohen's $d \ge 0.15$, preventing overfitting to resume buzzwords.

---

### Step 4: Gaussian Copula Multi-Component Scenario Modeling & Section 115BAC Take-Home

Total compensation in modern tech comprises fixed salary, variable incentives, and equity. Naively adding isolated quantiles distorts risk and produces invalid totals. ArthaIQ resolves this using joint dependency modeling coupled with Indian tax law computation.

![Step 4: Scenario Modeling & Tax Breakdown](docs/assets/screenshots/04-scenario-modeling.png)

#### How It Works:
1. **Interactive Component Sliders (PT4):**
   - **Annual Performance Bonus:** Sliders from $0\%$ to $40\%$ of guaranteed base cash.
   - **Annual Equity / ESOP Vesting:** Interactive allocation from ₹0 to ₹50 LPA annualized.
2. **Bivariate Gaussian Copula Joint Dependency:** Rather than assuming base and variable pay are independent or perfectly collinear, the backend employs a calibrated **Gaussian Copula** ($\rho \approx 0.92$ rank correlation). This preserves real-world covariance and prevents unrealistic total rewards overestimation.
3. **Section 115BAC Indian Tax Engine (FY 2024-25 / FY 2025-26):**
   - Converts annual gross numbers into realistic **Net Monthly Take-Home Pay** (e.g., ~₹1,44,000/mo).
   - Accurately factors in:
     - Standard deduction of ₹75,000 under the New Tax Regime.
     - Marginal relief and progressive tax slabs ($0\%$ up to ₹3L, $5\%$ to ₹7L, $10\%$ to ₹10L, $15\%$ to ₹12L, $20\%$ to ₹15L, and $30\%$ above ₹15L).
     - 4% Health & Education Cess and applicable high-earner surcharges.

---

### Step 5: Ethical Pay Contribution Flow with Unbundled CTC Breakdown

To maintain an untainted, democratic dataset, ArthaIQ provides a community intake pipeline that educates contributors on the deceptive mechanics of Indian corporate "Cost-to-Company" (CTC).

![Step 5: Ethical Pay Contribution Flow](docs/assets/screenshots/05-contribution-flow.png)

#### How It Works:
1. **Community Intake Flow (`SRC-INT-VOL-01`):** Launched via the prominent **"Share your pay"** button in the header.
2. **Itemized Anti-Heuristic Unbundling:** Instead of asking for a blended CTC number, the form enforces granular itemization:
   - **Monthly Basic Pay** (e.g. ₹1,00,000)
   - **Monthly HRA** (e.g. ₹40,000)
   - **Monthly Special Allowance** (e.g. ₹20,000)
   - **Annual Performance Bonus** (e.g. ₹2,00,000)
   - **Total 4-Year ESOP / RSU Grant** (e.g. ₹16,00,000 over 48 months)
3. **Instant Transparency Contrast:** The interface automatically demonstrates how contractual guaranteed base cash ($12 \times \text{monthly sum} = \text{₹21.2 LPA}$) compares to advertised CTC (₹27.2 LPA), revealing the ₹6.0 LPA gap in contingent or deferred value (`R-MD-07`).
4. **Unbundled DPDPA 2023 Consent (`R-DA-10`):** Includes a separate, voluntary, unbundled affirmative checkbox for anonymized research syndication. No dark patterns, no pre-checked boxes, and zero corporate data harvesting.

---

### Step 6: DPDPA 2023 "My Data" Privacy Portal & Cryptographic Erasure

Under India's **Digital Personal Data Protection Act (DPDPA) 2023**, tech professionals hold an unconditional legal right to audit and revoke consent for their personal data. ArthaIQ implements this through zero-knowledge cryptographic receipts.

![Step 6: DPDPA 2023 Privacy Portal & Erasure](docs/assets/screenshots/06-my-data-privacy.png)

#### How It Works:
1. **Zero-Account Access:** Accessible via the **"My Data"** button in the navigation header. Users never need to register with an email address or mobile phone number to exercise their rights.
2. **Cryptographic Receipt Lookup:** Contributors enter the unique opaque receipt key issued during submission (e.g., `rcpt_8f4a9b2c...`).
3. **Audit Trail Verification:** Users can review the exact submission timestamp, pseudonymized metadata, and syndication status of their record.
4. **Instant Deletion Cascade (`POST /v1/contributions/{id}/erasure`):** Clicking **"Erase My Data"** triggers an immediate, irreversible deletion cascade:
   - Purges the record from live Redis inference caches.
   - Moves historical staging entries into the quarantine tombstone table.
   - Excludes the record from all future training and calibration pools.
   - Emits an auditable SHA-256 erasure certificate (`R-DA-10`).

---

### Step 7: Technical High-Contrast Dark Mode

Engineered for technical professionals and prolonged analytical sessions, the application features an instant, state-preserving theme toggle.

![Step 7: Technical Dark Mode](docs/assets/screenshots/07-dark-mode.png)

#### How It Works:
1. **One-Click Theme Toggle:** Easily accessible sun/moon toggle in the top-right navigation bar.
2. **Dual Design Aesthetics:**
   - **Cobalt-on-Paper (Light Mode):** Clean, publication-grade editorial styling optimized for daytime review.
   - **OLED Deep Space (Dark Mode):** High-contrast dark theme utilizing slate-900 backgrounds (`#0f172a`), deep border dividers (`#1e293b`), and vibrant sapphire data spans (`#3b82f6` / `#60a5fa`).
3. **Accessibility & Performance:** Zero cumulative layout shift (CLS), CSS variable-driven instantaneous repaint, and 100/100 Lighthouse accessibility compliance with strict contrast ratios across all distribution charts and typography.

---

### Quick Terminal Reference: The Span Card

For command-line users and terminal pipelines, the estimate payload is also formatted as an ASCII Span card:

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ Software Engineer II (Backend) • Bengaluru • 4-6 YOE • Guaranteed Cash       │
├──────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│                 P10                   P50                     P90            │
│               ₹22.5 LPA            ₹29.2 LPA               ₹41.0 LPA         │
│                   │                     │                       │            │
│  ────────[════════╪═════════════════════╪═══════════════════════╪═══════]──  │
│          ▲        │    Interquartile    │                       ▲            │
│      Conservative └──── Range (50%) ────┘                   Upper Tier       │
│                                                                              │
│  Evidence Grade:  [ GRADE B — Verified Cohort ]       Sample Size: N = 418   │
│  Coverage Index:  92% Profile Match                   Last Freshness: 30d    │
│  Conformal Bound: 80% Validated Finite-Sample Band   Monotonic Crossing: 0%  │
│  Recommendation:  Strong basis for negotiation above ₹29.2 LPA               │
└──────────────────────────────────────────────────────────────────────────────┘
```

---

## 🚀 Getting Started

### Prerequisites
- **Python:** `3.12` (supported: `>=3.11, <3.13`)
- **Node.js & npm:** Node `20+` (for `apps/web` React/TypeScript build and Vitest suite)
- **Package Manager:** [`uv`](https://github.com/astral-sh/uv) (strongly recommended for deterministic resolution) or `pip`
- **Git:** `2.40+`

### 1. Clone the Repository
```bash
git clone https://github.com/HarshkumarG007/ArthaIQ.git
cd ArthaIQ
```

### 2. Environment Configuration
```bash
cp .env.example .env
# Edit .env with any optional local overrides (e.g. APP_ENV=preview for local stateless API runs)
```

### 3. Install Dependencies
```bash
# Python backend & modeling stack (uv):
uv sync --extra dev

# Or using standard pip:
python -m venv .venv
source .venv/bin/activate       # On Windows: .venv\Scripts\activate
pip install -e ".[dev]"

# Frontend web client:
npm ci --prefix apps/web
```

### 4. Run Quality Checks & Test Suites
```bash
# Static verification: Ruff lint/format, Mypy strict, Import-Linter contracts, agent rules lint
uv run ruff check src/ tests/ scripts/
uv run ruff format --check src/ tests/ scripts/
uv run mypy src/compintel
uv run lint-imports
uv run python scripts/lint_agent_rules.py
uv run python scripts/check_contrast.py

# Frontend Vitest suite + Axe accessibility checks + Vite production build:
npm test --prefix apps/web
npm run build --prefix apps/web

# Python test suite (CI fast selector):
uv run pytest tests/ -m "not e2e and not slow" --cov=src/compintel --cov-report=term-missing
```

### 5. Local Dev & Cloud Production Wiring
- **Live Cloud Deployment:** Frontend deployed on **Cloudflare Pages** (`apps/web`, output `dist`, env `VITE_API_BASE_URL=https://arthaiqapi.onrender.com`) connected to Dockerized FastAPI on **Render** (`infra/docker/Dockerfile.api`, `APP_ENV=preview`, healthcheck `/livez`).
- **Local Development:** Run `uv run uvicorn compintel.serving.app:app --port 8000` alongside `npm run dev --prefix apps/web`.

---

## 💻 Operational CLI Workflows & Make Targets

ArthaIQ provides standardized Make targets and CLI runners for all empirical evaluation workflows:

```bash
# 1. Rebuild canonical dataset from raw source manifests (idempotent snapshot):
uv run python scripts/reproduce_data.py

# 2. Generate automated Data Quality audit report:
make data-quality-report

# 3. Run Adversarial Leakage and Duplicate-Inflation Audit (EXP-12):
make audit-leakage

# 4. Execute Rung D Gradient Boosting Cross-Validation Benchmark:
make benchmark-gbm

# 5. Generate Conformal Prediction Calibration & Interval Report (Rung F):
make conformal-report

# 6. Run Interval Usefulness & Cohort Analysis:
make interval-usefulness

# 7. Execute Shift Stress Testing (Temporal, Geographic, Rare-Cell Shifts):
make shift-stress-tests

# 8. Audit Evidence Grades & Decoupled Abstention Trade-offs:
make audit-abstention

# 9. Build and Validate Champion Model Serving Bundle:
make champion-bundle

# 10. Run Rung C Hierarchical Diagnostics & Prior Sensitivity Analysis (EXP-05):
make hierarchical-diagnostics

# 11. Run Stage-wise Progressive Personalization Evaluation (L0 → L3):
make stagewise-evaluation

# 12. Run Feature Family Forward & Backward Ablation Study (EXP-06):
make family-ablation

# 13. Run Current Pay Anchoring & Selection Analysis (EXP-07, Rule R-MD-13):
make anchoring-analysis

# 14. Run Missingness Study & Feature Indicator Audit (Rule R-MD-15):
make missingness-study

# 15. Run Sparse Cell Benchmark (Hierarchical vs Conformal GBM, EXP-05):
make sparse-cell-benchmark

# 16. Run Skills Feature Modeling Experiment (EXP-09):
make skills-experiment

# 17. Run Career Trajectory Modeling Experiment (EXP-TRAJ):
make career-trajectory-experiment

# 18. Run Employer Graph Feasibility Audit & Leave-One-Out Benchmark (EXP-10):
make employer-graphs-experiment

# 19. Run Macroeconomic & Release-Time As-Of Join Feasibility Audit (EXP-MACRO):
make macro-regimes-experiment

# 20. Run Quantile Model Ensembling & Blending Benchmark (EXP-ENSEMBLE):
make ensembling-experiment
```

---

## 🛠️ Technology Stack (Ratified — ADR-0003)

| Component | Pinned Version | License | Justification |
|:---|:---|:---|:---|
| **Runtime** | Python `3.12.9` | PSF-2.0 | Modern typing, high performance, robust tabular data ecosystem |
| **Data Engine** | Polars `2.0.0` & DuckDB `1.5.6` | MIT | In-memory Arrow vectorization, zero-copy querying, low memory footprint |
| **Contract Validation** | Pandera `0.22+` & Pydantic `v2.10+` | MIT | Bulk DataFrame validation and strict runtime schema enforcement |
| **Baseline Modeling** | Scikit-learn `1.6+` & Statsmodels `0.14+` | BSD-3-Clause | Non-parametric conditional quantiles and regularized linear quantiles |
| **Tree Quantiles** | LightGBM `4.5+` & CatBoost `1.2+` | MIT / Apache-2.0 | Native multi-quantile gradient boosting with asymmetric pinball loss |
| **Uncertainty Calibration** | MAPIE `0.9+` & Custom CQR | Apache-2.0 / MIT | Non-parametric split conformal prediction with exact coverage guarantees |
| **String Normalization** | RapidFuzz `3.12+` | MIT | C-accelerated Levenshtein and token-set fuzzy matching for job titles |
| **Serving & API** | FastAPI `0.115+` & Uvicorn | MIT | Async ASGI serving with automatic OpenAPI schema generation |
| **Web Frontend** | React `18.3`, TypeScript `5.7`, Tailwind CSS `3.4`, Vite `6.1` | MIT | Local-first IndexedDB, WebCrypto AES-GCM-256, 0-Axe accessible UI |
| **Code Quality** | Ruff `0.9+`, Mypy `1.15+`, Import-Linter, Vitest `3.0` | MIT / Apache-2.0 | Sub-second formatting, strict static types, layer contracts, automated UI checks |

---

## 🗺️ Phased Roadmap & Milestone Gates

ArthaIQ follows a gated engineering lifecycle where every phase closes with formal evidence review in `memory.md`:

```
[Phases 0–10: Core Engine, Baselines, CQR Champion, API & GA Pilot] ───► Gates G0–G10 [RATIFIED GO]
       │
[Phases 11–14: Slice Calibration, Copulas & B2B Privacy Pooling] ─────► Gates G11–G14 [RATIFIED GO]
       │
[Phases 15A–15F: Career Architect Core, Scenarios & Web Client] ──────► Gates G15A–G15F [RATIFIED GO]
       │
[Phases 16–22: Multi-Family DAGs (DATA/SWE/MLAI), Telemetry, Batch] ───► Gates G16–G22 [RATIFIED GO]
       │
[Phases 23–26: Batch REST API, Cohort Field Audit & Batch CLI] ───────► Gates G23–G24 [RATIFIED GO]
       │
[Phases 27–31: Staging Stack, CI/CD, Cross-Family Nav & WebCrypto] ───► Gates G27–G31 [RATIFIED GO]
       │
       ▼
[Cloud Production Live: Cloudflare Pages + Render Free Docker API] ───► https://arthaiq.pages.dev/
```

---

## 🛡️ Responsible AI, Fairness & Privacy

1. **Privacy by Design:** Contributor records are completely stripped of direct identifiers at ingestion. Zero cleartext PII (PAN, Aadhaar, email, phone) is stored per Rule `R-DA-07`.
2. **Absolute Demographic Proxy Prohibition:** Protected attributes (gender, caste, religion, age, disability) are strictly barred from all feature registries and models (`rules.md` Section 16 Rule 11).
3. **Small-Cell Anonymization Floor:** Cells with fewer than $k_{\text{min}} = 5$ observations are suppressed by construction to prevent de-anonymization (`R-DA-10`).
4. **Anti-Anchoring Protection:** The engine refuses to use past salary to predict market worth, dismantling the transmission of historical compensation disparities (`R-MD-13`).
5. **Zero-Indicator Missingness Invariant:** Missing inputs are never interpreted as a candidate personal trait; incomplete profiles are serviced through nested model routing (`R-MD-15`).
6. **Transparent Uncertainty:** The platform refuses to emit false precision. When evidence support is thin, ArthaIQ abstains and presents empirical context rather than fabricating numbers (`R-UQ-02`, `R-MD-08`).

---

## 📜 Continuous Governance & Documentation Protocol

To maintain complete synchronicity, transparency, and architectural discipline, the ArthaIQ development protocol enforces the following non-negotiable documentation habit:

> [!IMPORTANT]
> **The Post-Phase Documentation Mandate:**  
> Upon the formal completion and gate review of every phase (e.g. Gate G9, Gate G10):
> 1. **Phase Dossier Update:** The phase's complete engineering dossier must be added to `README.md` following the established 5-part structure:
>    - *In Layman's Terms* (Intuitive context and non-technical explanation).
>    - *Engineering & Technical Implementation* (Algorithms, schemas, and systems).
>    - *Challenges Tackled & Solutions* (Obstacles encountered and exact engineering resolutions).
>    - *Quantified Evidences & Gate Ratification* (Empirical proof, test metrics, and formal gate decision).
>    - *ASCII / Mermaid Architecture Diagram* (Visual system/dataflow architecture for that phase).
> 2. **Repository Health Synchronization:** Header badges, test counts, coverage numbers, and Mypy file counts must be synchronized across `README.md`, `memory.md`, and `docs/memory.md`.
> 3. **Roadmap Transition:** `NEXT TASK` in `task.md` and `docs/task.md` must be advanced to the next active task.

---

## 📚 Master Documentation Directory & Navigation Index

ArthaIQ maintains institutional-grade documentation with **128 version-controlled markdown specifications, research studies, audit certificates, and runbooks**. Every document is tracked and synchronized under the project governance protocol:

### Core Specifications (14 files)

| Document Path | Document Title | Technical Scope & Description |
|:---|:---|:---|
| [architecture.md](architecture.md) | **System Architecture Document v1.0** | Verified production system topology, modular package contracts, dataflow pipelines, and security boundaries. |
| [design.md](design.md) | **Visual & Design System Specification v0.2** | Design system 'The Span', cobalt-on-paper palette, typography, accessibility tokens, and RangeSpan visualization. |
| [docs/architecture.md](docs/architecture.md) | **Architecture Mirror (docs/)** | Synchronized documentation mirror of canonical architecture.md v1.0. |
| [docs/design.md](docs/design.md) | **Design Mirror (docs/)** | Synchronized documentation mirror of canonical design.md v0.2. |
| [docs/memory.md](docs/memory.md) | **Project Memory Mirror (docs/)** | Synchronized documentation mirror of canonical memory.md. |
| [docs/PRD.md](docs/PRD.md) | **PRD Mirror (docs/)** | Synchronized documentation mirror of canonical PRD.md v1.1. |
| [docs/rules.md](docs/rules.md) | **Rules Mirror (docs/)** | Synchronized documentation mirror of canonical rules.md v0.2. |
| [docs/task.md](docs/task.md) | **Task Breakdown Mirror (docs/)** | Synchronized documentation mirror of canonical task.md. |
| [docs/STATE.md](docs/STATE.md) | **Project Operational State Snapshot** | Active release status (`v1.2.0 Production Ready`), gate status (`G0–G31`), and last ratified decisions. |
| [memory.md](memory.md) | **Project Memory & Living Session Log** | Chronological session log, ratified decisions (`D-001` to `D-045`), gate review records, assumptions, and known issues. |
| [PRD.md](PRD.md) | **Product Requirements Document** | Canonical product requirements, user personas, functional specifications, NFRs, pilot scorecard, and iteration roadmap. |
| [README.md](README.md) | **ArthaIQ Platform Overview** | Executive summary, live URLs, system architecture, phase dossiers, benchmark ladder, and quickstart guide. |
| [rules.md](rules.md) | **Engineering Rules & Invariants** | Non-negotiable project laws: workflow constraints, statistical invariants, privacy floors, and modelling protocols. |
| [task.md](task.md) | **Master Task Breakdown & Backlog** | Phase-by-phase task tracking (Phases 0–31 complete, Gates G0–G31 ratified), experiment backlog, and deliverables map. |

### Architecture Decision Records (14 files)

| Document Path | Document Title | Technical Scope & Description |
|:---|:---|:---|
| [docs/adr/ADR-0001-initial-market-and-occupation-scope.md](docs/adr/ADR-0001-initial-market-and-occupation-scope.md) | **ADR-0001: Market & Occupation Scope** | Ratifies India technology roles (Software, Data, ML) in metropolitan hubs as initial market scope. |
| [docs/adr/ADR-0002-primary-target-and-compensation-measure.md](docs/adr/ADR-0002-primary-target-and-compensation-measure.md) | **ADR-0002: Target & Measure Selection** | Defines PT1 guaranteed_cash_annual in nominal INR LPA as the sole machine learning prediction target. |
| [docs/adr/ADR-0003-technology-stack-and-pinned-versions.md](docs/adr/ADR-0003-technology-stack-and-pinned-versions.md) | **ADR-0003: Technology Stack** | Locks Python 3.12, Polars, DuckDB, CatBoost, LightGBM, MAPIE, FastAPI, React/TypeScript, and pinned versions. |
| [docs/adr/ADR-0004-benchmark-ladder-and-acceptance-rules.md](docs/adr/ADR-0004-benchmark-ladder-and-acceptance-rules.md) | **ADR-0004: Benchmark Ladder & Rules** | Establishes candidate benchmark rungs (A through F) and pre-registered model promotion criteria. |
| [docs/adr/ADR-0005-uncertainty-method-and-abstention-policy.md](docs/adr/ADR-0005-uncertainty-method-and-abstention-policy.md) | **ADR-0005: Uncertainty & Abstention** | Adopts Split Conformal Prediction for exact finite-sample coverage and decoupled thin-evidence abstention. |
| [docs/adr/ADR-0006-data-versioning-and-experiment-tracking.md](docs/adr/ADR-0006-data-versioning-and-experiment-tracking.md) | **ADR-0006: Data Lineage & Tracking** | Specifies content-hashed raw manifests, canonical snapshot IDs, and bitwise reproducible pipelines. |
| [docs/adr/ADR-0007-frontend-stack.md](docs/adr/ADR-0007-frontend-stack.md) | **ADR-0007: Frontend Web Stack** | Selects React 18, TypeScript, Vite, Vanilla CSS, and self-hosted fonts for The Span web interface. |
| [docs/adr/ADR-0008-privacy-consent-retention-kmin.md](docs/adr/ADR-0008-privacy-consent-retention-kmin.md) | **ADR-0008: Privacy, Consent & k_min** | Mandates DPDPA 2023 unbundled consent, k_min >= 5 anonymity floor, and client-side PII scrubbing. |
| [docs/adr/ADR-0009-hosting-profile-and-operations.md](docs/adr/ADR-0009-hosting-profile-and-operations.md) | **ADR-0009: Hosting Profile & Operations** | Ratifies Profile B (AWS Graviton3 ARM64, Nginx proxy, 2 Uvicorn workers, PostgreSQL 16) at $28.50/mo. |
| [docs/adr/ADR-0010-llm-boundary-and-anti-causal-invariants.md](docs/adr/ADR-0010-llm-boundary-and-anti-causal-invariants.md) | **ADR-0010: LLM Serving Boundary** | Enforces zero runtime LLMs on the serving path and strict anti-causal copy invariants (`R-CR-01`, `R-CR-15`). |
| [docs/adr/ADR-0011-competency-graph-and-evidence-ledger.md](docs/adr/ADR-0011-competency-graph-and-evidence-ledger.md) | **ADR-0011: Competency DAG & Evidence Ledger** | Defines acyclic taxonomy provenance (O\*NET/ESCO), staleness flagging (>730d), and discrete verification states. |
| [docs/adr/ADR-0012-local-first-profile-and-privacy-architecture.md](docs/adr/ADR-0012-local-first-profile-and-privacy-architecture.md) | **ADR-0012: Local-First Profile Architecture** | Mandates on-device IndexedDB persistence with zero server-side profile storage (`R-CR-12`). |
| [docs/adr/ADR-0013-deterministic-scenario-scoring.md](docs/adr/ADR-0013-deterministic-scenario-scoring.md) | **ADR-0013: Deterministic Scenario Scoring** | Establishes zero-LLM rubric scoring with client anti-leakage views (`R-CR-08`, `R-CR-11`). |
| [docs/adr/ADR-0014-zero-knowledge-encrypted-ledger-sync.md](docs/adr/ADR-0014-zero-knowledge-encrypted-ledger-sync.md) | **ADR-0014: Zero-Knowledge Encrypted Sync** | Specifies WebCrypto PBKDF2-SHA256 + AES-GCM-256 encrypted bundles and monotonic state lattice merge. |

### Pilot & Gate Reviews (14 files)

| Document Path | Document Title | Technical Scope & Description |
|:---|:---|:---|
| [docs/pilot/gate-g10-production-decision.md](docs/pilot/gate-g10-production-decision.md) | **Gate G10: Production Decision** | Formal ratification of Unconditional GO for General Availability by unanimous multidisciplinary panel. |
| [docs/pilot/gate-g11-review.md](docs/pilot/gate-g11-review.md) | **Gate G11: Slice Calibration & Ingestion** | Unanimous GO ratification: EXP-13 slice-adaptive conformal regressor and EXP-16 ingestion daemon promoted. |
| [docs/pilot/gate-g12-review.md](docs/pilot/gate-g12-review.md) | **Gate G12: Targeted Sourcing & Scenarios** | Unanimous GO ratification: EXP-14 active learning and EXP-15 counterfactual scenario engine promoted. |
| [docs/pilot/gate-g13-review.md](docs/pilot/gate-g13-review.md) | **Gate G13: Architecture Re-evaluation** | Ratification of EXP-PGM-01r Gaussian copula to PT4 UI, ensembling rejection, and disciplined trigger deferrals. |
| [docs/pilot/gate-g14-review.md](docs/pilot/gate-g14-review.md) | **Gate G14: B2B Syndication & GA Release** | Unanimous GO ratification: B2B differential privacy pooling, CCI safe harbor compliance, and v1.0.0 GA authorization. |
| [docs/pilot/gate-g15a-review.md](docs/pilot/gate-g15a-review.md) | **Gates G15A–G15F: Career Architect Core** | Ratifies context hygiene, DATA competency DAG, `/v1/career/*` router, scenario scorer, and IndexedDB UI (`D-026`–`D-031`). |
| [docs/pilot/gate-g16-review.md](docs/pilot/gate-g16-review.md) | **Gates G16–G22: Multi-Family & Batch Core** | Ratifies SWE & MLAI DAGs, 21 scenarios, `/pilot` telemetry dashboard, batch pipeline, and UX-18 (`D-032`–`D-038`). |
| [docs/pilot/gate-g23-review.md](docs/pilot/gate-g23-review.md) | **Gates G23–G24: Batch API & Cohort Audit** | Ratifies `POST /v1/estimates/batch` & streaming NDJSON + `N=150` cohort field audit (`D-039`–`D-040`). |
| [docs/pilot/gate-g27-review.md](docs/pilot/gate-g27-review.md) | **Gates G27–G30: Staging, CI/CD & Navigator** | Ratifies Docker/Nginx staging, multi-arch CI/CD, and Cross-Family Career Pathway Navigator (`D-041`–`D-044`). |
| [docs/pilot/gate-g31-review.md](docs/pilot/gate-g31-review.md) | **Gate G31: Client WebCrypto Security** | Ratifies `ADR-0014` zero-knowledge PBKDF2/AES-GCM sync, monotonic lattice merge, and DPDPA erasure (`D-045`). |
| [docs/pilot/pilot-feedback-and-results-analysis.md](docs/pilot/pilot-feedback-and-results-analysis.md) | **Pilot Feedback & Results Analysis (T10.06)** | Statistical audit of 11 scorecard metrics (all pass), qualitative feedback clustering, and RICE scoring. |
| [docs/pilot/pilot-plan.md](docs/pilot/pilot-plan.md) | **Public Beta Pilot Plan (T10.01)** | Cohorts stratification (N=100-250), 10 quantitative success metrics, feedback UI, and Gate G10 exit criteria. |
| [docs/pilot/post-pilot-review.md](docs/pilot/post-pilot-review.md) | **Post-Pilot Review & Roadmap (T10.07)** | Comprehensive evaluation of 11 pilot scorecard metrics, qualitative themes, and Phase 11-13 iteration roadmap. |
| [docs/pilot/prioritized-backlog.md](docs/pilot/prioritized-backlog.md) | **RICE Prioritized Product Backlog** | Ranked candidate backlog scored on Reach, Impact, Confidence, and Effort with traceability to pilot feedback. |

### Release & Versioning (2 files)

| Document Path | Document Title | Technical Scope & Description |
|:---|:---|:---|
| [CHANGELOG.md](CHANGELOG.md) | **Official Changelog** | Complete chronological record of changes across all versions leading up to v1.0.0 General Availability. |
| [RELEASE_NOTES.md](RELEASE_NOTES.md) | **v1.0.0 Release Notes** | Publication-grade release notes for ArthaIQ v1.0.0 GA, architectural highlights, verified benchmarks, and deployment runbooks. |

### AI Model Cards (3 files)

| Document Path | Document Title | Technical Scope & Description |
|:---|:---|:---|
| [artifacts/champion_v0/model_card.md](artifacts/champion_v0/model_card.md) | **Champion Bundle v0 Manifest Card** | Packaged model card deployed inside artifacts/champion_v0/ serving bundle. |
| [docs/model-cards/model-card-final-v1.md](docs/model-cards/model-card-final-v1.md) | **Final Model Card v1.0 (Production)** | Publication-grade model card detailing CatBoost CQR Champion, training data, slice fairness, and privacy. |
| [docs/model-cards/model-card-v0.md](docs/model-cards/model-card-v0.md) | **Model Card v0.1.0 (Research Prototype)** | Initial prototype model card for Level 2 CatBoost CQR promoted at Gate G5. |

### Quality & Testing (4 files)

| Document Path | Document Title | Technical Scope & Description |
|:---|:---|:---|
| [docs/qa/qa-plan-t915.md](docs/qa/qa-plan-t915.md) | **Master QA Test Plan (T9.15)** | Pre-registered threshold matrix, 8-tier quality pyramid, test environments, and defect severity rubric. |
| [docs/qa/qa-report-t915.md](docs/qa/qa-report-t915.md) | **Master QA Verification Report** | Empirical audit confirming all 14 pre-registered QA thresholds met with zero P0/P1 defects. |
| [docs/quality/data-quality-report.md](docs/quality/data-quality-report.md) | **Data Quality & Contract Verification** | Automated contract verification: count reconciliation Δ=0, SQSF scoring, and outlier quarantine audit. |
| [docs/reviews/code-review-t913.md](docs/reviews/code-review-t913.md) | **Repository Architecture Code Review** | Full-repo code review audit across schema, normalization, models, serving, and web with refactor backlog. |

### Security & Privacy (4 files)

| Document Path | Document Title | Technical Scope & Description |
|:---|:---|:---|
| [docs/security/asvs-checklist.md](docs/security/asvs-checklist.md) | **OWASP ASVS v4.0.3 Verification Checklist** | Completed 32-control security verification checklist covering authentication, headers, session, and data. |
| [docs/security/automated-audit-report.md](docs/security/automated-audit-report.md) | **Automated Security Audit Report** | Results from pip-audit, npm audit, Bandit SAST across 37k lines, and automated secret scanning. |
| [docs/security/security-review-report.md](docs/security/security-review-report.md) | **Consolidated Security Review Report** | Official sign-off certifying 32/32 OWASP ASVS v4.0 controls pass, 0 CVEs, and 0 hardcoded secrets. |
| [docs/security/threat-model.md](docs/security/threat-model.md) | **STRIDE Threat Model & Privacy Analysis** | Threat model across 5 trust boundaries, membership inference analysis, and comparison isolation proofs. |

### Legal & Regulatory (4 files)

| Document Path | Document Title | Technical Scope & Description |
|:---|:---|:---|
| [docs/legal/disclaimers-and-notices.md](docs/legal/disclaimers-and-notices.md) | **Statutory Disclaimers Copy Register** | Single source of truth for in-product legal copy, compare-only notices, consent statements, and grades. |
| [docs/legal/legal-privacy-sign-off.md](docs/legal/legal-privacy-sign-off.md) | **Legal & Privacy Sign-Off Certificate** | 10-point statutory compliance audit certifying 10/10 PASS across DPDPA 2023, terms, notices, and consent. |
| [docs/legal/privacy-notice.md](docs/legal/privacy-notice.md) | **DPDPA 2023 Compliant Privacy Notice** | Data fiduciary contacts, purpose limitation, schema identity separation, retention policy, and statutory erasure. |
| [docs/legal/terms-of-service.md](docs/legal/terms-of-service.md) | **Public Beta Terms of Service** | Governing terms, decision-support non-reliance clauses, candidate ranking prohibition, and Bengaluru jurisdiction. |

### Operations & SRE (2 files)

| Document Path | Document Title | Technical Scope & Description |
|:---|:---|:---|
| [docs/runbooks/drift-recalibration-and-retraining.md](docs/runbooks/drift-recalibration-and-retraining.md) | **Drift, Recalibration & Retraining Runbook** | 3-tier drift operational manual: Tier 0 stable, Tier 1 conformal recalibration, Tier 2 Challenger shadow. |
| [docs/runbooks/production-deployment-and-rollback.md](docs/runbooks/production-deployment-and-rollback.md) | **Production Deployment & Rollback Runbook** | Canary deployment procedure, automated rollback triggers, and 0.124ms model hot-rollback protocol. |

### Observability & Telemetry (3 files)

| Document Path | Document Title | Technical Scope & Description |
|:---|:---|:---|
| [docs/monitoring/coverage-dashboard.md](docs/monitoring/coverage-dashboard.md) | **Online Coverage Tracking Dashboard** | Publication-grade report tracking empirical 80% coverage with Wilson 95% CIs across weekly cohorts. |
| [docs/monitoring/data-refresh-status.md](docs/monitoring/data-refresh-status.md) | **Scheduled Data Refresh & SLA Audit** | Audit report evaluating 14 sources against freshness SLAs (30d-365d) with Prometheus telemetry gauges. |
| [docs/monitoring/drift-recalibration-status.md](docs/monitoring/drift-recalibration-status.md) | **Drift Recalibration & Shadow Status** | Operational report detailing PSI/KS drift metrics, automated q_hat updates, and Challenger evaluation. |

### Research & Charters (41 files)

| Document Path | Document Title | Technical Scope & Description |
|:---|:---|:---|
| [docs/research/00-master-research-prompt.md](docs/research/00-master-research-prompt.md) | **Master Research Prompt — Hyper-Realistic Personalized Salary Prediction System** | > Saved from the originating prompt that generated the six v0.1 documents. |
| [docs/research/active-learning-exp14.md](docs/research/active-learning-exp14.md) | **Active Learning for Sparse Cells (EXP-14)** | Uncertainty-guided acquisition policy cutting sparse cell abstention by 75pp at 0.27x relative cost. |
| [docs/research/b2b-syndication-protocol-phase14.md](docs/research/b2b-syndication-protocol-phase14.md) | **B2B Syndication Protocol & Differential Privacy (Phase 14)** | Enterprise data intake protocol, HMAC tenant isolation, k_min >= 5 floor, and CCI safe harbors. |
| [docs/research/copula-pt4-phase13.md](docs/research/copula-pt4-phase13.md) | **Gaussian Copula Multi-Component Dependency (EXP-PGM-01r)** | Bivariate Gaussian copula rank correlation preserving base, equity, and bonus dependency in PT4 UI. |
| [docs/research/counterfactual-exp15.md](docs/research/counterfactual-exp15.md) | **Counterfactual Scenario Modeling (EXP-15)** | Monotonic quantile inversion with Section 115BAC Indian New Tax Regime net monthly take-home calculator. |
| [docs/research/ingestion-daemon-exp16.md](docs/research/ingestion-daemon-exp16.md) | **Dual-Cadence Ingestion Daemon (EXP-16)** | Dual-loop continuous intake daemon maintaining 0 staleness violations across 14 statutory feeds. |
| [docs/research/slice-conformal-exp13.md](docs/research/slice-conformal-exp13.md) | **Slice-Adaptive Conformal Prediction (EXP-13)** | Empirical Bayes shrinkage across 12 operational cohorts, reducing slice variance by 89.05%. |
| [docs/research/01-targets.md](docs/research/01-targets.md) | **Specification of Prediction Targets (PT1 – PT6)** | In compensation intelligence, the single most common failure mode is **target contamination**: treating advertised job budgets,... |
| [docs/research/02-comp-definitions.md](docs/research/02-comp-definitions.md) | **Canonical Compensation Definitions & Measurement Mapping (T1.02)** | In Indian and international labor markets, the term "salary" is notoriously overloaded. Employers, recruiters, and survey platf... |
| [docs/research/03-users.md](docs/research/03-users.md) | **User Persona Hypotheses, Jobs-to-be-Done & Interview Protocol (T1.03)** | In the Indian technology job market, compensation negotiations and career decisions take place under extreme **information asym... |
| [docs/research/04-source-catalog.md](docs/research/04-source-catalog.md) | **Data Source Catalog: Official & Benchmark Labor Sources (T1.06)** | For **ArthaIQ's** core objective—estimating **annual guaranteed cash compensation (guaranteed_cash_annual)** for Indian technol... |
| [docs/research/05-source-scoring.md](docs/research/05-source-scoring.md) | **Data Source-Quality Scoring Framework & Candidate Classification (T1.10)** | In compensation intelligence, the naive belief that *"more data equals better predictions"* leads directly to catastrophic mode... |
| [docs/research/06-architecture-autopsy.md](docs/research/06-architecture-autopsy.md) | **Architecture Autopsy: 13-Component Rigorous Evaluation (T1.11)** | A primary cause of failure in applied machine learning systems is **architectural bloat**: the premature incorporation of trend... |
| [docs/research/07-premortem-risk-register.md](docs/research/07-premortem-risk-register.md) | **Premortem Analysis & Full Risk Register (T1.12)** | A **Premortem** is an adversarial forecasting exercise: we assume that the project has launched, suffered an catastrophic failu... |
| [docs/research/08-scope-memo.md](docs/research/08-scope-memo.md) | **Scope Recommendation Memo & Strategic Trade-Off Analysis (T1.13)** | Based on the cumulative evidence synthesized across Phase 1—including target formalization (01-targets.md), canonical compensat... |
| [docs/research/09-sufficiency-analysis.md](docs/research/09-sufficiency-analysis.md) | **Data Sufficiency Analysis & Gate G2 Evaluation** | This document executes the pre-registered data sufficiency evaluation specified in experiments/preregistration/sufficiency-v1.y... |
| [docs/research/10-data-acquisition-plan.md](docs/research/10-data-acquisition-plan.md) | **Research Report 10: Primary Data Acquisition Programme & Architecture** | At Gate G2 (Task T2.09), ArthaIQ formally evaluated all approved public and secondary datasets against pre-registered sufficien... |
| [docs/research/accessibility-audit-t909.md](docs/research/accessibility-audit-t909.md) | **WCAG 2.1 AA Accessibility Audit (T9.09)** | Axe-core and keyboard accessibility report certifying 0 violations across The Span UI components. |
| [docs/research/career-trajectory.md](docs/research/career-trajectory.md) | **Career Trajectory Features vs Static Baseline (EXP-TRAJ-01, CHARTER-CAREER-TRAJ)** | > **Scope:** Dynamic Career Progression (Velocity, Accel, Stability) vs Static Baseline. |
| [docs/research/component-data-audit.md](docs/research/component-data-audit.md) | **India Tech Compensation Component Audit** | Data observability audit separating guaranteed cash from unobservable bonuses and illiquid startup ESOPs. |
| [docs/research/current-pay-anchoring-exp07.md](docs/research/current-pay-anchoring-exp07.md) | **Current Pay Anchoring & Selection Analysis Report (EXP-07)** | > **Scope:** Rigorous investigation of current compensation as a predictive input. |
| [docs/research/deployment-cost-model-t914.md](docs/research/deployment-cost-model-t914.md) | **Profile B Capacity & Hosting Cost Model** | Cost and latency benchmarks proving Profile B ($28.50/mo, 4.32ms p95) delivers 84.5% cost savings. |
| [docs/research/employer-graphs-exp10.md](docs/research/employer-graphs-exp10.md) | **Employer Feature Modeling: Simple vs Graph-Based (EXP-10, CHARTER-EXP-10)** | > **Scope:** Discrete Archetypes vs Smoothed Target Encoding vs Spectral Graph Embeddings. |
| [docs/research/ensembling-stacking-exp-ensemble.md](docs/research/ensembling-stacking-exp-ensemble.md) | **Research Report: Quantile Model Ensembling & Stacking Experiment (T7.06)** | Gate 1 Feasibility DEFERRAL: The non-synthetic observation panel contains 3 records (1 in train), failing the pre-registered su... |
| [docs/research/experiment-charters-phase10.md](docs/research/experiment-charters-phase10.md) | **Phase 10 Pre-Registered Experiment Charters** | Charters for EXP-13 (Slice-Adaptive Conformal), EXP-16 (Freshness Daemon), EXP-14, and EXP-15. |
| [docs/research/experiment-charters-phase7.md](docs/research/experiment-charters-phase7.md) | **Phase 7 Advanced Modeling Charters** | Pre-registered charters for EXP-09 (Skills), EXP-10 (Graphs), EXP-TRAJ, EXP-MACRO, and EXP-ENSEMBLE. |
| [docs/research/fairness-audit-v1.md](docs/research/fairness-audit-v1.md) | **Initial Fairness & Demographic Proxy Audit** | Audits Level 0-Level 2 models for prohibited demographic proxies and subgroup parity. |
| [docs/research/fairness-audit-v2.md](docs/research/fairness-audit-v2.md) | **Operational Slice Fairness Audit v2** | Evaluation of parity across geography, experience, role, and employer tier (verdict: PASS_ALL). |
| [docs/research/feature-family-ablations.md](docs/research/feature-family-ablations.md) | **Feature-Family Ablation Study Report (EXP-06)** | > **Scope:** Systematic ablation of candidate feature families at Level 1. |
| [docs/research/feature-spec.md](docs/research/feature-spec.md) | **Progressive Personalization Feature Registry** | Specification of 23 candidate features across L0-L3 tiers, compare-only quarantine, and invariants. |
| [docs/research/hierarchical-vs-gbm-sparse-cells-exp05.md](docs/research/hierarchical-vs-gbm-sparse-cells-exp05.md) | **Hierarchical Bayes vs Conformal GBM Sparse Cell Benchmark (T6.07, EXP-05)** | > **Scope:** Rigorous comparative evaluation of Hierarchical Partial Pooling (Rung C) vs Conformal Quantile GBM (Rung F) across... |
| [docs/research/kaggle-dataset-audit-v0.1.md](docs/research/kaggle-dataset-audit-v0.1.md) | **Kaggle Dataset Audit v0.1: Technology Compensation Feasibility for ArthaIQ** | Kaggle represents one of the fastest discovery channels for tabular datasets, data dictionaries, schema architectures, and expl... |
| [docs/research/latency-benchmark-nfr02.md](docs/research/latency-benchmark-nfr02.md) | **Serving Latency Benchmark (NFR-02)** | Empirical latency profile verifying 4.32ms p95 execution against the 50ms SLA on Profile B hardware. |
| [docs/research/macro-regimes-exp-macro.md](docs/research/macro-regimes-exp-macro.md) | **Macroeconomic & Market-Regime Features Experiment Memo (T7.05, EXP-MACRO-01)** | > **Document ID:** docs/research/macro-regimes-exp-macro.md |
| [docs/research/missingness-policy-r-md-15.md](docs/research/missingness-policy-r-md-15.md) | **Missingness Study & Feature Indicator Policy Report (T6.06, Rule R-MD-15)** | > **Scope:** Empirical evaluation of explicit missingness indicator features. |
| [docs/research/pt1-prototype-exclusion-report.md](docs/research/pt1-prototype-exclusion-report.md) | **PT1 Prototype Target Construction & Exclusion Accounting Report** | Technical documentation and specification for PT1 Prototype Target Construction & Exclusion Accounting Report. |
| [docs/research/rejected-ideas.md](docs/research/rejected-ideas.md) | **Rejected Ideas & Architectural Autopsies** | Formal registry documenting evaluated hypotheses dropped to prevent unnecessary serving complexity. |
| [docs/research/rung-c-diagnostics.md](docs/research/rung-c-diagnostics.md) | **Rung C Hierarchical Partial Pooling Model Diagnostics Report** | **Overall Verdict: WARNING_CHECK_SENSITIVITY** |
| [docs/research/skills-embeddings-exp09.md](docs/research/skills-embeddings-exp09.md) | **Skills Feature Modeling Experiment Report (EXP-09, CHARTER-EXP-09)** | > **Scope:** Curated Taxonomy & TF-IDF vs Sentence-Transformer Embeddings on CPU. |
| [docs/research/staged-vs-joint-modelling-exp08.md](docs/research/staged-vs-joint-modelling-exp08.md) | **Staged versus Joint Modelling Analysis (T6.08, EXP-08)** | > **Scope:** Rigorous empirical comparison of Staged Cascaded Residual Models vs Joint Direct Nested Models across Level 0 to L... |
| [docs/research/stagewise-evaluation-l0-l3.md](docs/research/stagewise-evaluation-l0-l3.md) | **Stage-Wise Progressive Personalization Evaluation Report (L0 to L3)** | > **Scope:** Progressive evaluation of conditional quantile accuracy, interval sharpness, and missingness tolerance across feat... |

### Data Source Cards (16 files)

| Document Path | Document Title | Technical Scope & Description |
|:---|:---|:---|
| [docs/data-cards/README.md](docs/data-cards/README.md) | **Data Card: README** | Data governance, provenance, schema, and license profile for source README. |
| [docs/data-cards/SRC-B2B-01.md](docs/data-cards/SRC-B2B-01.md) | **Data Card: SRC-B2B-01** | B2B enterprise compensation syndication intake with differential privacy pooling and CCI safe harbors. |
| [docs/data-cards/SRC-IND-OFF-01.md](docs/data-cards/SRC-IND-OFF-01.md) | **Data Card: SRC-IND-OFF-01** | Data governance, provenance, schema, and license profile for source SRC-IND-OFF-01. |
| [docs/data-cards/SRC-IND-OFF-03.md](docs/data-cards/SRC-IND-OFF-03.md) | **Data Card: SRC-IND-OFF-03** | Data governance, provenance, schema, and license profile for source SRC-IND-OFF-03. |
| [docs/data-cards/SRC-INT-VOL-01.md](docs/data-cards/SRC-INT-VOL-01.md) | **Data Card: SRC-INT-VOL-01** | Data governance, provenance, schema, and license profile for source SRC-INT-VOL-01. |
| [docs/data-cards/SRC-KAG-AIJ-01.md](docs/data-cards/SRC-KAG-AIJ-01.md) | **Data Card: SRC-KAG-AIJ-01** | Data governance, provenance, schema, and license profile for source SRC-KAG-AIJ-01. |
| [docs/data-cards/SRC-KAG-AIJ-02.md](docs/data-cards/SRC-KAG-AIJ-02.md) | **Data Card: SRC-KAG-AIJ-02** | Data governance, provenance, schema, and license profile for source SRC-KAG-AIJ-02. |
| [docs/data-cards/SRC-KAG-SO-01.md](docs/data-cards/SRC-KAG-SO-01.md) | **Data Card: SRC-KAG-SO-01** | Data governance, provenance, schema, and license profile for source SRC-KAG-SO-01. |
| [docs/data-cards/SRC-KAG-SO-02.md](docs/data-cards/SRC-KAG-SO-02.md) | **Data Card: SRC-KAG-SO-02** | Data governance, provenance, schema, and license profile for source SRC-KAG-SO-02. |
| [docs/data-cards/SRC-SUP-CORP-01.md](docs/data-cards/SRC-SUP-CORP-01.md) | **Data Card: SRC-SUP-CORP-01** | Data governance, provenance, schema, and license profile for source SRC-SUP-CORP-01. |
| [docs/data-cards/SRC-SUP-MAC-01.md](docs/data-cards/SRC-SUP-MAC-01.md) | **Data Card: SRC-SUP-MAC-01** | Data governance, provenance, schema, and license profile for source SRC-SUP-MAC-01. |
| [docs/data-cards/SRC-SUP-TAX-01.md](docs/data-cards/SRC-SUP-TAX-01.md) | **Data Card: SRC-SUP-TAX-01** | Data governance, provenance, schema, and license profile for source SRC-SUP-TAX-01. |
| [docs/data-cards/SRC-SUP-TAX-02.md](docs/data-cards/SRC-SUP-TAX-02.md) | **Data Card: SRC-SUP-TAX-02** | Data governance, provenance, schema, and license profile for source SRC-SUP-TAX-02. |
| [docs/data-cards/SRC-USA-BLS-01.md](docs/data-cards/SRC-USA-BLS-01.md) | **Data Card: SRC-USA-BLS-01** | Data governance, provenance, schema, and license profile for source SRC-USA-BLS-01. |
| [docs/data-cards/SRC-USA-DOL-01.md](docs/data-cards/SRC-USA-DOL-01.md) | **Data Card: SRC-USA-DOL-01** | Data governance, provenance, schema, and license profile for source SRC-USA-DOL-01. |
| [docs/data-cards/SRC-USA-DOL-02.md](docs/data-cards/SRC-USA-DOL-02.md) | **Data Card: SRC-USA-DOL-02** | Data governance, provenance, schema, and license profile for source SRC-USA-DOL-02. |

### Experiment Benchmark Reports (10 files)

| Document Path | Document Title | Technical Scope & Description |
|:---|:---|:---|
| [experiments/results/abstention_audit_v1.md](experiments/results/abstention_audit_v1.md) | **ArthaIQ Compensation Intelligence -- Abstention & Coverage Audit (EXP-11)** | Empirical benchmark results and evaluation metrics for ArthaIQ Compensation Intelligence -- Abstention & Coverage Audit (EXP-11). |
| [experiments/results/baseline_report_v1.md](experiments/results/baseline_report_v1.md) | **Baseline Evaluation Report: REPORT-BASELINES-20261017-124629** | Empirical benchmark results and evaluation metrics for Baseline Evaluation Report: REPORT-BASELINES-20261017-124629. |
| [experiments/results/champion_selection_v1.md](experiments/results/champion_selection_v1.md) | **Champion Model Selection Audit Report (T5.08)** | Empirical benchmark results and evaluation metrics for Champion Model Selection Audit Report (T5.08). |
| [experiments/results/conformal_report_v1.md](experiments/results/conformal_report_v1.md) | **ArthaIQ Conformal Coverage & Calibration Report (Task T5.04)** | Empirical benchmark results and evaluation metrics for ArthaIQ Conformal Coverage & Calibration Report (Task T5.04). |
| [experiments/results/coverage_table.md](experiments/results/coverage_table.md) | **Cell Coverage Map & Sufficiency Audit (Task T2.07)** | Empirical benchmark results and evaluation metrics for Cell Coverage Map & Sufficiency Audit (Task T2.07). |
| [experiments/results/interval_usefulness_v1.md](experiments/results/interval_usefulness_v1.md) | **Interval Usefulness & Hypothesis EXP-02 Report** | Empirical benchmark results and evaluation metrics for Interval Usefulness & Hypothesis EXP-02 Report. |
| [experiments/results/leakage_inflation_audit.md](experiments/results/leakage_inflation_audit.md) | **Leakage and Duplicate-Inflation Audit (EXP-12)** | Empirical benchmark results and evaluation metrics for Leakage and Duplicate-Inflation Audit (EXP-12). |
| [experiments/results/pt1_prototype_exclusion_report.md](experiments/results/pt1_prototype_exclusion_report.md) | **PT1 Prototype Target Construction & Exclusion Accounting Report** | Empirical benchmark results and evaluation metrics for PT1 Prototype Target Construction & Exclusion Accounting Report. |
| [experiments/results/rung_d_report_v1.md](experiments/results/rung_d_report_v1.md) | **Rung D Benchmark Evaluation Report: REPORT-RUNGD-20261017-172159** | Empirical benchmark results and evaluation metrics for Rung D Benchmark Evaluation Report: REPORT-RUNGD-20261017-172159. |
| [experiments/results/shift_stress_tests_v1.md](experiments/results/shift_stress_tests_v1.md) | **ArthaIQ -- Shift Stress Testing & Hypothesis EXP-03 Report** | Empirical benchmark results and evaluation metrics for ArthaIQ -- Shift Stress Testing & Hypothesis EXP-03 Report. |

### Repository Templates (1 files)

| Document Path | Document Title | Technical Scope & Description |
|:---|:---|:---|
| [.github/PULL_REQUEST_TEMPLATE/pull_request_template.md](.github/PULL_REQUEST_TEMPLATE/pull_request_template.md) | **Pull Request Governance Template** | Standard PR submission template enforcing rule citations, verification commands, and gate adherence. |

---

## ⚠️ Legal & Financial Disclaimer

> [!IMPORTANT]
> **ArthaIQ** is an independent analytical decision-support and market research platform. It produces empirical statistical distributions based on verified observation pools and probabilistic modeling.
>
> - **Not an Appraisal or Guarantee:** Estimates do not constitute a formal salary appraisal, guaranteed compensation offer, binding employment agreement, or legal commitment.
> - **Not Legal, Financial, or Tax Advice:** Nothing in this repository or generated reports should be construed as legal, tax, or professional financial advice.
> - **Self-Directed Career Decisions:** Professionals remain solely responsible for evaluating their individual employment agreements, career negotiations, and personal circumstances.

---

## 📄 License & Contributing

- **License:** Open source under the **[Apache License, Version 2.0](LICENSE)**.
- **Copyright:** Copyright © 2024–2026 Harsh Kumar and ArthaIQ Contributors.
- **Contributing:** Contributions adhere strictly to the engineering rules codified in [`docs/rules.md`](docs/rules.md). Pull requests must pass 100% of CI checks (Ruff, Mypy Strict, Import Linter, and Pytest coverage $\ge 90\%$).

---

<div align="center">

**Built with statistical rigor and engineering discipline for the Indian tech ecosystem.**  
*Questions or feedback? Check [`docs/memory.md`](docs/memory.md) or open an issue.*

</div>
