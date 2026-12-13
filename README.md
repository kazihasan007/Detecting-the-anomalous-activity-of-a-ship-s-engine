# ⚓ Ship Engine Anomaly Detection

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?style=flat-square&logo=pandas&logoColor=white)

> **Can we flag abnormal engine behaviour from routine sensor readings before it turns into a breakdown?**

## TL;DR
- Compared a **statistical baseline (IQR)** with two **unsupervised ML** methods, **One-Class SVM** and **Isolation Forest**, on six engine sensor streams.
- **Isolation Forest** flagged **3.0%** of readings as anomalous. That sits inside the expected 1–5% anomaly rate, and the method was the most consistent and easiest to configure.
- Proposed a path to **real-time predictive maintenance** monitoring.

## Data
Six continuous sensor features, one row per snapshot of engine state:

`Engine RPM` · `Lub oil pressure` · `Fuel pressure` · `Coolant pressure` · `Lub oil temperature` · `Coolant temperature`

No missing or duplicate values. Anomalies are expected to make up **1–5%** of observations. There are no labels, so this is an **unsupervised** problem.

## Approach
1. **EDA:** descriptive statistics, histograms and boxplots per sensor.
2. **IQR baseline:** flagged a reading if any feature fell outside Q1 − 1.5·IQR or Q3 + 1.5·IQR.
3. **One-Class SVM** (`nu = 0.03`, `gamma = 0.1`) on standardised features.
4. **Isolation Forest** (`contamination = 0.03`).
5. **PCA projections** to see where flagged points sit relative to normal behaviour.

## Results

| Method | % flagged | Strengths | Weaknesses |
|---|---|---|---|
| IQR | ~3.7% | Simple, explainable per feature | Univariate, misses combinations of readings that are only unusual together |
| One-Class SVM | ~3.1% | Flexible, non-linear boundary | Sensitive to `nu` / `gamma`, harder to tune |
| **Isolation Forest** | **~3.0%** | Multivariate, stable, few parameters | Contamination rate must be set from domain knowledge |

## Recommendations
- Deploy **Isolation Forest** as a real-time scorer on incoming sensor data, with the IQR rules kept as a readable second check.
- Pass flagged events to engineers for review and use their feedback as labels for future supervised models.
- Re-tune the contamination threshold as more maintenance outcomes are recorded.

## Repository contents
| File | Description |
|---|---|
| `HOQUE_KAZI_CAM_C101_W5_Mini-project.ipynb` | Full analysis notebook |
| `HOQUE_KAZI_CAM_C101_W5_Mini-project-1.pdf` | Written report |

---
*Part of the Cambridge Data Science Career Accelerator. See my [profile](https://github.com/kazihasan007) for more projects.*
