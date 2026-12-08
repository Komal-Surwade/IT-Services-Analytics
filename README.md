# IT Services Business Analytics — Executive Dashboard (Tableau)

## 🔗 Live Interactive Dashboard
👉 **[View Interactive Dashboard on Tableau Public](PASTE_YOUR_TABLEAU_PUBLIC_LINK_HERE)**

![IT Services Executive Dashboard](IT_Services_Executive_Dashboard.png)

---

## 📌 Project Overview
An end-to-end **Executive Business Analytics Dashboard** built in **Tableau Public** analyzing **7,000+ records** across five relational business tables (`Client_Revenue`, `Projects`, `Support_Tickets`, `Employees`, and `Performance`). Designed to give leadership a unified view of revenue realization, client retention, project portfolio health, support SLA efficiency, and workforce performance.

---

## 📊 Key Executive KPIs
* **Total Client Revenue:** ₹2,97,727.14 Lakhs
* **Total Project Budget:** ₹1,00,364.40 Lakhs
* **Client Renewal Rate:** 33.00%
* **Total Support Tickets:** 2,500
* **Average Resolution Time:** 15.40 Days
* **Average CSAT Score:** 2.99 / 5.0

---

## 🛠️ Technical Highlights & Architecture
* **Relational Data Modeling:** Connected 5 normalized CSV tables via logical relationships (`Client Name` and `Employee ID`) without row duplication.
* **Data Cleaning & Standardization:** Engineered calculated fields using `TRIM(UPPER(...))` to resolve case and whitespace inconsistencies across client names, renewal statuses, project statuses, and ticket priorities.
* **Visualizations & Interactivity:**
  * Regional Revenue & Renewal Breakdown (Stacked Bar)
  * Top 10 Clients by Total Revenue (Dynamic Top-N Filtered Horizontal Bar)
  * Project Budget Allocation by Status (Dual-Axis Donut Chart)
  * Support Tickets vs. Avg Resolution Days by Priority (Dual-Axis Combo Chart)
  * Monthly Employee Performance Rating & Attendance Trend (Continuous Time-Series Dual-Line Chart)
  * Global Multi-Sheet Slicers (`Region`, `Ticket Priority`, `Project Status`) and Cross-Filtering Actions.
