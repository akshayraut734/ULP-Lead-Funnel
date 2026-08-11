# 🎯 Lead Funnel Analysis & Conversion Scoring (ULP Lead Funnel)

An end-to-end Marketing Analytics and Machine Learning pipeline designed to optimize lead conversion rates, identify sales funnel drop-offs, and assign predictive Lead Scores to target high-potential prospects.

---

## 📌 Project Overview

In digital marketing and customer acquisition, sales teams often interact with numerous leads but face low conversion efficiency. This project analyzes lead progression through the conversion funnel (from initial inquiry to final customer acquisition), identifies key drivers of lead conversion, and constructs a predictive **Lead Scoring Engine** to prioritize prospects for outreach.

---

## 📊 Key Business Objectives & Impact

* **Lead Conversion Optimization:** Build a predictive model to identify leads most likely to convert into paying customers.
* **Predictive Lead Scoring (0–100 Scale):** Assign dynamic probability-based scores to incoming leads so sales teams can focus on high-intent prospects ("Hot Leads").
* **Funnel Bottleneck Identification:** Pinpoint drop-off stages across marketing channels, website interaction metrics, and customer touchpoints.
* **Resource Optimization:** Reduce Customer Acquisition Cost (CAC) and increase sales team productivity by minimizing effort spent on unpromising leads.

---

## 🛠️ Data Pipeline & Methodology

1. **Exploratory Data Analysis (EDA) & Data Preprocessing:**
   * Handled missing values, redundant columns, and dummy placeholder values (e.g., `'Select'` inputs in web forms).
   * Feature engineering based on digital footprint metrics: `Total Time Spent on Website`, `Total Visits`, `Page Views Per Visit`, `Lead Source`, and `Last Activity`.

2. **Feature Selection & Multicollinearity Diagnostics:**
   * Applied **Recursive Feature Elimination (RFE)** to select the most impactful predictor variables.
   * Evaluated **Variance Inflation Factor (VIF)** and $p$-values ($\alpha = 0.05$) to eliminate multicollinearity among sales indicators.

3. **Model Development & Threshold Tuning:**
   * **Baseline Model:** Logistic Regression for interpretable probability scoring and odds-ratio analysis.
   * **Advanced Estimators:** Decision Trees, Random Forests, and XGBoost for non-linear behavioral pattern recognition.
   * **Probability Threshold Optimization:** Balanced Sensitivity (Recall) vs. Specificity trade-offs to determine the optimal probability cutoff for lead conversion.

4. **Model Performance Evaluation:**
   * Evaluated using ROC-AUC Curves, Precision-Recall Curves, Confusion Matrices, and Accuracy / F1-Score metrics.

---

## 📂 Repository Structure

```text
ULP-Lead-Funnel/
│
├── data/
│   └── lead_funnel_data.csv           # Historical lead interaction records and conversion status
├── notebooks/
│   └── Lead_Funnel_Analysis.ipynb     # Complete EDA, feature selection, modeling & lead scoring
├── README.md                          # Project documentation
└── requirements.txt                    # Python dependencies
