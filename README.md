# 🚲 Bike Sales Analysis & Customer Segmentation Dashboard

## 📌 Project Overview
This project focuses on analyzing customer demographic data to uncover key factors influencing bicycle purchasing decisions. Using **Microsoft Excel**, raw sales data was thoroughly cleaned, structured, and transformed to build dynamic Pivot Tables and an interactive visual Dashboard equipped with multi-criteria Slicers.

The primary objective is to provide data-driven insights into customer buying patterns based on income, age group, daily commute distance, marital status, education level, and geographical region.

---

## 📊 Dashboard Preview

![Bike Sales Dashboard](https://github.com/eyabenkhedher-portfolio/Excel-Bike-Sales-Dashboard/blob/main/excel_dashboard_preview.png)

---

## 🔑 Key Insights & Analytics

* **Income Impact on Purchasing:** Higher-income individuals demonstrate a higher propensity to purchase bicycles. On average, male buyers have a slightly higher income threshold compared to female buyers within the customer dataset.
* **Demographic Segmentation:** Customers were categorized into three distinct age brackets (*Adolescent*, *Middle Age*, and *Old*). The analysis shows that **Middle-Aged customers** represent the core demographic for bike sales.
* **Commute Distance Dynamics:** Daily commute distance heavily influences purchase intent. The highest conversion rates occur among individuals commuting **0–1 miles** and **2–5 miles**, whereas long-distance commuters (10+ miles) show lower interest.
* **Dynamic Filtering:** The integrated Slicers for **Marital Status**, **Education**, and **Region** allow real-time cross-filtering across all dashboard visual components.

---

## 🛠️ Data Pipeline & Workflow

1. **Data Cleaning & Preprocessing:**
   * Handled missing/null values and removed duplicate entries.
   * Standardized text inputs (e.g., Marital Status, Gender fields).
   * Applied conditional logic to bucket customer age ranges into meaningful brackets (`Adolescent`, `Middle Age`, `Old`).
2. **Data Aggregation:**
   * Built customized Excel **Pivot Tables** to calculate average income levels and total sales counts across demographics.
3. **Dashboard Design & Visualization:**
   * Designed a clean, single-page presentation layout.
   * Standardized color schemes and removed unnecessary field chart buttons for optimized visual clarity.
   * Linked interactive Slicers to enable full cross-tabulation filtering.

---

## 📂 Project Structure

* **`bike_buyers`**: Raw dataset containing initial customer demographic records.
* **`working sheet`**: Fully cleaned, standardized, and feature-engineered dataset.
* **`Pivot Table`**: Summary metrics and cross-tabulations powering the visuals.
* **`Dashboard`**: Interactive Excel visual dashboard (contains all pivot charts and slicers).
* **`dashboard.png`**: High-resolution preview image of the final dashboard.

---

## 💻 Tech Stack & Tools

* **Tool:** Microsoft Excel
* **Features Used:** Data Cleaning, Nested IF Statements, Pivot Tables, Pivot Charts, Slicers, Dashboard Design & Layout.
