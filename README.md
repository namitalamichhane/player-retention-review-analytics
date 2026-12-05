# Mobile Game Player Retention, A/B Testing & Review Forecasting

An end-to-end game analytics portfolio project combining **experimental A/B test evaluation**, **machine learning retention modeling**, and **cross-title NLP review & time-series forecasting** across *Cookie Cats*, *War Robots*, and *Rush Royale*.

---

## Executive Summary

1. **A/B Testing (*Cookie Cats*, $n = 90,189$ players):** Moving the first progression gate from **Level 30 (`gate_30`)** to **Level 40 (`gate_40`)** caused a statistically significant **0.82 percentage-point drop in Day-7 retention** (19.02% vs. 18.20%, $p = 0.0016$), with 1,000-iteration bootstrap resampling confirming a **99.9% probability** that `gate_30` outperforms `gate_40`.
2. **Day-7 Retention Modeling (*Cookie Cats*):** Logistic Regression (**ROC-AUC = 0.8890**) and Gradient Boosting (**ROC-AUC = 0.8887**) confirm that gameplay volume (`log_rounds`, **OR = 4.16**) is the dominant retention signal, while moving the gate to `gate_40` reduces retention odds by **7.10% (OR = 0.9290)** even after controlling for engagement.
3. **Cross-Title Review NLP & Update Impact (*War Robots* vs. *Rush Royale*, $n = 20,000$ reviews):** Both titles exhibit nearly identical overall sentiment (~35.7% Negative, ~6.6% Neutral, ~57.7% Positive), but *War Robots* shows nearly **2x the concentration of "pay win" complaints** (902 vs. 482 mentions), whereas *Rush Royale* exhibits sharper post-update dissatisfaction ("new update" complaints and version **27.1.97836** dropping to **2.79★**).
4. **Daily Rating Forecasting & Spike Detection (*War Robots*):** A Prophet time-series model achieved a **0.496-star MAE** on a 14-day holdout, while a $+2\sigma$ anomaly detector (**threshold: 66.8% daily negative share**) flagged **9 major sentiment spikes** tied directly to updates **11.5.0, 11.8.0, 12.0.0, 12.2.1, and 12.5.0**.

---

## Key Results & Visuals

### 1. Progression Gate A/B Test (`notebooks/01_ab_testing_eda.ipynb`)

| Metric | `gate_30` ($n = 44,700$) | `gate_40` ($n = 45,489$) | Difference | p-value | Decision |
| :--- | :---: | :---: | :---: | :---: | :--- |
| **Day-1 Retention** | 44.82% | 44.23% | +0.59 pp | 0.0744 | Not significant ($\alpha = 0.05$) |
| **Day-7 Retention** | **19.02%** | **18.20%** | **+0.82 pp** | **0.0016** | **Significant — Keep `gate_30`** |

![Cookie Cats A/B Test Results](outputs/charts/01_ab_test_results.png)

---

### 2. Cross-Title Player Review Comparison (`notebooks/02_player_review_nlp.ipynb`)
Scraped **10,000 English Google Play reviews** each for *War Robots* (407-day window: Oct 2025 – Dec 2026) and *Rush Royale* (939-day window: May 2024 – Dec 2026):

| Game | Reviews | Positive (4–5★) | Neutral (3★) | Negative (1–2★) | Lowest-Rated App Version ($n \ge 30$) |
| :--- | :---: | :---: | :---: | :---: | :--- |
| **War Robots** | 10,000 | 57.61% | 6.67% | 35.72% | `12.5.0` (**3.33★**, $n=619$) |
| **Rush Royale** | 10,000 | 57.79% | 6.52% | 35.69% | `27.1.97836` (**2.79★**, $n=302$) |

![MY.GAMES Review Comparison](outputs/charts/02_mygames_comparison.png)

---

### 3. Prophet Daily Rating Forecast & Anomaly Alerts (`notebooks/02_player_review_nlp.ipynb`)
* **Forecast Accuracy:** **0.496-star MAE** across a 14-day out-of-sample holdout on *War Robots* daily average ratings.
* **Anomaly Detection:** Flagged **9 negative-sentiment spikes** exceeding the **66.8% daily negative share** threshold—including consecutive spike clusters on May 1–3, 2026 (70.0%–75.0% negative under v12.0.0) and Nov 19 & 29, 2026 (up to 76.7% negative under v12.5.0).

![War Robots Prophet Forecast and Spikes](outputs/charts/02_rating_forecast_spikes.png)

---

### 4. Day-7 Retention Prediction Model (`notebooks/03_retention_model.ipynb`)
* **Logistic Regression ROC-AUC:** `0.8890` | **Gradient Boosting ROC-AUC:** `0.8887`
* **Feature Effects:** `log1p(sum_gamerounds)` increases retention odds by **4.16x** per unit log-increase, whereas `gate_40` reduces retention odds by **7.10% (OR = 0.9290)** relative to `gate_30`.

![Day-7 Retention Model ROC and Odds Ratios](outputs/charts/03_retention_model_roc.png)

---

## Limitations & Methodological Notes
1. **Sample Ratio Mismatch (SRM):** The *Cookie Cats* dataset exhibits a slight group allocation imbalance (49.56% `gate_30` vs. 50.44% `gate_40`, $\chi^2 = 6.9024, p = 0.0086$). While practically minor, production telemetry pipelines would investigate randomization logging before shipping.
2. **Engagement / Retention Overlap:** `sum_gamerounds` records cumulative rounds played across the entire first week rather than Day-1-only activity. Consequently, the classifier functions as an engagement-based retention indicator and effect-size check for `gate_40` rather than a strict Day-1 early-warning model.
3. **Review Scrape Time Horizon:** Scraping the 10,000 newest English Google Play reviews captures ~13.5 months for *War Robots* versus ~31 months for *Rush Royale* due to differences in daily review velocity.

---

## Repository Structure

```text
player-retention-review-analytics/
├── data/
│   ├── raw/
│   │   ├── cookie_cats.csv              # 90,189-player A/B test dataset
│   │   └── mygames_reviews.csv          # 20,000 scraped reviews (War Robots & Rush Royale)
│   └── processed/
│       └── cookie_cats_clean.csv        # Cleaned A/B test dataset
├── notebooks/
│   ├── 01_ab_testing_eda.ipynb          # SRM check, z-tests, and bootstrap intervals
│   ├── 02_player_review_nlp.ipynb       # Sentiment NLP, appVersion drops, Prophet forecast & spikes
│   └── 03_retention_model.ipynb         # Logistic Regression & Gradient Boosting retention models
├── outputs/
│   ├── charts/                          # High-resolution PNG charts embedded above
│   └── reports/
│       └── executive_summary.md         # Concise stakeholder summary
├── requirements.txt
└── README.md