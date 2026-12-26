# E-commerce Sales & Profit Analysis (2014–2017)

## Project Overview
This project analyses retail sales data to identify business trends, evaluate profitability, and understand customer and regional performance.

The project uses Python for data cleaning, MySQL for SQL-based analysis, and Power BI for interactive data visualisation.

The objective is to transform raw sales data into meaningful business insights that can help organisations make data-driven decisions.

## Business Objectives
- Analyse overall sales, profit, and order performance.
- Identify top-performing product categories.
- Compare sales and profitability across regions.
- Understand customer segment contributions.
- Identify top-selling products.
- Analyse monthly sales trends.
- Develop an interactive business dashboard.

## Dataset
**Dataset:** Sample Superstore

**Period:** 2014–2017

**Records:** 9,994

**Columns:** 22

The dataset contains information about:
- Orders and order dates
- Customers and customer segments
- Product categories and sub-categories
- Sales, quantity, discount, and profit
- Regional and geographical information
- Shipping details

## Tools & Technologies
| Tool | Purpose |
|---|---|
| Python | Data analysis and cleaning |
| Pandas | Data manipulation and preparation |
| NumPy | Numerical calculations |
| Jupyter Notebook | Python development |
| MySQL | Data storage and SQL analysis |
| SQL | Business queries and aggregations |
| Power BI Desktop | Interactive dashboard |
| Git & GitHub | Project version control and portfolio |

## Project Workflow

### 1. Data Loading and Exploration
- Loaded the Superstore dataset into Python.
- Inspected dataset structure, data types, and column names.
- Reviewed summary statistics and data quality.

### 2. Data Cleaning using Python
- Standardised column names.
- Converted order and shipping dates into datetime format.
- Checked missing values and duplicate records.
- Validated numerical fields.
- Created a profit margin column.
- Exported the cleaned dataset for further analysis.

### 3. SQL Analysis using MySQL
- Created a MySQL database and imported the cleaned dataset.
- Performed sales and profit aggregations.
- Analysed performance by category and region.
- Examined customer and product performance.
- Used SQL queries to answer business questions.

### 4. Power BI Dashboard
Developed an interactive dashboard containing:

- Total Sales KPI
- Total Profit KPI
- Total Orders KPI
- Sales by Category
- Profit by Category
- Sales by Region
- Sales by Customer Segment
- Monthly Sales Trend
- Top 10 Products by Sales

Interactive slicers:
- Year
- Region
- Category

## Key Business Insights
- Total sales were approximately 2.30 million.
- Total profit was approximately 286.40 thousand.
- The dataset contained approximately 5,009 unique orders.
- Technology was the highest-selling category, with approximately 840K in sales.
- The West region generated the highest regional sales, at approximately 730K.
- Consumer customers contributed approximately 50.56% of total sales.
- The South region had the lowest sales among the four regions.
- Furniture showed substantially lower profit than Technology and Office Supplies.

## Business Recommendations
- Review Furniture pricing, discount levels, and cost structure to improve profitability.
- Explore opportunities to increase sales in lower-performing regions.
- Develop customer retention strategies for the Consumer segment.
- Analyse discount patterns to identify potential impacts on profit.
- Monitor monthly sales performance to support business planning.

## Project Structure

```text
E-commerce Sales Analysis/
│
├── Dataset/
│   ├── Original_Superstore.csv
│   └── cleaned_superstore.csv
│
├── Python/
│   └── Ecommerce_Data_Cleaning.ipynb
│
├── SQL/
│   └── Ecommerce_Sales_Analysis.sql
│
├── PowerBI/
│   └── Ecommerce_Sales_Analysis.pbix
│
├── Project_Insights.docx
│
└── README.md
```
## Power BI Dashboard

![E-commerce Sales Dashboard](dashboard.png)

## Conclusion
This project demonstrates a complete data analytics workflow, from data cleaning and SQL analysis to interactive business reporting.

It strengthened practical skills in Python, Pandas, MySQL, SQL, Power BI, and business analysis while showing how data can be used to identify trends, evaluate performance, and support better business decisions.

## Skills Demonstrated
- Data Cleaning and Preprocessing
- Exploratory Data Analysis
- SQL Querying and Aggregation
- Business Intelligence
- Dashboard Development
- Data Visualisation
- Business Insight Generation

## Author
Aspiring Data Analyst | Python | SQL | Power BI
