# PharmaGlobal BI: Hybrid Analytics & Machine Learning for Pharma Supply

An end-to-end Business Intelligence project for **PharmaGlobal**, a mid-sized pharmaceutical distributor with a complex logistics operation (a case study provided by the course). It has two parts:

1. **Hybrid BI, on-premise vs. cloud:** the same KPIs and dashboards built twice, once on the **Microsoft stack** (SQL Server, SSAS Tabular and Power BI) and once on **Qlik Cloud**, then compared.
2. **Machine learning on top of BI:** consumption forecasting, consumption-level classification and item segmentation, integrated back into Qlik Cloud dashboards.

<p align="center"><img src="assets/powerbi_purchases_dashboard.png" width="90%" alt="Power BI purchases dashboard"></p>

---

## Part 1: Hybrid BI, Microsoft vs. Qlik Cloud

**Goal:** build analytically equivalent dashboards on two architectures and compare data modelling, analytical expressions, interactivity and time-to-insight.

**Pipeline:** requirements and KPI specification → ETL and data preparation in SQL Server → **star schema** analytical model (SSAS Tabular) → dashboards.

| Dashboard | KPIs |
|---|---|
| Purchases | Purchase value, quantity, average unit cost, year-over-year change %, number of suppliers |
| Consumption | Consumption value, quantity, average cost, annual average, number of cost centres |
| Comparative | Purchases vs. consumption, difference, purchases/consumption ratio |

Each dashboard also includes Pareto analysis of supplier concentration, top-10 items and suppliers, monthly values against target, and breakdowns by hospital.

<p align="center">
  <img src="assets/tabular_model.png" width="48%" alt="SSAS tabular model (star schema)">
  <img src="assets/qlik_purchases_dashboard.png" width="48%" alt="Same purchases dashboard rebuilt in Qlik Cloud">
</p>
<p align="center"><em>Left: SSAS Tabular model. Right: the same purchases dashboard rebuilt in Qlik Cloud.</em></p>

**Takeaway:** neither tool simply replaces the other. The Microsoft stack offers more structural robustness, semantic governance and on-premise integration. Qlik Cloud is faster to build with and more flexible for exploration. Each one delivers the most value in a different context.

---

## Part 2: Machine learning models

📁 [`ml-models/`](ml-models/)

| Research question | Approach | Result |
|---|---|---|
| **Q1/Q2:** Can monthly consumption per item be forecast, and which model works best? | 3-month moving-average baseline vs. Random Forest vs. XGBoost (temporal split, tested on 2018) | **XGBoost** has the best R² (0.771) and RMSE; the **baseline** has the best MAE and WAPE |
| **Q3:** Can item-month consumption be classified into operational levels (none / low / medium / high)? | Logistic Regression, Decision Tree, Random Forest | **Random Forest: 80.5% accuracy, 82.8% balanced accuracy** |
| **Q4:** Are there groups of items with similar consumption, frequency and value? | K-Means, with *k* chosen by silhouette score | *k* = 2: low-activity vs. high-activity/high-value items |

**Forecasting results (2018 test set)**

| Model | MAE | RMSE | R² | WAPE |
|---|---|---|---|---|
| 3-month moving average (baseline) | **1,304** | 6,959 | 0.756 | **37.7%** |
| XGBoost | 1,387 | **6,744** | **0.771** | 40.1% |
| Random Forest | 2,231 | 10,813 | 0.411 | 64.5% |

**Critical insight:** the most complex model does not win on every metric. For regular consumption patterns, a simple moving average is very competitive. XGBoost adds value when the goal is to explain variability and control large errors. This is why a baseline is always worth comparing against.

The models were then **integrated into Qlik Cloud** as dashboards for forecasts, consumption classes and item segments:

<p align="center"><img src="assets/qlik_forecast_dashboard.png" width="80%" alt="Qlik Cloud dashboard: real vs forecast consumption"></p>

---

## Repository structure

```
├── ml-models/
│   ├── pharmaglobal_modelos.ipynb   # forecasting, classification, clustering (with outputs)
│   └── pharmaglobal_modelos.py
├── ssas-tabular-model/              # SSAS Tabular project (Model.bim: tables, relationships)
├── docs/
│   ├── bi-hybrid-report_pt.pdf      # Part 1 report (Portuguese)
│   └── ml-models-report_pt.pdf      # Part 2 report (Portuguese)
└── assets/                          # dashboard screenshots
```

**Data:** the PharmaGlobal dataset was provided by the course and is **not included**. The Power BI (`.pbix`) and Qlik (`.qvf`) files are also left out, because they embed the full dataset; the screenshots above show the results. The notebook was written for Google Colab and expects the course `dataset.zip` in `/content`.

## Tech stack

SQL Server · SSAS Tabular · DAX · Power BI · Qlik Cloud · Python · scikit-learn · XGBoost · pandas

## Context

*Business Intelligence*, MSc in Data Science and Engineering, Universidade de Trás-os-Montes e Alto Douro (UTAD), 2025/2026. Group 13.

**Authors:** Rodrigo Cardoso, Leonardo Lopes, João Gama, Nuno Melo and Diogo Teixeira
