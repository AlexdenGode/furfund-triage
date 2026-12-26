# FurFund Triage

**Zero-API-Cost Browser ML & Web Crypto SHA-256 Corporate-Match Cockpit for Malaysian Animal Shelters**

* **Live Web Application:** [https://alexdengode.github.io/furfund-triage/](https://alexdengode.github.io/furfund-triage/)
* **Reproducible 5-Fold Stratified CV Notebook:** [Kaggle Notebook (Apache 2.0)](https://www.kaggle.com/code/alexanderwaaler/furfund-triage-5-fold-cv-zero-cost-browser-ml)
* **Author:** Alexander Waaler
* **License:** Apache License 2.0

## Overview
Built for **PetFinder.my — AI Fur Good**, **FurFund Triage** pairs an embedded 23-feature standardized intake triage engine (`< 5 KB` client-side weights inside a zero-dependency single-file Dark Cockpit web app) with Malaysian Ringgit (RM) micro-milestones and local Web Crypto (`SHA-256`) receipt verification.

All machine learning inference and receipt hashing execute directly in the user's browser at **$0.00/month in AI API or static web hosting overhead**, preserving **~99.2% modeled net allocation** (`RM 20,686/mo` per 1,000 MAU under illustrative FPX / DuitNow and 1:1 corporate match assumptions) compared with `~81.7%` for a conventional cloud-hosted LLM wrapper.

## Core Capabilities
1. **Sub-0.1 ms Client-Side Intake Triage & Counterfactual Uplift:** Scores newly admitted Malaysian dogs (*Anjing*) and cats (*Kucing*) offline to flag Priority Top-30% 100+ day stay risk (`AdoptionSpeed == 4`, probability cutoff `0.3768`), displaying grouped log-odds contributions and a 1-click `+4 Photos & 60-Word Bio` simulation.
2. **Evidence-Aligned MYR (RM) Micro-Milestones:** Separates empirical speed-uplift milestones (*Photo & 40+ Word Rescue Story Kit* at RM 25; *Deworming & Parasite Intake Care* at RM 30) from direct clinical cost-relief vouchers (*Core Vaccination* at RM 45; *Spay/Neuter* at RM 120).
3. **Web Crypto SHA-256 Corporate Match Escrow:** Locks 1:1 corporate sponsor matching funds until a clinic invoice or photo proof is hashed locally via `crypto.subtle.digest("SHA-256")`, blocking duplicate-receipt replay submissions alongside a 3-second transaction velocity guard.
4. **Malaysian First-Year Care Estimator & Honest Photo Guide:** Regionalized adopter budgeting across Klang Valley/Penang/JB, Perak/Melaka/Negeri Sembilan, and Sabah/Sarawak with optional RM 15 cross-subsidy routing, paired with transparent reporting of the `petfinder-pawpularity-score` binary-tag null result (`R² = 0.0000`).
5. **Interactive 25-Second Guided Jury Tour & Fault-Tolerant Batch Validator:** Built-in automated walkthrough plus client-side CSV/JSON batch triage with graceful recovery on malformed inputs.

## 5-Fold Stratified Cross-Validation Summary (`N = 14,993`, `seed = 20261225`)

| Pipeline (5-Fold Stratified OOF) | ROC-AUC | PR-AUC | Brier Score | LogLoss | Role |
| :--- | :---: | :---: | :---: | :---: | :--- |
| **1. Standardized Logistic Regression** | 0.7065 | 0.4643 | 0.1804 | 0.5393 | Embedded `< 5 KB` browser engine (`$0/mo`) |
| **2. HistGradientBoosting (Raw)** | 0.7492 | 0.5269 | 0.1697 | 0.5120 | Non-linear benchmark & uplift audit |
| **3. Calibrated HistGBDT (Isotonic)** | **0.7470** | **0.5187** | **0.1703** | **0.5164** | Probability calibration & `0.3768` cutoff |

## Data Ethics & Reproducibility
All modeling was performed offline strictly on official Kaggle competition datasets (`petfinder-adoption-prediction` and `petfinder-pawpularity-score`), with zero live scraping or querying of PetFinder.my production servers.
