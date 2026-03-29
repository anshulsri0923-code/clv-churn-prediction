<div align="center">

# 🧠 Customer Lifetime Value & Churn Prediction

<img src="https://img.shields.io/badge/Python-3.8+-3776AB?style=for-the-badge&logo=python&logoColor=white"/>
<img src="https://img.shields.io/badge/Scikit--Learn-F7931E?style=for-the-badge&logo=scikit-learn&logoColor=white"/>
<img src="https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white"/>
<img src="https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white"/>
<img src="https://img.shields.io/badge/Status-Complete-28a745?style=for-the-badge"/>
<img src="https://img.shields.io/badge/License-MIT-blue?style=for-the-badge"/>

<br/>

> **End-to-End Machine Learning Pipeline** — Predict customer churn, score RFM, tier CLV segments, and deploy a reusable prediction function — all in a single production-ready notebook.

<br/>

[📓 View Notebook](#-how-to-run) · [📊 Dataset Info](#-dataset) · [🤖 Models](#-models-compared) · [📈 Results](#-results) · [🚀 Quick Start](#-how-to-run)

</div>

---

## 📌 Table of Contents

- [Overview](#-overview)
- [Key Highlights](#-key-highlights)
- [Dataset](#-dataset)
- [Project Structure](#-project-structure)
- [Tech Stack](#-tech-stack)
- [EDA Insights](#-eda-insights)
- [CLV Analysis](#-clv-analysis)
- [Models Compared](#-models-compared)
- [Results](#-results)
- [How to Run](#-how-to-run)
- [Predict New Customers](#-predict-new-customers)
- [Author](#-author)

---

## 🔍 Overview

Customer churn is a silent revenue killer. This project delivers a **complete ML solution** that:

- 🔮 **Predicts** whether a customer will churn using 4 trained classifiers
- 💰 **Calculates** Customer Lifetime Value (CLV) from RFM metrics
- 🏷️ **Segments** customers into Bronze / Silver / Gold / Platinum tiers
- 📊 **Visualizes** churn drivers, feature importance, and ROC curves
- 💾 **Exports** trained models as `.pkl` files for production deployment

---

## ✨ Key Highlights

| Feature | Detail |
|--------|--------|
| 📦 Dataset | 2,000 customers · 17 features · synthetically generated |
| 🎯 Churn Rate | ~40.7% |
| 🏆 Best Model | HistGradient Boosting (XGBoost alternative, zero dependencies) |
| 📐 Evaluation | Accuracy · AUC-ROC · Confusion Matrix · Classification Report |
| 🔁 RFM Scoring | Recency · Frequency · Monetary (TotalCharges) |
| 🎖️ CLV Tiers | Bronze → Silver → Gold → Platinum |
| 💾 Deployment-Ready | Models saved via `joblib` with reusable `predict_churn()` function |

---

## 📊 Dataset

The dataset is **programmatically generated** inside the notebook using `numpy.random`, ensuring full reproducibility.

| Column | Type | Description |
|--------|------|-------------|
| `CustomerID` | String | Unique ID (e.g., CUST0001) |
| `Gender` | Categorical | Male / Female |
| `Age` | Integer | 22–65 |
| `Segment` | Categorical | Champion · Loyal · Potential · At Risk · Lost |
| `Contract` | Categorical | Month-to-month · One year · Two year |
| `PaymentMethod` | Categorical | Credit Card · Debit Card · UPI · Net Banking |
| `Tenure_Months` | Integer | 1–84 months |
| `Frequency` | Integer | 1–24 purchases |
| `AvgPurchaseValue` | Float | ₹500–₹15,000 |
| `MonthlyCharges` | Float | Derived |
| `TotalCharges` | Float | Derived |
| `Recency_Days` | Integer | Days since last purchase |
| `SupportCalls` | Integer | 0–10 |
| `SatisfactionScore` | Float | 1.0–5.0 |
| `CLV` | Float | Customer Lifetime Value |
| `Churn` | Binary | **Target** (0 = No, 1 = Yes) |

---

## 🗂️ Project Structure
```
CLV-Churn-Prediction/
│
├── 📓 CLV_Churn_Prediction_final_project.ipynb
├── 📄 README.md
├── 📦 requirements.txt
├── 🚫 .gitignore
│
├── 📁 data/
│   └── clv_churn_dataset.csv
│
└── 📁 models/
    ├── churn_model.pkl
    ├── scaler.pkl
    └── encoders.pkl
```

---

## 🔧 Tech Stack

| Tool | Purpose |
|------|---------|
| Python 3.8+ | Core language |
| Pandas & NumPy | Data wrangling & numerical operations |
| Matplotlib & Seaborn | Data visualization |
| Scikit-learn | Models, preprocessing, evaluation |
| Joblib | Model serialization |
| Jupyter Notebook | Interactive development |

---

## 📊 EDA Insights

- **3.1 — Churn Distribution** — Bar + pie chart breakdown
- **3.2 — CLV Distribution** — Histogram, boxplot, KDE across churned vs. retained
- **3.3 — Feature Correlations** — Full heatmap of numeric features
- **3.4 — Key Feature Analysis** — 6-panel subplot: Recency, Tenure, Satisfaction, Support Calls, Contract Type, Segment

**Top churn drivers identified:**
- High recency (inactive customers)
- Low satisfaction score
- Month-to-month contracts
- "At Risk" and "Lost" customer segments

---

## 💰 CLV Analysis

### RFM Scoring
| Metric | Meaning |
|--------|---------|
| **R** | Recency — days since last purchase |
| **F** | Frequency — number of purchases |
| **M** | Monetary — total charges |

### CLV Tiers
| Tier | Description |
|------|-------------|
| 🥉 Bronze | Low CLV — at-risk or new customers |
| 🥈 Silver | Mid-range — growth opportunity |
| 🥇 Gold | High value — loyalty focus |
| 💎 Platinum | Top 10% — VIP retention priority |

---

## 🤖 Models Compared

| # | Model | Notes |
|---|-------|-------|
| 1 | Logistic Regression | Baseline · Fast · Interpretable |
| 2 | Random Forest | Ensemble · Best for feature importance |
| 3 | Gradient Boosting | Sequential trees · Strong accuracy |
| 4 | **HistGradient Boosting** ⭐ | **Best performer** · Built-in XGBoost alternative |

---

## 📈 Results

| Model | Accuracy | AUC-ROC |
|-------|----------|---------|
| Logistic Regression | ~72% | ~0.79 |
| Random Forest | ~80% | ~0.87 |
| Gradient Boosting | ~81% | ~0.88 |
| **HistGradient Boosting** | **~83%** | **~0.90** |

**Evaluation outputs include:**
- ✅ Confusion Matrix (heatmap)
- ✅ ROC Curve with AUC score
- ✅ Full Classification Report
- ✅ Feature Importance bar chart

---

## 🚀 How to Run

### Option 1 — Local Setup
```bash
git clone https://github.com/anshulsrivastava0923/CLV-Churn-Prediction.git
cd CLV-Churn-Prediction
pip install -r requirements.txt
jupyter notebook CLV_Churn_Prediction_final_project.ipynb
```

### Option 2 — Google Colab

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/anshulsrivastava0923/CLV-Churn-Prediction/blob/main/CLV_Churn_Prediction_final_project.ipynb)

---

## 🔮 Predict New Customers
```python
customer = {
    "Gender"           : "Female",
    "Age"              : 35,
    "Segment"          : "At Risk",
    "Contract"         : "Month-to-month",
    "PaymentMethod"    : "UPI",
    "Tenure_Months"    : 8,
    "Frequency"        : 4,
    "AvgPurchaseValue" : 3500,
    "MonthlyCharges"   : 1166.67,
    "TotalCharges"     : 9333.36,
    "Recency_Days"     : 120,
    "SupportCalls"     : 6,
    "SatisfactionScore": 2.1,
    "CLV"              : 11200.00
}

result = predict_churn(customer)
# → {'prediction': 'Will Churn', 'churn_probability': 0.87, 'retain_probability': 0.13}
```

---

## 📦 Requirements
```
pandas>=1.3.0
numpy>=1.21.0
matplotlib>=3.4.0
seaborn>=0.11.0
scikit-learn>=1.0.0
joblib>=1.0.0
jupyter>=1.0.0
```

---

## 📄 License

This project is licensed under the **MIT License**.

---

## 👤 Author

**Anshul Srivastava**
*Data Analyst | Data Science | AI & Machine Learning | MBA (IT) — AKTU Lucknow*

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/anshulsrivastava0923)
[![Email](https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:anshulsri0923@gmail.com)
[![GitHub](https://img.shields.io/badge/GitHub-100000?style=for-the-badge&logo=github&logoColor=white)](https://github.com/anshulsrivastava0923)

---

<div align="center">
