# 📦 Brazilian E-Commerce Logistics Analysis (Olist)

![Python](https://img.shields.io/badge/Python-3.10+-blue?style=for-the-badge&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-150458?style=for-the-badge&logo=pandas&logoColor=white)
![Status](https://img.shields.io/badge/Status-Completed-success?style=for-the-badge)

## 📋 Project Overview
This project analyzes a real-world dataset from **Olist Store** (Brazilian E-commerce) containing **100k+ orders** from 2016 to 2018. 

The main goal was to investigate **Logistics Performance** and identify the root causes of shipping delays, which directly impact Customer Experience (CX) and Support Ticket volume.

## 🎯 Business Problem
Late deliveries are a primary driver of customer complaints. To optimize the operation, we needed to answer:
1. **Geographical Analysis:** Which states suffer the most from logistics bottlenecks?
2. **Product Analysis:** Which product categories have the highest risk of missing the SLA (Service Level Agreement)?

## 🛠️ Tech Stack & Methodology
* **Python:** Data cleaning and manipulation.
* **Pandas:** * ETL (Extract, Transform, Load) of 4 different CSV files.
    * **Feature Engineering:** Created new metrics like `days_delayed` to measure SLA breach.
    * **Data Merging:** Joined `Orders`, `Customers`, `Order_Items`, and `Products` tables to create a unified view.
* **Seaborn/Matplotlib:** Data visualization for insights.

## 📊 Key Insights
### 1. The "Hidden" Logistics Problem (Geography)
While São Paulo (SP) has the highest absolute number of delays due to volume, the relative data shows a different story.
* **Finding:** The state of **Alagoas (AL)** has the highest percentage of delayed orders relative to total sales.
* **Action:** Logistics partners operating in the Northeast region need to be audited or renegotiated.

### 2. The "Fragile" Category (Products)
By analyzing product categories, we discovered a specific sector struggling with deadlines.
* **Finding:** The **'Audio'** category presented the highest delay rate (>11%).
* **Hypothesis:** High-value/fragile equipment or potential dropshipping stock issues from specific vendors.

## 🚀 Conclusion
This analysis proves that looking at absolute numbers can be misleading. By calculating relative rates (%), we identified that the operation's critical bottlenecks are regional (AL) and categorical (Audio). Addressing these two specific areas could significantly reduce the overall "Mean Time to Resolution" (MTTR) for support tickets related to shipping.

---
*Project developed by [Deivid Gabriel](https://www.linkedin.com/in/deividggomes/) as part of a Data Analytics Portfolio.*
