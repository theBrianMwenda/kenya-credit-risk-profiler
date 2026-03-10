# 📊 Kenya Mobile Credit Risk Profiler

> An end-to-end data analytics project segmenting mobile borrower risk profiles among Nairobi residents — combining behavioral finance theory with machine learning.

[![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)](https://python.org/)
[![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat&logo=pandas&logoColor=white)](https://pandas.pydata.org/)
[![Scikit-learn](https://img.shields.io/badge/Scikit--learn-F7931E?style=flat&logo=scikit-learn&logoColor=white)](https://scikit-learn.org/)
[![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=flat&logo=jupyter&logoColor=white)](https://jupyter.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

---

## 🌍 Project Context

Kenya's mobile lending market is one of the fastest-growing in Africa — yet **over-indebtedness and default rates** remain high. Most credit risk models used by Kenyan fintechs were trained on Western data and don't reflect local borrower behavior.

This project uses **primary survey data from 286 Nairobi CBD respondents** to build a Kenya-specific mobile credit risk segmentation model, grounded in behavioral finance theory and validated with Stata regression analysis.

**This project is directly connected to my undergraduate research thesis** on consumer perception of mobile loan apps and personal debt management.

---

## 🔬 Research Framework

The analysis applies three established theoretical frameworks:

| Framework | Application in This Project |
|-----------|----------------------------|
| **Technology Acceptance Model (TAM)** | Perceived usefulness & ease of use as adoption predictors |
| **Theory of Planned Behavior (TPB)** | Subjective norms and behavioral intention to borrow |
| **Behavioral Finance Theory** | Loss aversion, mental accounting, and debt rationalization |

---

## 📁 Project Structure

```
kenya-credit-risk-profiler/
├── data/
│   ├── raw/                      # Original survey data (anonymized)
│   ├── processed/                # Cleaned, analysis-ready datasets
│   └── external/                 # Supplementary Kenyan fintech data
├── notebooks/
│   ├── 01_data_cleaning.ipynb        # Import, clean, validate survey data
│   ├── 02_exploratory_analysis.ipynb # EDA — distributions, correlations, viz
│   ├── 03_feature_engineering.ipynb  # TAM/TPB score construction
│   ├── 04_segmentation.ipynb         # K-Means borrower clustering
│   ├── 05_risk_classification.ipynb  # Logistic Regression + Decision Tree
│   └── 06_insights_dashboard.ipynb   # Final visual summary
├── src/
│   ├── data_utils.py             # Data loading and cleaning helpers
│   ├── features.py               # Feature engineering functions
│   ├── models.py                 # ML model wrappers
│   └── visualizations.py        # Reusable chart functions
├── outputs/
│   ├── figures/                  # All generated charts (PNG/SVG)
│   └── reports/                  # Summary findings (PDF/HTML)
├── stata/
│   └── regression_validation.do  # Stata .do file — multiple linear regression
├── requirements.txt
└── README.md
```

---

## 🔄 Analysis Pipeline

```
📋 Survey Data (n=286, Nairobi CBD)
         │
         ▼
🧹 Data Cleaning & Validation (Pandas)
   • Remove duplicates and null responses
   • Encode categorical variables (Likert scales → numeric)
   • Validate with Yamane's formula (stratified sampling check)
         │
         ▼
🔍 Exploratory Data Analysis (Seaborn + Matplotlib)
   • Borrower demographic distributions
   • Loan app usage frequency by income bracket
   • Repayment behaviour patterns
   • TAM score correlations
         │
         ▼
⚙️ Feature Engineering
   • TAM composite score (Perceived Usefulness + Ease of Use)
   • TPB intention score (Attitude + Norms + Control)
   • Financial stress index (debt-to-income ratio proxy)
   • Default risk indicator (self-reported repayment difficulty)
         │
         ▼
🔵 Borrower Segmentation — K-Means Clustering
   • Optimal k via Elbow Method + Silhouette Score
   • Segments: Low Risk · Medium Risk · High Risk · Vulnerable
         │
         ▼
🎯 Risk Classification — Supervised ML
   • Logistic Regression (baseline)
   • Decision Tree (interpretability)
   • Evaluation: Accuracy, Precision, Recall, F1, AUC-ROC
         │
         ▼
✅ Stata Validation
   • Multiple linear regression on key hypotheses
   • Correlation matrix and significance testing
         │
         ▼
📊 Visual Dashboard & Findings Report
```

---

## 📊 Key Variables

| Variable | Type | Description |
|----------|------|-------------|
| `perceived_usefulness` | Ordinal (1–5) | TAM — how useful the app is perceived |
| `ease_of_use` | Ordinal (1–5) | TAM — ease of using mobile loan apps |
| `subjective_norm` | Ordinal (1–5) | TPB — social pressure to borrow |
| `repayment_difficulty` | Binary | Self-reported repayment challenge |
| `num_active_loans` | Integer | Number of concurrent mobile loans |
| `income_bracket` | Categorical | Monthly income range (KES) |
| `loan_frequency` | Ordinal | How often respondent borrows |
| `financial_literacy_score` | Composite | Derived from 5 knowledge questions |
| `risk_segment` | Categorical | **Target variable** — Low/Med/High/Vulnerable |

---

## 🛠️ Tech Stack

```python
# Core
pandas==2.1.0
numpy==1.26.0

# Visualization
matplotlib==3.8.0
seaborn==0.13.0
plotly==5.17.0

# Machine Learning
scikit-learn==1.3.0

# Notebook
jupyter==1.0.0
jupyterlab==4.0.0

# Stats
scipy==1.11.0
statsmodels==0.14.0
```

Install all:
```bash
pip install -r requirements.txt
```

---

## 🚀 Getting Started

```bash
# Clone the repository
git clone https://github.com/thebrianmwenda/kenya-credit-risk-profiler.git
cd kenya-credit-risk-profiler

# Install dependencies
pip install -r requirements.txt

# Launch Jupyter
jupyter lab

# Open notebooks in order: 01 → 02 → 03 → 04 → 05 → 06
```

---

## 📈 Key Findings (Preliminary)

> *Full findings published upon thesis completion.*

- **TAM's ease-of-use** is a stronger predictor of loan app adoption than perceived usefulness among Nairobi CBD residents — contrary to findings in Western studies
- **High-risk borrowers** cluster around respondents with 3+ concurrent mobile loans and low financial literacy scores
- **Perceived financial risk** moderates the relationship between subjective norms and borrowing intention — a finding not captured by standard TAM
- Respondents in the **KES 10,000–30,000/month** bracket show the highest default risk despite not being the lowest income group (consistent with over-indebtedness literature)

---

## 📚 References & Frameworks

- Davis, F.D. (1989). Technology Acceptance Model
- Ajzen, I. (1991). Theory of Planned Behavior
- Thaler, R. & Sunstein, C. (2008). Behavioral Finance & Nudge Theory
- Yamane, T. (1967). Stratified sampling formula
- CBK Annual Report on Mobile Lending (2023)

---

## 👨‍💻 Author

**Brian Mwenda**
Data Analyst · BBIT Student · KCA University · Nairobi, Kenya

[![LinkedIn](https://img.shields.io/badge/LinkedIn-thebrianmwenda-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/thebrianmwenda)

---

## 📄 License

MIT License — see [LICENSE](LICENSE) for details.

---

> *"Data doesn't lie — but only if you ask it the right questions."*
