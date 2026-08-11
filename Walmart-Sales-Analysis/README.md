# 📊 Walmart Sales Analysis — Python

## 📌 Project Overview

This project analyzes Walmart weekly sales data using Python to identify sales trends, store performance patterns, holiday effects, relationships with economic factors, and year-over-year growth.

The analysis follows an end-to-end data analysis workflow including data preparation, exploratory data analysis, visualization, statistical analysis, hypothesis testing, outlier detection, and business interpretation.

---

## 🎯 Business Objectives

The analysis aims to answer:

- Which Walmart stores generate the highest sales?
- How do sales change over time?
- Which months perform best?
- Do holiday weeks differ from non-holiday weeks?
- Which stores perform consistently across years?
- Are sales related to economic factors?
- Are there unusual sales observations?
- How has sales performance changed year over year?

---

## 🛠️ Tools & Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- SciPy
- Jupyter Notebook

---

## 🔍 Analysis Performed

### 1. Data Inspection

- Dataset dimensions
- Data types
- Missing-value analysis
- Duplicate detection
- Initial data exploration

### 2. Data Preparation

- Date conversion
- Year extraction
- Month extraction
- Month-name creation
- Week-number extraction

### 3. Store Performance

- Total sales by store
- Top-performing stores
- Lowest-performing stores
- Store comparison

### 4. Time-Series Analysis

- Monthly sales trends
- Annual sales
- Year-over-year growth

### 5. Holiday Analysis

- Holiday vs non-holiday sales
- Average weekly sales comparison
- Statistical significance testing
- Cohen's d effect size

### 6. Store × Year Analysis

- Store performance across years
- Top stores by year
- Store × Year heatmap

### 7. Correlation Analysis

Relationships between Weekly Sales and:

- Temperature
- Fuel Price
- CPI
- Unemployment

### 8. Outlier Analysis

- Sales distribution
- IQR-based outlier detection
- Examination of unusually high sales weeks

---

## 📊 Visualizations

### Top 10 Stores by Total Sales

![Top 10 Stores](visualizations/top_10_stores.png)

### Monthly Sales Trend

![Monthly Sales Trend](visualizations/monthly_sales_trend.png)

### Holiday vs Non-Holiday Sales

![Holiday Comparison](visualizations/holiday_vs_nonholiday.png)

### Store Performance by Year

![Store Year Heatmap](visualizations/store_year_heatmap.png)

---

## 📈 Statistical Analysis

The project uses:

- Descriptive statistics
- Correlation analysis
- Welch's independent two-sample t-test
- P-value interpretation
- Cohen's d effect size
- Interquartile Range (IQR) outlier detection

Statistical association is interpreted carefully and is not treated as proof of causation.

---

## 💡 Business Insights

## 📊 Key Findings

Based on the analysis:

- Total Walmart sales in the dataset were approximately **$6.74 billion**.
- Average weekly sales were approximately **$1.05 million**.
- **Store 20** was the highest-performing store, generating approximately **$301.40 million** in total sales.
- **Store 33** had the lowest total sales at approximately **$37.16 million**.
- **July** was the strongest month, generating approximately **$650.01 million** in sales.
- Average sales differed by approximately **7.84%** between holiday and non-holiday weeks.
- **2011** recorded the strongest year-over-year sales growth at approximately **6.96%**.

## 💼 Business Recommendations

Based on these findings:

1. Investigate the operational and market factors contributing to Store 20's strong performance.
2. Examine Store 33 to identify opportunities for improving sales performance.
3. Consider July's stronger sales pattern when planning inventory and staffing.
4. Analyze holiday-period demand when planning promotions and inventory.
5. Continue monitoring year-over-year growth to evaluate long-term sales performance.

---

## 📁 Repository Structure

```text
Walmart-Sales-Analysis/
│
├── data/
│   └── Walmart.csv
│
├── notebooks/
│   └── Walmart_Sales_Analysis.ipynb
│
├── visualizations/
│
├── README.md
│
└── requirements.txt
```

## 👤 Author

**Murugavel Thenpair Gnanasekaran**

Data Analyst | Python | SQL | Power BI | Machine Learning

- LinkedIn: https://www.linkedin.com/in/murugavel-thenpair-gnanasekaran
- GitHub: https://github.com/murugavel-tg
