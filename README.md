# Cafe Sales Transaction Analysis (EDA)

## 📌 Overview
This project performs an Exploratory Data Analysis (EDA) on cafe sales transaction data to understand product performance, customer purchasing behavior, payment method usage, pricing patterns, and revenue trends.

The analysis focuses on data cleaning, validation, and insight generation using Python.

---

## 🧾 Dataset Summary
- Records: ~10,000 transactions
- Key columns:
  - Transaction ID
  - Item
  - Quantity
  - Price Per Unit
  - Total Spent
  - Payment Method
  - Location
  - Transaction Date

---

## 🧹 Data Cleaning & Preparation
- Converted numeric and date columns to appropriate data types
- Handled missing numeric values using business logic inference
- Explicitly labeled missing categorical values
- Retained missing dates to avoid creating artificial timelines
- Removed records where financial values could not be inferred
- Validated data consistency and removed duplicates

---

## 📊 Exploratory Data Analysis
The EDA covers:
- Top and bottom selling items (by quantity and revenue)
- Payment method distribution
- Order quantity and order value distribution
- Pricing consistency across quantities
- Monthly revenue trends

---

## 🔍 Key Insights
- A small number of items contribute disproportionately to total sales volume and revenue
- Payment methods are evenly distributed across digital, card, and cash, with a significant proportion labeled as unknown
- Most transactions involve small basket sizes (1–5 items)
- No evidence of bulk discounting; unit prices remain consistent across quantities
- Monthly revenue remains stable with minor fluctuations and no strong seasonal trend

---

## 🛠️ Tools & Libraries
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn

---

## 📄 Files in this Repository
- `Cafe_Sales_Transaction_Analysis.ipynb` – Full analysis notebook
- `Cafe_Sales_Transaction_Analysis.pdf` – Exported report version

---

## 🚀 Next Steps
- Build an interactive dashboard (Power BI / Tableau)
- Perform customer segmentation
- Forecast sales trends
