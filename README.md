# Customer Segmentation & Churn Analysis
> End-to-end data science project — from raw telecom data to actionable business recommendations

---

## Project Overview

This project analyzes customer churn for a telecom company using the IBM Telco Customer Churn dataset. The goal is to understand **who is leaving, why they are leaving, and what the business should do about it** — going beyond simple model accuracy to deliver real, actionable insights.

The project combines two types of segmentation — risk-based and behavioral — with a churn prediction model to produce a complete retention strategy framework.

---

## Business Problem

The company has a **26.6% churn rate** — meaning 1 in 4 customers is leaving. A healthy telecom sits at 10–15%. This analysis identifies the highest risk customer groups, quantifies their value, and recommends targeted retention actions for each segment.

---

## Dataset

- **Source:** IBM Telco Customer Churn Dataset (Kaggle)
- **Size:** 7,032 customers, 21 features after cleaning
- **Target Variable:** `Churn Value` (0 = Stayed, 1 = Churned)

---

## Project Structure

```
customer-churn-analysis/
│
├── Customer_Segmentation_Clean.ipynb   # Main notebook — runs top to bottom
├── Customer_Segmentation_Project_Notes.md  # Detailed project notes
├── Telco_customer_churn.xlsx           # Dataset
└── README.md                           # This file
```

---

## Approach

### Step 1 — Data Cleaning
- Dropped 12 columns with zero predictive value — single-value columns (Country, State), geographic columns (City, Zip Code, Lat/Long), identifier (CustomerID), and data leakage columns (Churn Score, Churn Reason, Churn Label)
- Fixed `Total Charges` — stored as object due to blank spaces, converted to float
- Removed 11 rows with blank Total Charges values
- Result: Zero nulls across all 21 columns

### Step 2 — Exploratory Data Analysis
Key findings from EDA:

| Factor | Finding | Insight |
|--------|---------|---------|
| Contract Type | Month-to-month: 43% churn, Two year: 3% | No commitment = easy to leave |
| Internet Service | Fiber optic: 42% churn despite being premium | High price, unmet expectations |
| Senior Citizens | 42% churn vs 24% for non-seniors | Service complexity or pricing issue |
| Monthly Charges | Churned customers pay $74 vs $61 for stayed | Price sensitivity is a real driver |
| Tenure | Churned customers stayed only 18 months vs 38 | First 18 months is the danger zone |

### Step 3 — Risk Segmentation
Customers segmented by contract type and tenure into 5 groups:

| Segment | Count | Avg Monthly Charges | Avg Tenure | Key Insight |
|---------|-------|-------------------|------------|-------------|
| High Risk | 1,217 | $51.92 | 7 months | Brand new, not yet committed |
| Medium Risk | 1,003 | $73.04 | 38 months | High value, still no contract — most dangerous to lose |
| Low Risk | 1,306 | $62.54 | 42 months | Stable, one year contract |
| Loyal | 1,637 | $60.11 | 57 months | Champions — nearly 5 years average tenure |
| Churned | 1,869 | $74.44 | 18 months | Already lost |

### Step 4 — Behavioral Segmentation (KMeans Clustering)
Applied KMeans clustering on 9 service columns (encoded to 19 binary features) to identify 4 natural customer types:

| Cluster | Size | Churn Rate | Avg Charges | Profile |
|---------|------|-----------|-------------|---------|
| DSL Power User | 1,420 | 10% | $81 | Fully loaded DSL — satisfied, loyal |
| Phone Only / No Internet | 2,924 | 25% | $42 | Minimal services, largest group |
| DSL Basic | 680 | 25% | $42 | DSL with no add-ons |
| Fiber Optic Power User | 2,008 | 41% | $94 | Premium price, highest churn — unmet expectations |

**Key finding:** DSL Power Users and Fiber Optic Power Users have almost identical service profiles — both fully loaded with streaming and add-ons. Yet churn is 10% vs 41%. The difference is internet type and price. Fiber optic customers pay more and expect more — and are leaving when those expectations aren't met.

### Step 5 — Combined Segmentation Analysis
Cross-analyzing risk segments with behavioral clusters revealed the most actionable groups:

| Risk + Cluster | Count | Avg Charges | Avg Tenure | Priority |
|----------------|-------|-------------|------------|----------|
| Medium Risk + Fiber Optic | 437 | $93 | 41 months | 🔴 Highest |
| High Risk + Fiber Optic | 184 | $88 | 9 months | 🔴 High |
| High Risk + Phone Only | 800 | $43 | 6 months | 🟠 Upsell |
| Loyal + DSL Power User | 609 | $87 | 63 months | 🟢 Reward |

### Step 6 — Churn Prediction Model
Trained and compared two models:

| Model | Churn Recall | Churn Precision | ROC-AUC |
|-------|-------------|----------------|---------|
| Logistic Regression | 79% | 50% | 0.842 |
| XGBoost | 65% | 53% | 0.823 |

**Logistic Regression outperforms XGBoost** — the relationships between features and churn are largely linear (contract type, tenure, charges directly drive churn). Logistic Regression handles this well. XGBoost shines on complex non-linear patterns not dominant in this dataset.

**Why recall matters more than precision here:** Missing an actual churner (false negative) means losing a customer forever. Incorrectly flagging someone as a churner (false positive) only means sending an unnecessary retention offer — a much smaller cost.

---

## Business Recommendations

| Priority | Segment | Action | Rationale |
|----------|---------|--------|-----------|
| 🔴 Urgent | Medium Risk + Fiber Optic (437 customers) | Offer annual contract discount | Paying $93/month, survived 41 months but still on month-to-month — one competitor offer away from leaving |
| 🔴 High | High Risk + Fiber Optic (184 customers) | Immediate personal outreach | Brand new, paying $88, already showing fiber optic churn pattern |
| 🟠 Medium | High Risk + Phone Only (800 customers) | Upsell internet bundle | Only 6 months in, paying $43 — engaged early with the right offer, they could become DSL Power Users |
| 🟢 Protect | Loyal + DSL Power User (609 customers) | Loyalty reward program | 63 months average tenure, $87/month — these are your champions, appreciate them before a competitor does |
| ⚪ Low | DSL Basic any risk | Minimal retention spend | Low charges, low value — not worth heavy investment |

---

## Key Takeaways

1. **Contract type is the single strongest churn predictor** — month-to-month customers churn at 43% vs 3% for two-year contracts. Converting customers to longer contracts should be the #1 retention lever.

2. **Fiber optic is a churn risk, not a loyalty driver** — counterintuitive but clear in the data. Premium pricing without matching service quality drives the highest-value customers away fastest.

3. **The first 18 months is the danger zone** — churned customers averaged only 18 months tenure. Early engagement programs targeting months 1–18 could dramatically reduce churn.

4. **Simple models can beat complex ones** — Logistic Regression outperformed XGBoost on this dataset. Always start simple and add complexity only when the data demands it.

5. **Segmentation without business reasoning is incomplete** — the real value of this project isn't the model accuracy, it's knowing which 437 customers to call first and what to offer them.

---

## Tech Stack

- **Python** — pandas, numpy, matplotlib, seaborn
- **Machine Learning** — scikit-learn (Logistic Regression, KMeans, StandardScaler), XGBoost
- **Environment** — Jupyter Notebook / Anaconda

---

## How to Run

1. Clone the repo
2. Place `Telco_customer_churn.xlsx` in the same folder as the notebook
3. Open `Customer_Segmentation_Clean.ipynb`
4. Run `Kernel → Restart & Run All`

---

## Author
Built as a portfolio project to demonstrate end-to-end data science skills — data cleaning, EDA, unsupervised learning, supervised learning, and business reasoning.
