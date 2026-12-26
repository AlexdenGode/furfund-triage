# FurFund Triage (v3.1)

**Zero-API-Cost Browser ML, Exact 0/1 Knapsack Triage & Chained Web Crypto SHA-256 Corporate-Match Platform for Malaysian Animal Shelters**

* **Live Web Application:** [https://alexdengode.github.io/furfund-triage/](https://alexdengode.github.io/furfund-triage/)
* **Reproducible 5-Fold Stratified CV Notebook:** [Kaggle Notebook — FurFund Triage (Apache 2.0)](https://www.kaggle.com/code/alexanderwaaler/furfund-triage-5-fold-cv-zero-cost-browser-ml)
* **Demo Video:** [YouTube Walkthrough](https://youtu.be/gY9Yk1zBicg)
* **Author:** Alexander Waaler
* **License:** Apache License 2.0

---

## Overview

Built for the **PetFinder.my — AI Fur Good** hackathon on Kaggle, **FurFund Triage** turns offline cross-validated adoption-delay predictions into concrete micro-sponsorships and fraud-resistant 1:1 corporate matching—at **$0.00/month in AI inference and static hosting costs**.

Across `N = 14,993` official Malaysian PetFinder.my intake profiles, **27.99%** of listed dogs and cats wait over 100 days for adoption (`AdoptionSpeed = 4`), while **0-photo profiles (`N = 341`) suffer a 62.46% long-stay rate**. Instead of burning donor money on paid cloud LLM APIs, FurFund Triage runs a distilled `Float64Array` dot-product engine directly inside the user's browser in **<0.05 ms**.

---

## 5 Core Modules in v3.1

1. **Check Pet Risk & Sponsor Care (Tab 1):**
   * Authentic Malaysian shelter breeds (*Malaysian Kampung Dog*, *Telomian Mix*, *Kucing Kampung*, *Shih Tzu*, *Persian*, etc.) and body weight (`kg` mapped to PetFinder `MaturitySize`).
   * Additive log-odds feature attribution, 95% bootstrap confidence interval, counterfactual photo/story uplift simulation (`-7.65 pp` observational OOF risk drop), weight-dosed MYR micro-milestones, and 1-click **English + Bahasa Malaysia** WhatsApp/Instagram appeal cards.
2. **Batch CSV Intake & Exact 0/1 Multiple-Choice Knapsack DP (Tab 2):**
   * Scores multi-pet shelter CSV queues in `<0.2 ms` with a graceful input guard that isolates corrupted rows and clamps out-of-range ages/weights without crashing.
   * Exact Dynamic Programming Multiple-Choice Knapsack solver allocates a limited daily Ringgit triage pool across waiting animals to maximize total expected 100+ day stays prevented.
3. **1:1 Corporate Match Escrow — Chained SHA-256 & Anti-Bot PoW (Tab 3):**
   * Client-side 10-bit Proof-of-Work deters automated bot farms at $0 CAPTCHA cost.
   * Local `crypto.subtle.digest("SHA-256")` hashes clinic invoices/photo proofs in the browser, chains payouts (`SHA256(prevBlock || fileHash || RM)`), blocks duplicate receipt replays, and exports CSR audit CSVs.
4. **Weight-Adjusted Malaysian Adopter Budget & 12-Month Vet Plan (Tab 4):**
   * Metabolic `kg`-scaled nutrition and parasite dosing across **8 Malaysian regions** (*Klang Valley, Penang, Johor Bahru, Perak, Melaka, Negeri Sembilan, Sabah, Sarawak*) with an optional `+RM 15` cross-subsidy into the Urgent Triage Pool.
5. **5-Fold Stratified CV Audit & MAU Operating Margin Simulator (Tab 5):**
   * Documents `0.7470` 5-fold OOF ROC-AUC (Isotonic-calibrated HistGBDT), inline SVG calibration/lift chart (`2.21x` top-decile lift), explicit False Positive / False Negative & survivor-confounding audit, and interactive 500–25,000 MAU simulator (~99.2% modeled net funds reaching shelters).
   * Optional **$0 Browser Voice Guide** (`window.speechSynthesis`) with live captions.

---

## Repository Structure

* `index.html` — Self-contained zero-dependency web application (HTML5 + CSS3 + ES6 JavaScript, `<80 KB`).
* `README.md` — Architecture, 5-fold CV validation summary, and deployment guide.
* `LICENSE` — Apache-2.0 open-source license.
