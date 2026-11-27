# Zhen Sun

**Data Science @ Monash University** | Experimentation · Applied ML · Data Quality

I build reproducible data products: experiment design, causal inference, leakage-safe ML pipelines, and decision dashboards. I care about knowing what the data can and cannot support.

## Selected projects

### [E-commerce Experimentation Platform](https://github.com/Hilbert-sun/ecommerce-experimentation-platform)
End-to-end A/B testing platform on **5.1M real e-commerce events** with **163.9K exposed users**. Covers PySpark ETL, user-level randomization, power/MDE, SRM, A/A, Welch, user-cluster bootstrap, CUPED, pre-specified segments, monitoring, and a Streamlit decision dashboard.
- Semi-synthetic treatment effects on real public behavior data, clearly disclosed.
- CUPED reduced net-revenue variance by **20.43%**; a +9.22% CVR scenario still required a limited rollout because guardrail intervals crossed.
- `Python` · `PySpark` · `SQL` · `CUPED` · `Streamlit`

### [Encounter Lab](https://github.com/Hilbert-sun/Machine-Learning-Experiment-Design-Predicting-Whether-Two-People-Will-Meet-in-the-Next-24-Hours)
Leakage-safe repeat-contact prediction on **2.43M Bluetooth proximity records** from 692 participants. Chronological splits, 24-hour label-window purging, participant holdout, rolling-origin validation, XGBoost and a label-free Hawkes baseline.
- 7-day XGBoost reached **AP 0.662** (+0.090 over 1-day history); participant holdout AP **0.651**.
- **541 tests**, CI, Streamlit research app, and a Time Machine backtest.
- `Python` · `XGBoost` · `scikit-learn` · `Hawkes process` · `Streamlit`

### [Retail Revenue & Retention Analytics](https://github.com/Hilbert-sun/retail-revenue-retention-analytics)
PostgreSQL warehouse and analytics marts over **1.07M transaction rows**. Reconciled **£20.97M gross revenue**, **£1.53M returns**, and **£19.45M net revenue**; handled **22.77%** missing customer IDs with a documented coverage boundary.
- 16 unit tests, 2 integration tests, and **10/10 blocking validations**.
- `PostgreSQL` · `SQL` · `Python` · `Power BI`

### [King's Park Climate Atlas](https://github.com/Hilbert-sun/kings-park-climate-atlas)
Reproducible R + D3.js climate analytics product with **12,187 daily observations**. Sunshine–radiation correlation **0.909**; annual radiation trend **+0.525 MJ/m² per decade** (Bootstrap 95% CI: +0.233 to +0.793).
- `R` · `D3.js` · `Docker` · `GitHub Pages`

## Other work

- [Interpretable Reddit Mental Health Text Classification](https://github.com/Hilbert-sun/5145-mental-health-detection) — TF-IDF, logistic regression vs. Naive Bayes, error analysis, threshold trade-offs. `R`
- [FIT5197 Happiness Prediction](https://github.com/Hilbert-sun/mental-health-happiness-prediction) — coursework: Kaggle regression/classification with ensemble models. `R`

## Stack

`Python` · `SQL` · `PySpark` · `R` · `pandas` · `scikit-learn` · `XGBoost` · `Streamlit` · `Power BI` · `Docker` · `GitHub Actions`

## Contact

- GitHub: [@Hilbert-sun](https://github.com/Hilbert-sun)
- Email: zsun0080@163.com
