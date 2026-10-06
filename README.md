# 📊 India CPI Inflation Analysis (2013–2023)

## 📌 Project Overview

This project is an end-to-end data analysis of India's Consumer Price Index (CPI) using monthly data from 2013 to 2023. The objective is to understand inflation trends, identify key drivers, and analyze how CPI categories relate to external factors such as crude oil prices.

---

## 📂 Dataset

- **Source:** [Ministry of Statistics and Programme Implementation (MOSPI), Government of India](https://drive.google.com/file/d/1sMpE--eLcA5s0C1V8liLEaqNgUW0AVSe/view)
- **Time Period:** 2013 – 2023
- **Frequency:** Monthly

### **Sectors Covered:**
- Rural
- Urban
- Rural + Urban (Combined)

### **Key Categories:**
- Food and Beverages (including Spices)
- Housing
- Fuel and Light
- Health
- Household Goods and Services
- Transport and Communication
- Education
- Miscellaneous
- General Index

👉 **Dataset Link:**  
<https://drive.google.com/file/d/1sMpE--eLcA5s0C1V8liLEaqNgUW0AVSe/view>
> ⚠️ Note: CPI values are index numbers (not actual prices), so analysis is based on percentage change.

---

## ❓ Problem Statements

This case study addresses the following key questions:

1. **Category Contribution**  
Identify which CPI categories contribute the most to overall inflation growth.

2. **Inflation Trends (YoY)**  
Analyze year-on-year inflation trends and identify peak inflation periods.

3. **Food Inflation Analysis**  
Study monthly trends in food prices and identify key drivers.

4. **Oil Price Correlation**  
Analyze how global crude oil price fluctuations (2021–2023) relate to CPI categories like Fuel & Light and Transport using correlation analysis.

---

## 🛠️ Tools & Techniques Used

- Microsoft Excel
- Data Cleaning & Preprocessing
- Missing Value Handling — the dataset had a real gap in **April–May 2020**, handled using **Forward Fill**
- Month-on-Month (MoM) & Year-on-Year (YoY) Calculations
- Pivot Tables
- Data Visualization (Line Charts, Bar Charts)
- Correlation Analysis (`=CORREL()`)

---

## 📈 Key Insights

- **Spices** is the largest contributor to CPI inflation, with growth of roughly **112%** over the period — well ahead of any other category.
- 2019 recorded the highest inflation post-2017 due to food price shocks.
- **Fuel & Light and Transport show a near-zero correlation (~0.04) with global crude oil prices** — contrary to the common assumption that these categories move closely with oil, the CPI data shows almost no linear relationship, likely due to domestic taxation and subsidy structures decoupling retail fuel prices from global crude.
- Categories like Education and Clothing show weak or no correlation with oil prices, consistent with the overall pattern.

---

## 🔗 Project File

👉 [View Full Excel Analysis](https://docs.google.com/spreadsheets/d/1ndhEmnuRTnACrAtosVmtg6i7398R_epp/edit?usp=sharing&ouid=102824183235186433803&rtpof=true&sd=true)

---

## 🚀 Conclusion

This project demonstrates how time-series economic data can be analyzed using Excel to uncover meaningful insights — including counterintuitive ones, like the weak link between fuel CPI and global crude oil prices. It highlights the importance of testing assumptions against the data rather than taking them for granted.

## 👤 Author

**Kavyansh Vashishtha**  
Aspiring Data Analyst  
GitHub: *(<https://github.com/kavyanshvashishtha>)*  
LinkedIn: *(<https://www.linkedin.com/in/kavyansh-vashishtha-30a02a40a/>)*
