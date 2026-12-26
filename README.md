# Retail Sales and Customer Behavior Analysis Using Python

## 📌 Project Overview

This is an individual Python project developed as part of my Data Analytics course at Codegnan.

The main purpose of this project is to analyze retail sales data and understand product sales, customer spending, and monthly sales performance.

Python is used to clean the data, perform analysis, and create graphs.

## 🎯 Project Objectives

- Analyze overall retail sales.
- Find the top 10 products based on revenue.
- Understand monthly sales trends.
- Identify high, medium, and low spending customers.
- Analyze sales based on countries.
- Generate reports and graphs.

## 📂 Dataset

**Dataset Name:** Online Retail Dataset

**Source:** UCI Machine Learning Repository

The dataset contains information such as:
- Invoice Number
- Product Code
- Product Description
- Quantity
- Invoice Date
- Unit Price
- Customer ID
- Country

## 🛠️ Technologies Used

- Python
- Pandas
- Matplotlib
- OS Module
- Excel Dataset

## ⚙️ Project Workflow

1. Load the retail dataset from an Excel file.
2. Check missing values and duplicate records.
3. Clean the data by removing invalid records and cancelled orders.
4. Calculate sales using the formula:

   **Sales = Quantity × Unit Price**

5. Perform sales and customer analysis.
6. Generate graphs and CSV reports.
7. Save all results in the output folder.

## 📊 Analysis Performed

1. **Overall Sales Analysis:** Calculates total revenue, quantity, invoices, and customers.
2. **Top 10 Products Analysis:** Finds the products generating the highest revenue.
3. **Monthly Sales Analysis:** Shows changes in sales month by month.
4. **Customer Analysis:** Groups customers based on their spending.
5. **Country-wise Sales Analysis:** Identifies countries generating more revenue.

## 📈 Project Outputs

The project generates the following outputs:

- Top 10 Products Graph
- Monthly Sales Trend Graph
- Customer Spending Graph
- Country-wise Revenue Graph
- CSV Reports
- Cleaned Dataset

All generated files are saved in the `outputs` folder.

## 📁 Project Structure

```text
Retail-Sales-Analysis/
│
├── Retail_Sales_Project.py
├── Online_Retail.xlsx
│
└── outputs/
    ├── top_products_by_revenue.png
    ├── monthly_sales_trend.png
    ├── customer_tiers.png
    ├── country_revenue.png
    ├── CSV Reports
    └── Cleaned Dataset
```

## ▶️ How to Run the Project

1. Download or clone this repository.
2. Keep the Python file and dataset in the same folder.
3. Install the required libraries:

   ```bash
   pip install pandas matplotlib openpyxl
   ```

4. Run the Python file:

   ```bash
   python Retail_Sales_Project.py
   ```

5. Check the `outputs` folder for generated reports and graphs.

## 🚀 Future Improvements

- Perform more detailed customer analysis.
- Add more sales comparisons.
- Generate additional graphs.
- Analyze customer purchasing patterns in more detail.

## 🎓 Learning Outcomes

Through this project, I learned how to:

- Work with real-world datasets.
- Clean and organize data using Python.
- Perform basic data analysis.
- Create graphs using Matplotlib.
- Use Python functions and OOP concepts.
- Generate reports automatically.

## 👨‍💻 Project Details

**Project Type:** Individual Project

**Course:** Data Analytics

**Training Institute:** Codegnan

**Programming Language:** Python

---

## 🙏 Acknowledgement

I would like to thank my mentors and Codegnan for providing me with the opportunity to work on this project and improve my practical knowledge of Python and Data Analytics.

**Thank You!**
