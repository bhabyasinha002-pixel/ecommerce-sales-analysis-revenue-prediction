# E-Commerce Sales Analysis and Revenue Prediction

## 📌 Project Overview

This project is a Week 2 Data Science internship project focused on analyzing e-commerce sales data and predicting revenue using Machine Learning.

The project is divided into three main tasks:

1. Data Cleaning
2. Exploratory Data Analysis (EDA)
3. Revenue Prediction

## 📊 Dataset

The dataset contains **5,000 e-commerce sales records** with information such as:

- Order details
- Customer information
- Product category
- Region
- Quantity
- Unit price
- Discount
- Payment method
- Delivery days
- Customer rating
- Revenue

The main target variable for the prediction task is **Revenue**.

## 🧹 Task 1 — Data Cleaning

In this task, the dataset was checked and prepared for analysis.

The following steps were performed:

- Checked dataset shape and structure
- Checked data types
- Checked missing values
- Checked duplicate records
- Standardized column names
- Checked revenue outliers
- Applied one-hot encoding to categorical data
- Saved the cleaned dataset as `cleaned_ecommerce_sales.csv`

The dataset contained no missing values and no duplicate rows.

## 📈 Task 2 — Exploratory Data Analysis

EDA was performed to understand the patterns and relationships in the data.

The analysis included:

- Revenue distribution
- Revenue by product category
- Correlation analysis
- Monthly revenue trends
- Basic statistical analysis

### Key Findings

- Electronics generated the highest total revenue.
- Revenue showed a wide distribution.
- Unit price had the strongest numerical relationship with revenue.
- Revenue varied across different months.

## 🤖 Task 3 — Revenue Prediction

Machine Learning models were used to predict revenue.

### Features Used

- Unit Price
- Quantity
- Discount

### Target Variable

- Revenue

### Models Used

1. Linear Regression
2. Random Forest Regressor

The dataset was divided into training and testing sets before model evaluation.

## 📊 Model Results

| Model | MAE | RMSE | R² |
|---|---:|---:|---:|
| Linear Regression | 219.51 | 296.09 | 0.8699 |
| Random Forest | 14.60 | 22.89 | 0.9992 |

Random Forest performed better than Linear Regression on the test dataset, with lower prediction errors and a higher R² score.

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook
- GitHub

## 📁 Project Structure

```text
ecommerce-sales-analysis-revenue-prediction/
│
├── Week_2_task_1.ipynb
├── week_2_task2.ipynb
├── week_2_task_3.ipynb
│
├── ecommerce_sales_analytics_5000.csv
├── cleaned_ecommerce_sales.csv
│
├── Week_2_Data_Science_Project_Report.pdf
│
└── README.md
```

## ▶️ How to Run the Project

1. Download or clone this repository.
2. Open the required Jupyter Notebook.
3. Make sure the CSV dataset is in the same folder as the notebook.
4. Install the required Python libraries if necessary.
5. Run the notebook cells in order.

## 📌 Conclusion

This project demonstrates the complete basic Data Science workflow, starting from data cleaning and exploratory analysis and ending with machine learning-based revenue prediction.

The project helped in understanding how e-commerce data can be analyzed to identify useful patterns and how machine learning can be used for revenue prediction.

## 👩‍💻 Author

**Bhabya Sinha**

MCA — Data Science
