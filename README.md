# 🏠 Dubai Real Estate Intelligence Dashboard

## 📌 Overview
This project presents a business-focused Power BI dashboard built to analyze 50,000 residential property listings in Dubai. The objective is to uncover pricing patterns, geographic distribution, and market segmentation insights.

---

## 🎯 Business Objective
The dashboard helps answer key questions:

- How does pricing vary across neighborhoods?
- What is the geographic distribution of listings?
- How is the market segmented by price category?
- How does property age impact pricing?
- What is the inventory composition by bedroom count?

---

## 📊 Dataset Description
The dataset includes:

- Property Price (AED)
- Square Footage
- Bedrooms
- Neighborhood Category (Urban / Suburban / Rural)
- Listing Category (High-End / Mid-Range / Budget)
- Year Built

---

## 🧮 Data Modeling & DAX
Created calculated measures and grouped Year Built into decades:

Decade = INT([YearBuilt] / 10) * 10

Grouping by decade reduces noise and improves long-term trend analysis.

---

## 📈 Key Insights
- Balanced pricing across neighborhoods
- Diversified market segmentation
- Moderate long-term price fluctuations
- Strong presence of mid-sized residential units

---

## 📊 Dashboard Preview
![Dashboard Screenshot](Images/dashboard_screenshot.png.png)

---

## 🛠 Tools Used
- Microsoft Power BI
- DAX
- Data Modeling
- Interactive Visualization Design

---

## 🚀 Business Value
This dashboard enables investors and stakeholders to make informed real estate decisions using structured data insights.
