# Telecom Customer Churn — Interactive Excel Dashboard

An end-to-end **Excel Data Analytics** project analyzing customer churn across **7,043 telecom subscribers**. This workbook cleans raw customer data, builds dynamic helper columns (`IF`, `IFS`, `XLOOKUP`), summarizes churn drivers across 5 Pivot Tables, and presents an interactive 1-page executive dashboard with live slicers.

---

## Dashboard Preview

![Telecom Customer Churn Dashboard](dashboard_preview.png)

---

## Key Metrics (Full Customer Base)

| Metric | Value |
| :--- | :--- |
| **Total Customers** | 7,043 |
| **Churned Customers** | 1,869 |
| **Overall Churn Rate** | 26.5% |
| **Monthly Revenue Lost** | \$139,130.85 (\$139.1K) |

---

## Key Business Takeaways

1. **Month-to-Month Contracts Drive Nearly 87% of Revenue Loss:**  
   Customers on month-to-month contracts churn at **42.7%** (1,655 of 3,875 customers), compared to **11.3%** on one-year contracts and **2.8%** on two-year contracts. Month-to-month cancellations alone account for **\$120,847.10/month**—**86.9%** of total monthly revenue lost.

2. **First-Year Onboarding Is the Biggest Retention Leak:**  
   Nearly half (**47.4%**) of customers in their first **0–12 months** churned (1,037 of 2,186), costing **\$68,954.25/month**—more than double any other tenure group. Churn drops steadily with tenure, falling to **9.5%** for customers staying **49+ months**.

3. **Fiber Optic Users Without Tech Support or Security Churn Heavily:**  
   Fiber optic customers without **Tech Support** churn at **49.4%**, and those missing both **Tech Support** and **Online Security** reach **55.0%** churn (971 of 1,765 customers)—more than double the **26.5%** company average. Bundling support/security add-ons cuts fiber churn dramatically (**14.2%** when both are enabled).

4. **Electronic Check Payers Leave at Nearly 3× the Rate of Auto-Pay Users:**  
   Customers paying via **Electronic check** have a **45.3%** churn rate (**\$84,288.75/month** lost), whereas automatic payment methods—**Credit card (15.2%)** and **Bank transfer (16.7%)**—show much stronger retention.

---

## Project Files

- [Telecom_Churn_Analysis.xlsx](Telecom_Churn_Analysis.xlsx) — Complete Excel workbook (`Dashboard`, `Raw_Data`, `Lookup`, `Cleaned_Data`, `Analysis_Pivots`)
- [Telecom_Churn_Dashboard.pdf](Telecom_Churn_Dashboard.pdf) — 1-page PDF export of the interactive dashboard
- [dashboard_preview.png](dashboard_preview.png) — Screenshot preview of the dashboard

---

## Excel Skills Demonstrated

- **Data Cleaning & Structuring:** Converted raw data into an official Excel Table (`CleanedData`), resolved 11 blank `TotalCharges` entries, formatted currency fields, and standardized `SeniorCitizen` (`0`/`1` → `No`/`Yes`).
- **Dynamic Formulas:** `IF`, `IFS`, and `XLOOKUP` (via the `Lookup` table) for `Churn_Flag`, `Tenure_Group`, `Monthly_Charge_Tier`, and `Contract_Risk`.
- **Pivot Tables & Calculated Fields:** 5 structured Pivot Tables with custom `Churn_Rate` calculated field and `GETPIVOTDATA` KPI linking.
- **Interactive Dashboard Design:** KPI summary cards, 2×2 Pivot Chart grid, and 3 cross-connected Slicers (`Contract`, `Internet Service`, `Senior Citizen`) driving all Pivot Tables and charts simultaneously.
