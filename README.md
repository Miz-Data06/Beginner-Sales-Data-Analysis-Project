#  Sales Data Analysis Project

![Python](https://img.shields.io/badge/Python-3.10%2B-blue)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-150458)
![NumPy](https://img.shields.io/badge/NumPy-Numerical%20Computing-013243)
![Matplotlib](https://img.shields.io/badge/Matplotlib-Visualization-orange)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen)

---

##  Overview

This project performs **exploratory data analysis (EDA)** on a sales dataset to uncover trends, seasonal patterns, and category-level insights.  
The analysis is implemented using Python and key data science libraries.

It includes:
- Data cleaning and preprocessing
- Monthly sales aggregation
- Category-level analysis
- Trend visualization
- Linear trend fitting

---

##  Objectives

- Clean and structure raw sales data
- Analyze sales distribution across categories
- Identify monthly and seasonal trends
- Visualize insights using charts
- Apply trend line analysis to observe growth patterns

---

##  Tech Stack

- Python 
- Pandas 
- NumPy 
- Matplotlib 
- Jupyter Notebook 

---

##  Project Structure

Sales_Project/
│
├── data/ # Raw dataset (CSV files)
├── notebooks/ # Jupyter notebooks
├── images/ # Generated plots
│ └── monthly_sales_trend.png
├── report.docx # Written analysis report
└── README.md



---

##  Key Analysis

###  Data Cleaning
- Standardized column names
- Converted date fields into proper datetime format
- Removed inconsistencies and missing values

---

### Sales by Category
- Grouped sales by product categories
- Visualized using bar charts to compare performance

---

###  Monthly Sales Trend
- Aggregated sales by month
- Sorted months chronologically (January → December)
- Generated time series visualization

---

###  Trend Line Analysis
A linear regression model was fitted to understand overall direction:

- Positive slope → increasing sales trend 
- Negative slope → declining sales trend  

---

## Key Insights

- Sales fluctuate significantly across months, indicating seasonal behavior
- Certain months (e.g., festive periods) show peak performance
- Overall trend line helps evaluate long-term business direction

---

##  Visualization

### Monthly Sales Trend
![Monthly Sales Trend](images/monthly_sales_trend.png)

---

##  How to Run

### 1. Clone repository
```bash
git clone https://github.com/your-username/sales-analysis-project.git

2.install libraries
pip install pandas numpy matplotlib

3. Run notebook
jupyter notebook

 Future Improvements
Add Power BI interactive dashboard
Implement forecasting (ARIMA / Prophet)
Expand dataset for regional analysis
Automate reporting pipeline



Author
Eyram Mami Araba Kumah
Interest: Data Analysis| Statistics
