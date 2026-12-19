# Hi, I'm Prannoy Chandola

**AI/ML Engineering · Applied Research · Python Full-Stack & Backend Development**

B.E. Computer Science & Engineering (Hons. with Research), AI & ML specialization (IBM), Chandigarh University · Expected 2027.

I build applied AI/ML systems, reproducible evaluation pipelines and full-stack business applications. My portfolio emphasizes measurable outcomes, evidence provenance, tested APIs, reliable data workflows and practical engineering trade-offs.

[LinkedIn](https://www.linkedin.com/in/prannoy-chandola-8a53b5366/) · [Email](mailto:prannoychandola2013@gmail.com) · [GitHub](https://github.com/prannoychandola)

## Featured engineering projects

| Project | What it demonstrates | Explore |
| --- | --- | --- |
| **[FreshFlow AI](https://github.com/prannoychandola/FreshFlow-AI)** | Stockout-aware demand recovery, PyTorch temporal quantile forecasting, calibrated uncertainty, held-out evaluation, shelf-life-aware constrained replenishment, FastAPI and browser-native inference | [Live FastAPI forecast studio](https://freshflow-ai-live.onrender.com/) · [Instant browser fallback](https://prannoychandola.github.io/FreshFlow-AI/demo/) · [Results and reproducibility](https://github.com/prannoychandola/FreshFlow-AI#empirical-results--v2) |
| **[ScopeLedger](https://github.com/prannoychandola/ScopeLedger)** | Contract-to-invoice revenue assurance: FastAPI, React/TypeScript, PostgreSQL, deterministic financial reconciliation, Isolation Forest, LangGraph, contract intelligence and audited review workflows | [Live full-stack sandbox](https://scopeledger-demo.onrender.com/) · [Instant static demo](https://prannoychandola.github.io/ScopeLedger/) · [Source and setup guide](https://github.com/prannoychandola/ScopeLedger) · [Verification](https://github.com/prannoychandola/ScopeLedger/blob/main/docs/V2-VERIFICATION.md) |
| **[ClaimScope](https://github.com/prannoychandola/claimscope)** | Python information retrieval, BM25, dense embeddings, hybrid ranking, cross-encoder reranking, human evidence review | [Live SciFact retrieval](https://claimscope-live.onrender.com/) · [Instant static fallback](https://prannoychandola.github.io/claimscope/) · [Benchmark](https://github.com/prannoychandola/claimscope/blob/main/benchmarks/scifact-neural-dev-2026-11-28.md) |
| **[AnomalyBench Lab](https://github.com/prannoychandola/anomalybench-lab)** | Python streaming anomaly detectors, leakage-aware threshold selection, held-out evaluation, uncertainty and interactive dashboards | [Live Python dashboard](https://anomalybench-live.onrender.com/) · [Instant static fallback](https://prannoychandola.github.io/anomalybench-lab/) · [Python parity report](https://github.com/prannoychandola/anomalybench-lab/blob/main/results/python-parity-summary.json) |
| **[Sarkari Saathi](https://github.com/prannoychandola/government-scheme-recommender)** | Full-stack Python/Flask web application, SQLite relational storage, REST APIs, browser-isolated CRUD workspace and responsive frontend | [Live Flask + SQLite application](https://government-scheme-recommender.onrender.com/) · [Instant static fallback](https://prannoychandola.github.io/government-scheme-recommender/) · [Architecture and API](https://github.com/prannoychandola/government-scheme-recommender#architecture) |

### FreshFlow AI — probabilistic fresh-food demand and replenishment

A research-backed AI/ML decision-support system using real, anonymized FreshRetailNet-50K data (465,600 daily records, 3,600 development series and 1,200 new held-out series). The selected causal PyTorch temporal CNN reached **30.28% WAPE vs 33.22% rolling mean** over 5,007 fully observable day-ahead targets, with **80.23% interval coverage at 80% nominal**. Stockout recovery, seven-horizon quantiles, age-bucket inventory optimization and independent FEFO replay are included. Quantile order-up-to had the lowest modeled cost (802.25 vs 977.11 rolling mean); stochastic LP was not superior under the fixed scenario. The [live Render FastAPI studio](https://freshflow-ai-live.onrender.com/) serves all 1,200 held-out series, the complete V1/V2 APIs, actual next-snapshot forecasting and joint planning with the same frozen PyTorch weights executed by a lightweight NumPy/SciPy runtime. The [instant GitHub Pages fallback](https://prannoychandola.github.io/FreshFlow-AI/demo/) independently performs browser-native inference and optimization for 24 pre-evaluation-selected anonymized series. **54 Python tests, full-cohort PyTorch/NumPy parity, browser parity, Docker Compose and public HTTP smoke tests passed.** No live retailer trial, POS integration or actual commercial savings claimed.

### ScopeLedger — AI-assisted revenue assurance

A working B2B product foundation for IT services and consulting firms that reconciles contract rates, approved work and invoices to identify evidence-linked billing discrepancies. It combines exact-cent deterministic rules, Isolation Forest anomaly ranking, TF-IDF retrieval, a bounded LangGraph investigation workflow and optional evidence-validated LLM contract extraction with mandatory human review. The FastAPI/React application includes PostgreSQL, Alembic migrations, tenant-scoped access, role separation, versioned snapshots, concurrent-write protection and audit history. **52 regression tests passed (one PostgreSQL-only skip), 20 PostgreSQL integration tests passed, and GitHub Actions, Chromium and Docker Compose restart/persistence checks passed.** The demonstration uses synthetic data; no client deployment, recovered revenue or live LLM validation is claimed. The [free live Render sandbox](https://scopeledger-demo.onrender.com/) runs the real FastAPI backend, Python reconciliation, Isolation Forest ranking, TF-IDF/LangGraph investigation and independent review workflow with isolated temporary SQLite workspaces. Live analyst/reviewer transitions and audit events were verified on 19 December 2026; the expanded suite passed 53 tests with one PostgreSQL-only skip and CI passed. Public workspaces expire after one hour or restart; imports, user provisioning and external LLM are disabled. The [instant GitHub Pages fallback](https://prannoychandola.github.io/ScopeLedger/) remains a browser-only simulation. The public repository includes the full source code, installation instructions, synthetic datasets and verification report.

### ClaimScope — scientific evidence retrieval

Ranks candidate passages for manual claim review using lexical and optional neural retrieval. On SciFact's development split (5,183 abstracts; 188 evidence-bearing claims), BM25 reached **0.872 Recall@5**, while hybrid reciprocal-rank fusion with cross-encoder reranking reached **0.928 Recall@5** and **0.847 MRR@5**. Reranking took 8.30 seconds per query on the measured CPU runner. These are document-retrieval results, not automatic fact-verification accuracy. The [live Render application](https://claimscope-live.onrender.com/) serves real Python BM25, TF-IDF, quantized ONNX MiniLM and hybrid RRF over all 5,183 SciFact abstracts. The separate public int8 hybrid benchmark reached **0.8982 Recall@5**; the original 0.928 CrossEncoder result is an offline full-precision experiment. [Live benchmark](https://github.com/prannoychandola/claimscope/blob/main/benchmarks/scifact-hosted-onnx-dev-2026-12-19.json). The instant GitHub Pages fallback uses fictional fixtures.

### AnomalyBench Lab — reproducible streaming ML evaluation

Compares three causal statistical detectors on NAB v1.1, with thresholds selected on 15 development series and frozen for 43 held-out series (365,558 observations across the full corpus). Adaptive EWMA recorded the highest held-out NAB-style standard score (**23.51**), **51.2% event recall** and **0.0046 point-level F1** under this protocol. Event and point metrics expose different trade-offs. The Python benchmark reproduces the original results to numerical tolerance. The [live Render dashboard](https://anomalybench-live.onrender.com/) computes selected series on the real bounded Python API; the [instant GitHub Pages fallback](https://prannoychandola.github.io/anomalybench-lab/) serves precomputed Python results independently. All nine Python tests, numerical parity, CI and live series/detector selection passed on 19 December 2026.

### Sarkari Saathi — full-stack scheme discovery

A deployed Flask application for exploring **100 catalogue entries across 9 focus areas**, guided explainable matching, comparing schemes and tracking a private shortlist. The backend uses parameterized SQLite queries, foreign keys, transactional and idempotent writes, signed sessions and CSRF validation. The frontend supports loading, empty and error states, search/filter/sort, pagination and mobile layouts. The test suite includes 30 Python tests and an automated Chromium browser workflow; live save/remove behavior was verified. The [instant GitHub Pages fallback](https://prannoychandola.github.io/government-scheme-recommender/) runs the same guided matching locally using the public catalogue, with browser-only shortlist storage and no dependency on Render. Verified parity across 221 profiles and 36 dialogue responses; desktop/mobile workflows and Pages deployment passed. The free-host SQLite workspace is not durable across restarts, and the catalogue requires official verification. This is an independent educational application, not an official eligibility or application-submission service.

## Research and additional projects

| Repository | Implementation and evidence |
| --- | --- |
| **[Healthcare XAI Literature Analysis](https://github.com/prannoychandola/agentic-ai-literature-analysis-healthcare-xai-research)** | Modular Python literature pipeline: 187 unique papers, 175 abstracts, MiniLM embeddings, clustering and evidence provenance. [49-configuration quality audit](https://github.com/prannoychandola/agentic-ai-literature-analysis-healthcare-xai-research/blob/main/benchmarks/clustering-quality.json) and [84-passage benchmark](https://github.com/prannoychandola/agentic-ai-literature-analysis-healthcare-xai-research/blob/main/benchmarks/passage-clustering.json). Whole-paper silhouette 0.0654 indicates weak separation; evidence-linked gap hypotheses require human validation. |
| **[Student Survey ML Research Pipeline](https://github.com/prannoychandola/ai-driven-early-mental-health-risk-detection-in-students-research)** | Label-schema validation, fold-fitted preprocessing, model comparison, FastAPI inference, Docker, local release/rollback, [synthetic threshold experiments](https://github.com/prannoychandola/ai-driven-early-mental-health-risk-detection-in-students-research/blob/main/benchmarks/synthetic-threshold-study.json) and [calibration/uncertainty audit](https://github.com/prannoychandola/ai-driven-early-mental-health-risk-detection-in-students-research/blob/main/benchmarks/calibration-robustness/summary.json). No approved mental-health target is available; synthetic benchmarks are engineering evidence only. |
| **[Arduino Dual-Axis Solar Tracker](https://github.com/prannoychandola/arduino-dual-axis-solar-tracker)** | Arduino Uno/C++ control with averaged sensor readings, independent bounded servo updates, deadband and configurable low-light hold. Host regression tests and firmware compilation; physical energy-yield gains are not measured. |

## Technical skills

- **Languages:** Python, SQL, JavaScript, TypeScript, C, C++
- **AI/ML and evaluation:** PyTorch, scikit-learn, SciPy, NumPy, pandas, Sentence Transformers, BM25, TF-IDF, time-series forecasting, quantile regression, constrained optimization, model calibration, anomaly detection, reproducible validation
- **Software and full stack:** Flask, FastAPI, React, REST APIs, PostgreSQL, SQLite, SQLAlchemy, Alembic, HTML, CSS, Docker, Gunicorn, Prometheus
- **Engineering tools:** Git, GitHub Actions, pytest, unittest, Playwright, VS Code, Jupyter Notebook, Linux, Windows
- **AI applications:** LangGraph, structured LLM outputs, evidence retrieval, NLP, explainable AI and responsible ML systems

## Certifications and leadership

- Microsoft Certified: Azure AI Fundamentals (AI-900)
- IBM Artificial Intelligence Analyst
- IBM Predictive Analytics using SPSS Modeler - Foundations
- Research Methodologies — Queen Mary University of London
- How to Write and Publish a Scientific Paper — École Polytechnique
- Training & Placement Program class representative for four consecutive semesters; Certificate of Leadership, Chandigarh University, AY 2025–26
- Volunteer at CU Fest and university cultural events

## Connect

I'm interested in early-career **AI Engineer, ML Engineer, Data Science, Python Backend, Full-Stack and Software Engineering** opportunities. For project walkthroughs, methodology and reproducible checks, open the linked repositories above.

[LinkedIn](https://www.linkedin.com/in/prannoy-chandola-8a53b5366/) · [Email](mailto:prannoychandola2013@gmail.com)
