# Detecting Symbolic Action in Norwegian Sustainability Reports

**A Machine Learning Approach Grounded in the Durand Framework of Reasoning by Analogy**

Master's thesis · Digital Business Systems & Business Analytics, 2026
Kristiania University of Applied Sciences

**Authors:** Ahlam Kacimi, Misbah Riaz
**Supervisor:** Associate Professor Jorunn Irene Andersen

---

## Overview

Corporate sustainability reporting is now mandatory across much of Europe (CSRD, GRI, TCFD-era disclosure), but mandatory reporting does not guarantee that what firms *say* matches what they *do*. This project builds a theory-grounded, machine-learning pipeline to detect that gap, empirically, for 63 Norwegian listed firms.

We operationalize the **Willingness–Ability framework** (Durand, Hawn & Ioannou, 2019) into a measurable, data-driven system: Natural Language Processing scores each firm's sustainability rhetoric, a financial composite scores its organizational ability, and the two are compared against independently-rated ESG performance to flag symbolic ("greenwashing") versus substantive sustainability behavior.

## Research Questions

- **Main RQ:** What drives the gap between corporate sustainability rhetoric and ESG performance, and can firms exhibiting this disconnect be systematically identified?
- **RQ1:** Does organizational ability predict sustainability rhetoric differently than it predicts actual ESG performance?
- **RQ2:** Does external ESG-related media scrutiny moderate the relationship between organizational ability and the rhetoric–performance gap?

## Key Findings

- **Ability predicts rhetoric, not performance.** Organizational ability significantly predicts sustainability rhetoric (β = 0.096, p = .019) but has no significant effect on actual ESG performance (β = 0.0005, p = .992) — the empirical signature of symbolic action.
- **Media scrutiny does not significantly moderate the gap** (interaction β = 0.052, p = .153), providing only partial support for RQ2.
- **A four-way behavioral typology** — Substantive, Symbolic (Greenwashing), Silent Achiever, Low Engagement — is empirically recoverable via K-means clustering (k = 4, matched to theory) and independently validated by a Random Forest classifier at **85% held-out test accuracy**.

## Methodology

A hybrid, reproducible pipeline combining NLP, unsupervised and supervised machine learning, and econometrics:

1. **Feature construction** — Willingness (NLP rhetoric score), Ability (composite of Log Total Assets, ROA, Altman Z-score), ESG Performance (third-party score), Media Scrutiny (log-scaled ESG article volume), and the Rhetoric–Performance Gap, for n = 63 firms, fiscal year 2024.
2. **K-Means clustering** (k = 4) to discover behavioral profiles, matched to the theoretical Willingness–Ability grid.
3. **Cluster validation** via silhouette analysis (k = 2–5).
4. **Random Forest classification** (5-fold cross-validation) as an independent robustness check on the clusters.
5. **OLS regression** (4 models, HC1-robust standard errors, industry controls) to test the research questions directly.

**Data sources:** publicly available corporate sustainability reports (rhetoric); FactSet and Truvalue ESG Insight via Kristiania University's institutional subscription (financials, ESG scores, media coverage).

## Contribution

- **Theoretical:** first empirical, ML-based operationalization of Durand's Willingness–Ability framework.
- **Methodological:** a replicable hybrid pipeline (clustering validated by classification) applicable to other markets and years.
- **Practical:** a systematic way for investors and ESG analysts to flag high-capability, high-rhetoric, low-performance firms.
- **Policy:** directly relevant to CSRD, GRI, and TCFD/ISSB-era reporting regimes targeting exactly this rhetoric–performance gap.

## Limitations

Keyword-based NLP rather than embedding/LLM-based rhetoric measurement; a small sample (n = 63) limiting statistical power; an Ability proxy built solely from financial indicators; single-vendor ESG ratings; and a single fiscal year, which cannot separate symbolic behavior from a genuine transition still in progress.

## License

Academic work produced for a master's thesis at Kristiania University of Applied Sciences. Contact the authors Ahlam kacimi and Misbah Riaz for reuse or citation.

www.linkedin.com/in/ahlam-kacimi-235693205
