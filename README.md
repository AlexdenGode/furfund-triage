# furfund-triage# FurFund Triage

**Explainable Client-Side Shelter Intake ML & SHA-256 Verified Micro-Fundraising for Malaysian Rescuers**

* **Live Application:** [https://alexdengode.github.io/furfund-triage/](https://alexdengode.github.io/furfund-triage/)
* **Reproducible 5-Fold CV Notebook:** [Kaggle Notebook (Apache 2.0)](https://www.kaggle.com/code/alexanderwaaler/furfund-triage-5-fold-cv-zero-cost-browser-ml)
* **License:** Apache License 2.0

## Overview
Built for the **PetFinder.my — AI Fur Good** Hackathon, FurFund Triage pairs a distilled 23-feature intake triage engine (`furfund_model.json`, < 5 KB) with Malaysian Ringgit (RM) micro-milestones and client-side Web Crypto (`SHA-256`) receipt verification. All machine learning inference executes locally in the browser at **$0.00/month** in cloud API or server costs, without scraping or querying live PetFinder.my endpoints.

## Key Capabilities
1. **Real-Time Intake Risk Scoring:** Flags newly admitted dogs and cats at elevated risk of 100+ day shelter stays (`AdoptionSpeed == 4`) and surfaces top per-feature log-odds drivers.
2. **Evidence-Aligned Micro-Milestones:** Separates empirical adoption-speed boosters (*Photo & 40+ Word Story Kit*, *Deworming*) from direct clinical cost-relief sponsorships (*Core Vaccination*, *Spay/Neuter*).
3. **Cryptographic Corporate Match Escrow:** Hashes veterinary invoices and proof files client-side via `crypto.subtle.digest("SHA-256")` to release 1:1 corporate match funds while blocking duplicate-receipt replay submissions.
4. **Resilient Batch CSV/JSON Validator:** Supports multi-record scoring with graceful fault recovery on malformed payloads.
