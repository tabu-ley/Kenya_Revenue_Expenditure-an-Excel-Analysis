# Kenya_Revenue_Expenditure-an-Excel-Analysis

## 📑 Project Overview
This project is a comprehensive data analysis of Kenya's government's revenue and expenditure from 2000 to 2024. The goal was to transform raw public financial data into clear, actionable insights regarding fiscal trends, revenue sources, and spending priorities.
🔗 **Data Source:** Central Bank of Kenya - Government Finance Statistics

---

## ❓ Questions Answered
- What is the county's main source of revenue?  
- What is its biggest expenditure?  
- Are there identifiable trends in revenue collection?  
- Does revenue exceed expenditure?  

---

## 🛠️ Tools & Technologies Used
- **Microsoft Excel**: Primary tool for analysis and visualization  
- **Power Query**: Used for data extraction, transformation, and cleaning (handling null values, merging tables)  
- **PivotTables & PivotCharts**: Essential for aggregating, summarizing, and visualizing the data  
- **Excel Formulas**: For calculated fields and final calculations  

---

## 📂 Repository Structure
```text
├── Data/
│   └── Raw/1142265704_Revenue and Expenditure.csv                     # Original data (CSV format)
│   └── Processed/Cleaned_Revenue_expenditure.xlsx                     # Cleaned and merged data workbook
├── Analysis/
│   └── Analyzed_Revenue&Expenditure.xlsx                              # Main Excel workbook with dashboards
├── Report
│   └── Revenue & Expenditure Analysis of Kenya.pdf                    # Final written report
└── README.md                                                          # This file
```


## 🧹 Data Cleaning & Transformation
The raw data required significant preparation before analysis:
1.  **Handling Null Values:** Nulls in financial columns (e.g., 'Program Grants', 'Other Expenditure') were replaced with `0` to ensure accurate calculations, based on the assumption that they represented no financial activity.
2.  **Data Structuring:** The raw data was split into revenue and expenditure sheets for cleaning before being merged into a single, unified master table for analysis.
3.  **Date Conversion:** A combined date column was created for time-series analysis.
4.  **Data Filtering:** Data from before 2001 and the incomplete 2025 year was excluded for consistency.

## 📈 Key Findings

### 1. Revenue Composition
*   **Income Tax** is the single largest revenue source, contributing **KES 60.7 million (39%)** of total revenue.
*   **Tax Revenue** as a whole (Income Tax, VAT, Excise, Import Duty) accounts for **84%** of all revenue, showing heavy reliance on taxation.

### 2. Expenditure Breakdown
*   The largest expenditure category is a vaguely named **"Other Expenditure"**, accounting for **28%** of total spending. This highlights a significant transparency issue.
*   This is followed by **Wages & Salaries (21%)** and **Development Expenditure (20%)**.

### 3. Fiscal Trends & Seasonality
*   A clear **seasonal pattern** aligned with Kenya's fiscal year (July-June) was identified, with activity peaking in June and dipping in July.
*   Revenue collection saw **significant growth post-2021**, attributed to tax reforms and digital systems (iTax). A slowdown was observed during the COVID-19 pandemic (2019-2022).

### 4. Fiscal Balance
*   The analysis revealed a **persistent budget deficit**, with expenditure consistently exceeding revenue every year.
*   The deficit has been **widening over time**, indicating growing fiscal challenges.

## 📝 How to Navigate the Excel Workbook
The main analysis file (`Kenya_County_Financial_Analysis.xlsx`) contains several sheets:
*   **Data:** The cleaned, master dataset.
*   **Revenue Dashboard:** Visualizations and analysis focused on revenue sources.
*   **Expenditure Dashboard:** Visualizations and analysis focused on spending categories.
*   **Trend Analysis:** Charts showing revenue, expenditure, and fiscal balance trends over time.
*   **Full Report:** A sheet containing the summary and insights.

## ✅ Conclusions & Recommendations
*   **Conclusion:** The county's finances are defined by a heavy reliance on direct taxation, a persistent deficit, and a lack of transparency in a large portion of its spending.
*   **Recommendations:**
    1.  Increase fiscal transparency by providing a detailed breakdown of the "Other Expenditure" category.
    2.  Implement cash flow forecasting to manage the identified seasonality.
    3.  Develop strategies to diversify revenue streams and reduce reliance on income tax.

## 🧾 Assumptions & Limitations
*   Null values in financial data were treated as `0`.
*   The "Month" column in the raw data was determined to represent yearly aggregates for each fiscal year.
*   Data from pre-2001 and 2025 was excluded for a consistent 24-year analysis period (2000-2024).

## 👨‍💻 Author

Daniel Musembi Tabu
🔗 Linkdin: www.linkedin.com/in/daniel-tabu-92516b235
