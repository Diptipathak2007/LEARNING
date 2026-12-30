# Rules of Machine Learning (R&D to Production) — Interview Prep Notes

**Source:** [Rules of Machine Learning: Best Practices for ML Engineering — Martin Zinkevich (Google for Developers)](https://developers.google.com/machine-learning/guides/rules-of-ml)

---

## 1. Key Takeaways

> *"Do machine learning like the great engineer you are, not like the great machine learning expert you aren't."*

Most real-world R&D wins come from **clean data pipelines, solid engineering, and well-chosen features**, not from swapping in a flashier model architecture.

### The Core Lifecycle Phases
1. **Before ML (Phase 0):**
   - *Rule 1:* Don't be afraid to launch **without ML** if a simple heuristic works.
   - *Rule 2:* Design and implement **measurable metrics** early.
   - *Rule 3:* Switch from heuristics to ML only when the heuristic becomes too complex to maintain.
2. **First Pipeline (Phase 1):**
   - *Rule 4:* Keep the first model simple and get the **end-to-end infrastructure** right.
   - *Rule 5:* Test your infrastructure independently of the ML model.
   - *Rule 7:* Turn existing heuristics into features rather than forcing the model to relearn obvious logic.
3. **Monitoring (Phase 2):**
   - *Rule 8 & 10:* Know data freshness requirements and watch for **silent failures** (e.g., a feature quietly dropping to zero or stale data without throwing an exception).
4. **First Objective & Features (Phases 3–4):**
   - *Rule 12–14:* Pick a simple, observable, directly attributable objective; start with interpretable baselines to debug easily.
   - *Rule 17 & 22:* Start with directly observed features, and **delete unused features** to avoid technical debt.
5. **Training-Serving Skew (Phase 5):**
   - *Rule 29:* Log features **at serving time** so offline training examples match online production reality identically.
6. **Iteration & Alignment (Phase 6+):**
   - *Rule 38–39:* If offline validation metrics improve, **but online A/B business metrics drop**, trust the online business metrics and investigate objective mismatch.

---

## 2. Interview Preparation: Questions & Answers (Q&A)

**Q1: A stakeholder asks you to build a complex deep-learning solution for a brand-new product. How do you approach it?**
> **Answer:** Start by asking if a simple rule/heuristic can ship first to validate the product and collect clean data. Once ML is justified, build the **end-to-end pipeline** with a simple, interpretable baseline model first—locking down data ingestion, feature logging, evaluation metrics, and monitoring before iterating on model complexity.

**Q2: What is "training-serving skew," and how do you prevent it?**
> **Answer:** Training-serving skew happens when the feature distributions or transformations used during offline training differ from what the model sees in live production (due to different code paths, stale lookups, or data leakage). The best fix is to **share the exact same transformation code** between training and serving and **log features at serving time** so training datasets reflect true production inputs.

**Q3: What is a "silent failure" in an ML/R&D pipeline, and how do you catch it?**
> **Answer:** Unlike a crash or HTTP 500, a silent failure produces degraded predictions without throwing an error—for example, an upstream schema change causing a feature to default to `0` or `null`, or a stale cache serving yesterday's embeddings. You catch it with **data-distribution monitoring** (checking null rates, min/max/mean drift, feature freshness, and prediction distribution shifts).

**Q4: What do you do if offline accuracy/AUC goes up, but your online A/B test metrics drop?**
> **Answer:** Trust the online A/B test. Offline metrics are only a proxy for real user/business goals. A divergence usually points to **objective mismatch** (optimizing clicks instead of long-term retention), **training-serving skew**, **latency regressions** from a heavier model, or **feedback loops**.

---

## 3. Specific Takeaways for You as an R&D Engineer

1. **Infrastructure & Baselines Beat Premature Complexity:**
   - In R&D interviews, interviewers love hearing that you **ship a simple baseline + end-to-end eval harness first**, then prove every added layer of complexity earns its keep against that baseline.
2. **Think About Silent Failures & Data Contracts:**
   - Standard software tests check code logic; R&D systems also break when **data distributions** shift silently. Adding schema checks, freshness SLAs, and serving-time feature logging sets you apart.
3. **Connect R&D Metrics to Business/User Outcomes:**
   - Always tie your technical metric (loss, F1, latency, utilization) back to the real-world objective (user trust, cost, throughput, conversion) and know how you'd validate it online.

