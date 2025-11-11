# 💳 Credit Card Fraud Detection Dashboard using Power BI

A comprehensive data visualization project focused on identifying and analyzing fraudulent credit card transactions to **minimize financial losses** and **enhance security measures**.

---

## 💡 Project Overview

The rising volume of digital transactions necessitates robust fraud detection mechanisms. This project tackles this challenge by developing an interactive and dynamic dashboard in **Power BI**.

The goal was to transform raw transaction data (which typically includes attributes like transaction amount, location, time, and card type) into **actionable insights** that stakeholders (e.g., Risk Analysts, Finance Managers) can use to:

* **Monitor** the fraud rate and trends in real-time.
* **Identify** high-risk geographical areas or card types.
* **Uncover** temporal patterns (e.g., time of day/week) for fraudulent activity.

---

## ✨ Key Features and Visualizations

The Power BI dashboard is structured around several pages and Key Performance Indicators (KPIs) to provide a 360-degree view of the fraud landscape:

### **Core Metrics**
* **Fraud Rate Tracking:** A primary KPI showing the overall **Fraud Rate (%)** and the **Total Number of Fraudulent Transactions** vs. Total Transactions.

### **Detailed Analysis**
* **Temporal Analysis:**
    * **Fraud Trend:** Line charts visualizing the count and amount of fraud over time (Daily, Weekly, Monthly).
    * **Time of Day/Week Analysis:** Bar charts highlighting which hours of the day or days of the week exhibit the highest fraud frequency.
* **Geographical Analysis:** A **Map Visualization** showing fraud density and amounts by region, state, or city.
* **Transaction Attributes Breakdown:**
    * **Card Type:** Analysis of fraud distribution across different card types (e.g., Visa, Mastercard).
    * **Transaction Amount Buckets:** Identification of common fraudulent transaction value ranges.
* **Dynamic Slicers:** The dashboard features interactive slicers and filters (e.g., Date Range, Card Type, Location) to drill down into specific subsets of data.

---

## 🛠️ Technology Stack

| Tool/Language | Purpose |
| :--- | :--- |
| **Power BI Desktop** | Primary tool for data modeling, visualization, and dashboard creation. |
| **DAX (Data Analysis Expressions)** | Used for creating calculated columns and measures (e.g., Fraud Rate, Total Loss) to enhance data insights. |
| **Power Query (M Language)** | Used for data cleaning, transformation, and shaping (e.g., handling missing values, converting data types, creating date tables). |
| **Excel/CSV** | Source data for the project (simulated credit card transaction data). |

---

## 📚 Project Learnings and Takeaways

This project was a valuable exercise in applying business intelligence principles to a real-world problem:

* **Data Modeling:** Successfully established relationships and optimized the star schema between the fact table (Transactions) and dimension tables (Date, Card Details).
* **Advanced DAX:** Learned to write complex DAX measures like conditional cumulative totals and time intelligence functions for accurate trend analysis.
* **User-Centric Design:** Focused on creating a visually clean and intuitive layout that allows business users to quickly draw conclusions without being overwhelmed by data.
* **Data Storytelling:** The dashboard was designed to tell a clear story: **Where** and **When** is the fraud occurring, and **How Much** is being lost.

---
