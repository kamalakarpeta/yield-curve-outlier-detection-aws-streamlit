# Yield Curve Outlier Detection (AWS + Streamlit)

> Interactive outlier detection for newly constructed yield curves, deployed on AWS · **2019** · first cloud build

**Role at the time:** Product Specialist II · FactSet · *(2019 — cloud adoption)*
**Type:** Portfolio case study — architecture & approach are representative; production code is proprietary.

---

## Context

Newly constructed yield curves occasionally contained bad points — data-quality issues that, if undetected, propagated into pricing and risk. Validation was manual and inconsistent.

This project (**circa 2019**) delivered a **Streamlit** web app that flags outliers in yield-curve data using z-scores and whisker plots, and — crucially — was my **first cloud deployment**: provisioned on **AWS** with **Terraform**, fronted by **Nginx**, with **S3/Redshift** as the analytics store. It marks the **cloud-adoption** stage: the analytics matured from "a script on my machine" to "a governed service the whole desk can reach."

## Architecture

```mermaid
flowchart LR
  API[Internal yield-curve API] --> APP
  subgraph AWS
    direction LR
    APP[Streamlit app<br/>pandas · z-score · whisker plots]
    NGINX[Nginx reverse proxy] --> APP
    EC2[(EC2 instance)]
    S3[(S3<br/>artifacts / snapshots)]
    RS[(Redshift<br/>curve history)]
  end
  APP --> S3
  APP --> RS
  USERS[Desk users] --> NGINX
  TF[Terraform IaC] -. provisions .-> AWS
```

## Tech stack

- **Languages:** Python
- **App / viz:** Streamlit, Matplotlib / Seaborn, pandas, NumPy
- **Statistics:** z-score analysis, whisker/box-plot thresholds
- **Cloud:** AWS EC2 (compute), S3 (artifacts/snapshots), Redshift (curve history)
- **Web:** Nginx reverse proxy, SSH-secured access, security groups
- **IaC:** Terraform

## Data model & architecture

- **Curve snapshots** — each constructed curve stored as a tenor × rate series with an as-of timestamp, retained in **Redshift** for historical comparison and in **S3** for raw artifacts.
- **Outlier scoring view** — per-tenor z-scores computed against rolling historical distributions; thresholds drive the flags the app renders.
- **Stateless app, stateful store** — the Streamlit layer is disposable; history and artifacts live in S3/Redshift so the EC2 box can be re-provisioned at will.

## Key design decisions

- **Infrastructure as Code from day one** — Terraform made the EC2/Nginx deployment **repeatable and disposable**, not a hand-built pet server.
- **Z-score + whisker, not a black box** — interpretable statistical flags analysts can reason about and tune, appropriate for a validation tool.
- **Separate compute from state** — keeping history in Redshift/S3 meant the app server carried no precious state and could be rebuilt safely.
- **Make it reachable** — moving from a local script to an EC2-hosted service behind Nginx is what turned a personal tool into a team capability.

## Outcome & impact

- **Improved data quality** by catching yield-curve outliers before they reached pricing/risk.
- **Faster validation** — automated, interactive checks replaced manual eyeballing.
- **Wider reach** — a single deployed URL served the whole desk instead of one analyst's laptop.
- **Repeatable deploys** via Terraform — the first time my work was truly cloud-native and reproducible.

## Where this sits in my journey

Part of my journey toward **Staff Data Engineer**: the **2019 Cloud & IaC** stage, as a **Product Specialist II** at FactSet.

⏮ prev: [predictive-error-rca-ml-nlp](https://github.com/kamalakarpeta/predictive-error-rca-ml-nlp) · ⏭ next: [platform-usage-analytics-azure-powerbi](https://github.com/kamalakarpeta/platform-usage-analytics-azure-powerbi)
Full journey: https://kamalakarpeta.github.io

## Contact

LinkedIn: https://www.linkedin.com/in/kamalakarpeta/
