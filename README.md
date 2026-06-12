# 📉 Telco Customer Churn Analysis

## 📌 Project Overview
End-to-end churn analysis pipeline on 7,043 telecom customers — covering data cleaning, SQL window functions, 5-dimension risk segmentation, and data-driven retention recommendations visualized across 2 charts.
## 🛠️ Tools Used
- Python
- Pandas
- SQLite
- Matplotlib
- Google Colab

## 🔍 Key Findings

42.7% churn rate for month-to-month customers vs 2.8% for 2-year contracts
62% of customers churn in their first month — the critical onboarding window
2,224 high-risk customers identified contributing $100,131/month in revenue at risk
$139,131/month total revenue at risk across all segments
Electronic check users have the highest churn rate among payment methods

## 🏗️ Project Structure

Data Cleaning — fixed TotalCharges string→float, filled 11 nulls with median, validated 0 duplicates
SQL Analysis — 2 queries using SQLite + window functions for rolling churn averages by tenure
Risk Segmentation — 5-dimension rule-based scoring; binned into Low / Medium / High via pd.cut()
Recommendations — rule-based retention strategies per high-risk segment profile
Visualizations — 2 charts: churn rate by tenure, monthly revenue at risk by segment

## ⚙️ Setup
bashpip install pandas matplotlib openpyxl
Dataset: IBM Telco Customer Churn (Kaggle) — 7,043 customers, 33 columns
## 📊 Results
MetricValueOverall churn rate26.5%Month-to-month churn42.7%Two-year contract churn2.8%High-risk customers2,224High-risk revenue at risk$100,131/monthTotal revenue at risk$139,131/month

## 📈 Visualizations

**Churn Rate by Tenure**
![Churn by Tenure](churn_by_tenure.png)

**Monthly Revenue at Risk by Segment**
![Revenue at Risk](revenue_at_risk.png)
