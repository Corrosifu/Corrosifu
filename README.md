<p align="center">
  <img src="img/banner.svg" alt="Bilal Bounadja — AI Engineer, Machine Learning, Trustworthy AI. Building reliable AI systems, from research to deployment." width="100%">
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/bilal-bounadja-data/"><img src="img/badges/linkedin.svg" alt="LinkedIn" height="28"></a>
  <a href="mailto:bilal.bndj@gmail.com"><img src="img/badges/contact.svg" alt="Contact" height="28"></a><br>
  <img src="img/badges/sanofi.svg" alt="Data Scientist at Sanofi" height="28">
  <img src="img/badges/efrei.svg" alt="MS Data and Generative AI Engineering, EFREI, in progress" height="28">
  <img src="img/badges/sorbonne.svg" alt="MSc Robotics and AI, Sorbonne Université and ENSAM, 2023" height="28"><br>
  <img src="https://komarev.com/ghpvc/?username=Corrosifu&label=Profile%20views&style=flat-square&labelColor=18181b&color=8b5cf6" alt="Profile views" height="28">
  <a href="https://github.com/Corrosifu?tab=followers"><img src="https://img.shields.io/github/followers/Corrosifu?style=flat-square&labelColor=18181b&color=8b5cf6&label=Followers&logo=github&logoColor=a78bfa" alt="GitHub followers" height="28"></a>
</p>

I build machine-learning systems end to end, with a focus on **language models, retrieval and trustworthy answers**.
I measure what works: baselines, honest metrics and documented limitations.

## Featured projects

<p align="center">
  <a href="https://github.com/Corrosifu/RAG_Fact_Checking"><img src="img/card-rag.svg" alt="RAG Fact-Checking: scientific QA over arXiv papers that verifies its own answers with NLI" width="410"></a>
  <a href="https://github.com/Corrosifu/market"><img src="img/card-market.svg" alt="Market: a marketplace built as a data platform with microservices, Kafka events, Spark streaming and a Delta lakehouse" width="410"></a><br>
  <a href="https://github.com/Corrosifu/Spam_Detection"><img src="img/card-spam.svg" alt="Spam Detection: from heuristics to fine-tuned DistilBERT, F1 from 0.72 to 0.995" width="410"></a>
  <a href="https://github.com/Corrosifu/Projet_MLA"><img src="img/card-adversarial.svg" alt="Adversarial ML: reproduction of Goodfellow et al. with tests; an FGSM-trained model fails under PGD" width="410"></a><br>
  <a href="https://github.com/Corrosifu/covid19_diagnosis"><img src="img/card-covid.svg" alt="COVID-19 Prediction: positivity from routine blood tests on incomplete data, accuracy 0.909, recall 0.706, AUC 0.824" width="410"></a>
</p>

---

<h2><a href="https://github.com/Corrosifu/RAG_Fact_Checking"><img src="img/title-rag.svg" alt="Flagship: RAG Fact-Checking" width="100%"></a></h2>

Small local language models write fluent answers that are sometimes not backed by their sources. This system answers questions about scientific papers **and shows which sentences of the answer are confirmed by the evidence**.

<p align="center">
  <a href="https://github.com/Corrosifu/RAG_Fact_Checking/actions/workflows/ci.yml"><img src="https://img.shields.io/github/actions/workflow/status/Corrosifu/RAG_Fact_Checking/ci.yml?branch=main&style=flat-square&label=CI&labelColor=18181b" alt="CI status"></a>
  <img src="https://img.shields.io/github/last-commit/Corrosifu/RAG_Fact_Checking?style=flat-square&labelColor=18181b&color=8b5cf6&label=last%20commit" alt="Last commit">
  <img src="https://img.shields.io/github/stars/Corrosifu/RAG_Fact_Checking?style=flat-square&labelColor=18181b&color=8b5cf6&label=stars" alt="GitHub stars">
  <img src="https://img.shields.io/badge/tests-203-8b5cf6?style=flat-square&labelColor=18181b" alt="203 tests">
  <img src="https://img.shields.io/badge/runs%20on-CPU-8b5cf6?style=flat-square&labelColor=18181b" alt="Runs on CPU">
</p>

<p align="center">
  <a href="img/rag-architecture.png"><img src="img/rag-architecture.png" alt="Architecture: build the knowledge base, ask a question with answer verification, fact-check a claim" width="900"></a>
</p>

**See it work** — a faithful answer confirmed, then a partly invented one flagged:

<p align="center">
  <img src="img/rag-demo.gif" alt="Demo: a local model answers a question and each sentence is checked against the sources" width="560">
</p>

<p align="center">
  <a href="img/rag-fact-check.png"><img src="img/rag-fact-check.png" alt="Fact-check result: SUPPORTED, with the exact evidence sentences and their NLI probabilities" width="520"></a>
</p>

**What testing on real papers taught me**

- Feeding whole PDF chunks to the NLI model produced confident wrong verdicts (a true claim refuted at 84 %); sentence-level evidence windows removed them.
- A single bibliography entry can break a verdict: with neural retrieval, a true claim came out inconclusive because a reference entry (title, journal, pages, year) was retrieved and the NLI model scored it 0.92 contradiction. References are now removed before indexing (616 to 476 chunks on my 10-paper corpus) and the verifier skips bibliography-like sentences. It is a heuristic tuned on that corpus.
- On a 0.5B generator, the verifier flagged 5 of 6 sentences of a partly invented answer and confirmed 2 of 2 of a faithful one. Hand-checked samples, not a benchmark.
- Then I measured it on a public benchmark, SciFact (300 claims). Fine-tuning the NLI verifier on the training claims lifted end-to-end accuracy from 48 % to **60 %** (always answering the majority class scores 41 %), and retrieval finds the evidence abstract in the top 5 for **90 %** of claims. Against published systems it does **not** compete on accuracy: 41 F1 in the open setting against 51 for the first baseline and 68–73 for recent GPU systems. Its case is cost and transparency: 105 M parameters, CPU only, 0.3 s per claim.
- Adding 29,000 unrelated abstracts to the corpus (6.6 times its size) cost about 3 points of top-5 retrieval and left verification unchanged: what matters is that the corpus contains the evidence, not its size.
- Against published systems the light verifier does **not compete on accuracy**: 41 Abstract Label-Only F1 (open setting) against 51 for the first SciFact baseline and 68-73 for recent GPU systems. Its case is cost and transparency: 105 M parameters in total, about 0.3 s per claim on 4 CPU cores.
- An end-to-end evaluation (30 golden questions, no LLM judge) runs in CI and fails if a score drops by more than 0.05 below the stored baseline.

[**→ Repository, documentation and limitations**](https://github.com/Corrosifu/RAG_Fact_Checking)

---

<h2><a href="https://github.com/Corrosifu/market"><img src="img/title-market.svg" alt="Market" width="100%"></a></h2>

A marketplace with delivery, **built like a data platform**: microservices, event streams, a lakehouse and monitoring. It covers a whole order, from catalog to delivery: stock without overselling, payment, one shipment per seller, parcels assigned to hubs of limited capacity, real-time saturation detection, then analysis in a lakehouse.

<p align="center">
  <a href="https://github.com/Corrosifu/market/actions/workflows/ci.yml"><img src="https://img.shields.io/github/actions/workflow/status/Corrosifu/market/ci.yml?branch=main&style=flat-square&label=CI&labelColor=18181b" alt="CI status" height="28"></a>
  <img src="https://img.shields.io/github/last-commit/Corrosifu/market?style=flat-square&labelColor=18181b&color=8b5cf6&label=last%20commit" alt="Last commit" height="28">
  <img src="https://img.shields.io/github/stars/Corrosifu/market?style=flat-square&labelColor=18181b&color=8b5cf6&label=stars" alt="GitHub stars" height="28"><br>
  <img src="img/badges/metrics-market.svg" alt="Kafka 3 brokers, Delta 4 zones, 7 services" height="28">
</p>

```mermaid
flowchart LR
    UI[React interface] --> GW[NGINX gateway<br/>auth_request]
    GW --> SVC[auth, catalog, order, inventory,<br/>payment, delivery, dashboard-api]
    SVC --> PG[(PostgreSQL)]
    SVC --> MG[(MongoDB<br/>catalog)]
    SIM[Carrier simulator] --> K{{Kafka<br/>3 brokers}}
    SVC -- outbox --> K
    K --> SP[Spark Structured Streaming]
    SP --> PG
    SP -- hubs.alerts --> K
    K --> BATCH[Spark batch jobs]
    BATCH --> LAKE[(Delta on MinIO<br/>raw, staging, curated, consumption)]
```

- **Orders:** idempotent creation (`Idempotency-Key`) and an orchestrated Saga (reserve stock, pay, confirm); if a step fails, the steps already done are compensated.
- **Stock:** a conditional SQL update under `CHECK (available >= 0)`: no overselling, even under concurrency.
- **Real time:** Spark Structured Streaming keeps each hub's occupancy (5-minute windows, 10-minute watermark) and publishes an alert when a hub reaches the saturation threshold (90 % by default).
- **Lakehouse:** Delta tables on MinIO in four zones, quality rules with quarantine of rejected rows, customers pseudonymised from `staging`.
- **Security and operations:** JWT RS256 checked at the gateway and again in each service, Prometheus metrics, OpenTelemetry traces in Jaeger, three Grafana dashboards, retry, circuit breaker and bulkhead between services.

The demo data is a modified version of the real *Online Retail II* dataset (UCI, CC BY 4.0); everything else (sellers, stock, payments, hubs, shipments, events) is synthetic and marked as such on each row. Limits stated in the repository: single-host stack, alert thresholds are working assumptions, personal data is pseudonymised, not anonymised.

[**→ Repository, architecture decisions and evidence**](https://github.com/Corrosifu/market)

<details>
<summary><b>Results at a glance</b> — spam detection, COVID-19 prediction and adversarial ML</summary>

<br>

<h3><a href="https://github.com/Corrosifu/Spam_Detection"><img src="img/title-spam.svg" alt="Spam detection" width="100%"></a></h3>

<p align="center">
  <img src="img/badges/metrics-spam.svg" alt="F1 0.995 with DistilBERT" height="28"><br>
  <img src="https://img.shields.io/github/last-commit/Corrosifu/Spam_Detection?style=flat-square&labelColor=18181b&color=8b5cf6&label=last%20commit" alt="Last commit" height="28">
  <img src="https://img.shields.io/github/stars/Corrosifu/Spam_Detection?style=flat-square&labelColor=18181b&color=8b5cf6&label=stars" alt="GitHub stars" height="28">
</p>

(CEAS-08, 4,000-email sample, single 80/20 split — caveats in the repository)

| Model | F1 (text only) | F1 (text + extra features) |
|---|---|---|
| KNN | 0.80 | 0.76 |
| Logistic regression | 0.98 | 0.97 |
| Random forest | 0.98 | 0.99 |
| XGBoost | 0.98 | 0.98 |
| DistilBERT (fine-tuned from a spam-tuned checkpoint) | 0.995 | 0.996 |

<p align="center">
  <img src="img/spam-confusion-matrix.png" alt="Confusion matrix of the DistilBERT model: no spam missed, 4 legitimate emails flagged" width="360"><br>
  <sub>DistilBERT on 800 test emails: no spam missed, 4 legitimate emails flagged.</sub>
</p>

<h3><a href="https://github.com/Corrosifu/covid19_diagnosis"><img src="img/title-covid.svg" alt="COVID-19 case prediction" width="100%"></a></h3>

<p align="center">
  <img src="img/badges/metrics-covid.svg" alt="Accuracy 0.909, recall 0.706, AUC 0.824, KS 0.648" height="28"><br>
  <img src="https://img.shields.io/github/last-commit/Corrosifu/covid19_diagnosis?style=flat-square&labelColor=18181b&color=8b5cf6&label=last%20commit" alt="Last commit" height="28">
  <img src="https://img.shields.io/github/stars/Corrosifu/covid19_diagnosis?style=flat-square&labelColor=18181b&color=8b5cf6&label=stars" alt="GitHub stars" height="28">
</p>

(Hospital Israelita Albert Einstein data): accuracy 0.909 · recall 0.706 · AUC 0.824 · KS 0.648. Limits: small test set, heavy missingness, no external validation.

<p align="center">
  <img src="img/covid-feature-importance.png" alt="Feature importance of the tree-based model; the engineered has_disease feature ranks first" width="480">
</p>

<h3><a href="https://github.com/Corrosifu/Projet_MLA"><img src="img/title-adversarial.svg" alt="Adversarial ML" width="100%"></a></h3>

<p align="center">
  <img src="img/badges/metrics-adversarial.svg" alt="FGSM error 10.8 %, PGD error 98.2 %" height="28"><br>
  <img src="https://img.shields.io/github/last-commit/Corrosifu/Projet_MLA?style=flat-square&labelColor=18181b&color=8b5cf6&label=last%20commit" alt="Last commit" height="28">
  <img src="https://img.shields.io/github/stars/Corrosifu/Projet_MLA?style=flat-square&labelColor=18181b&color=8b5cf6&label=stars" alt="GitHub stars" height="28">
</p>

(MNIST, `eps = 0.25`, [reproduction of Goodfellow et al. 2015](https://github.com/Corrosifu/Projet_MLA)): adversarial training lowers the error of a maxout network on FGSM examples from 91.9 % to 10.8 % (paper: 89.4 % to 17.9 %), but a 20-step PGD attack still reaches **98.2 %**. The model mostly learned to resist the attack it was trained on. One seed, untuned recipe; the repository lists what is and is not reproduced.

</details>

---

## Stack

**AI & ML** &nbsp; <img src="https://img.shields.io/badge/Python-18181b?style=flat-square&logo=python&logoColor=a78bfa" alt="Python"> <img src="https://img.shields.io/badge/PyTorch-18181b?style=flat-square&logo=pytorch&logoColor=a78bfa" alt="PyTorch"> <img src="https://img.shields.io/badge/TensorFlow-18181b?style=flat-square&logo=tensorflow&logoColor=a78bfa" alt="TensorFlow"> <img src="https://img.shields.io/badge/scikit--learn-18181b?style=flat-square&logo=scikitlearn&logoColor=a78bfa" alt="scikit-learn"> <img src="https://img.shields.io/badge/Hugging%20Face-18181b?style=flat-square&logo=huggingface&logoColor=a78bfa" alt="Hugging Face"> <img src="https://img.shields.io/badge/XGBoost-18181b?style=flat-square" alt="XGBoost"> <img src="https://img.shields.io/badge/RAG-18181b?style=flat-square" alt="RAG"> <img src="https://img.shields.io/badge/NLP-18181b?style=flat-square" alt="NLP">

**Backend & MLOps** &nbsp; <img src="https://img.shields.io/badge/FastAPI-18181b?style=flat-square&logo=fastapi&logoColor=a78bfa" alt="FastAPI"> <img src="https://img.shields.io/badge/Docker-18181b?style=flat-square&logo=docker&logoColor=a78bfa" alt="Docker"> <img src="https://img.shields.io/badge/pytest-18181b?style=flat-square&logo=pytest&logoColor=a78bfa" alt="pytest"> <img src="https://img.shields.io/badge/GitHub%20Actions-18181b?style=flat-square&logo=githubactions&logoColor=a78bfa" alt="GitHub Actions"> <img src="https://img.shields.io/badge/Git-18181b?style=flat-square&logo=git&logoColor=a78bfa" alt="Git"> <img src="https://img.shields.io/badge/SQL-18181b?style=flat-square&logo=postgresql&logoColor=a78bfa" alt="SQL">

**Cloud & DevOps** &nbsp; <img src="https://img.shields.io/badge/Azure-18181b?style=flat-square&logo=microsoftazure&logoColor=a78bfa" alt="Azure"> <img src="https://img.shields.io/badge/Google%20BigQuery-18181b?style=flat-square&logo=googlebigquery&logoColor=a78bfa" alt="Google BigQuery"> <img src="https://img.shields.io/badge/GitLab-18181b?style=flat-square&logo=gitlab&logoColor=a78bfa" alt="GitLab"> <img src="https://img.shields.io/badge/Power%20BI-18181b?style=flat-square" alt="Power BI">

## Experience

- <img src="img/logos/sanofi.png" alt="Sanofi" height="34"> **Sanofi** · data scientist — Rare disease forecasting (XGBoost) (current).
- <img src="img/logos/jlc.png" alt="Jaeger-LeCoultre" height="34"> **Jaeger-LeCoultre** · data science intern (2023) — supply-chain demand forecasting (XGBoost, Random Forest, LSTM on BigQuery and SQL Server); improved the weighted MAPE by **45 %** compared with the business teams' own forecasts.
- <img src="img/logos/sorbonne.png" alt="Sorbonne Université" height="34"> **Sorbonne Université** · research intern (2022) — reinforcement learning for autonomous parking: LQR, DDPG and DQN controllers in HighwayEnv.
- **TurtleBot autonomous racing** (2022) — ROS and Gazebo, LIDAR/camera/IMU, OpenCV colour detection, PID tuning.

## Education

- <img src="img/logos/efrei.png" alt="EFREI" height="34"> **Mastère Spécialisé Data & Generative AI Engineering** — EFREI (in progress)
- <img src="img/logos/sorbonne.png" alt="Sorbonne Université" height="34"> <img src="img/logos/ensam.png" alt="Arts et Métiers" height="34"> **MSc Robotics & Artificial Intelligence (SAR)** — Sorbonne Université, 2023, joint programme with ENSAM (Arts et Métiers)
