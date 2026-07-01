# Customer Behavior Analysis on the Brazilian Olist E-Commerce Dataset

## Project Information

**Student Name:** Mahmut Akdeniz

**Student ID:** 1306230021

---

## Project Objective

The objective of this project is to analyze customer purchasing behavior using the Brazilian Olist E-Commerce dataset. The project includes data integration, data cleaning, exploratory data analysis (EDA), feature engineering, and customer segmentation using the K-Means clustering algorithm.

---

## Dataset Information

**Dataset Name:** Brazilian E-Commerce Public Dataset by Olist

**Source:** https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce

**License:** CC BY-NC-SA 4.0

---

## Technologies and Libraries

This project was developed using Python and the following libraries:

- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook
- OpenPyXL

---

## Project Structure

```
Online-Retail-Customer-Analysis/

├── data/
│   ├── olist_orders_dataset.csv
│   ├── olist_customers_dataset.csv
│   ├── olist_order_items_dataset.csv
│   ├── olist_order_payments_dataset.csv
│   └── olist_products_dataset.csv
│
├── notebook/
│   └── olist_customer_analysis.ipynb
│
├── report/
│   └── Report.pdf
│
├── prompts/
│   └── prompt_log.md
│
├── README.md
└── requirements.txt
```

---

## Project Workflow

The project consists of the following steps:

1. Load the datasets.
2. Merge the datasets into a single dataframe.
3. Clean and preprocess the data.
4. Perform feature engineering.
5. Conduct Exploratory Data Analysis (EDA).
6. Build a K-Means clustering model.
7. Interpret and summarize the results.

---

## How to Run

1. Clone or download this repository.
2. Install the required Python libraries:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn jupyter openpyxl
```

3. Open the notebook:

```
notebook/olist_customer_analysis.ipynb
```

4. Run all notebook cells in order.

---

## Research Questions

1. Which states have the highest number of customer orders?
2. How do customer orders change over time?
3. Which payment methods are used most frequently?
4. Can customers be segmented based on their purchasing behavior?

---

## Machine Learning Model

- K-Means Clustering

---

## Main Findings

- São Paulo (SP) has the highest number of customer orders.
- Customer orders vary over time, indicating seasonal purchasing behavior.
- Credit cards are the most frequently used payment method.
- K-Means clustering identified three customer segments:
  - Low-value customers
  - Loyal customers
  - High-value customers

---

## Repository Contents

This repository includes:

- Jupyter Notebook (.ipynb)
- Project Report (PDF)
- Prompt Log
- README
- Dataset files

---

## Author

**Mahmut Akdeniz**

**Student ID:** 1306230021