# Finance Analytics with Python
### Retail Banking & Transaction Analysis

## Project Overview

Finance Analytics with Python is a data analytics project focused on analysing retail banking transactions, customer activity, account information, payment channels, and regional transaction patterns.

The project uses Python libraries to clean, process, transform, analyse, and visualize banking transaction data. It demonstrates how raw financial datasets can be converted into meaningful insights using data analysis techniques and visualizations.

## Objectives

- Analyse retail banking transaction data.
- Understand customer transaction behaviour.
- Identify trends in debit and credit transactions.
- Analyse payment channel performance.
- Compare transaction activity across account types.
- Study regional and monthly transaction patterns.
- Perform data cleaning and preprocessing.
- Generate meaningful insights through data visualization.

## Technologies & Libraries Used

| Technology | Purpose |
|---|---|
| Python | Programming language |
| Pandas | Data manipulation and analysis |
| NumPy | Numerical operations |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| Jupyter Notebook | Development environment |
| Excel | Dataset storage and management |

## Project Structure

```text
Finance-Analytics-with-Python/
│
├── Python_Project_.ipynb
├── README.md
└── Dataset/
    └── Banking_Transactions.xlsx
```

*Note: Update the dataset filename and folder structure according to the files uploaded in your repository.*

## Project Workflow

### 1. Data Loading and Inspection
- Imported Excel datasets using Pandas.
- Loaded transaction, customer, account, and branch information.
- Inspected dataset dimensions, columns, and data types.

### 2. Data Integration
- Combined two transaction datasets (H1 and H2).
- Used Pandas concatenation.
- Validated transaction records after combining datasets.

### 3. Data Cleaning
- Identified missing values and duplicate records.
- Handled invalid dates and incorrect data types.
- Standardized categorical values.
- Processed negative and non-numeric transaction amounts.

### 4. NumPy Operations
- Performed array operations.
- Applied indexing and slicing.
- Used vectorized calculations.
- Calculated hypothetical processing fees.

### 5. Data Transformation
- Created additional analytical columns.
- Extracted monthly information from transaction dates.
- Prepared datasets for further analysis.
- Combined relevant banking information for analysis.

### 6. Exploratory Data Analysis (EDA)
- Analysed debit and credit transactions.
- Examined payment channel usage.
- Studied merchant category performance.
- Compared account types and regional activity.
- Identified monthly transaction trends.

### 7. GroupBy and Pivot Tables
- Aggregated transaction counts and values.
- Compared payment channels.
- Analysed account-wise transaction activity.
- Examined monthly transaction patterns.

### 8. Data Visualization
Created visualizations using Matplotlib and Seaborn:

- Bar Charts
- Line Charts
- Pie Charts
- Count Plots
- Stacked Bar Charts
- Horizontal Bar Charts

## Key Insights

The analysis identified the following patterns in the dataset:

- UPI was the most frequently used payment channel, with 6,128 transactions.
- Debit transactions were significantly higher than credit transactions.
- Grocery was the most frequently recorded merchant category.
- Savings accounts recorded the highest transaction volume, with 9,979 transactions.
- The West region recorded the highest transaction count.
- July recorded the highest monthly transaction volume.
- UPI recorded the highest transaction value among payment channels, approximately INR 49.21 million.
- Transfer recorded the highest individual merchant category transaction value.

## How to Run the Project

1. Clone this repository:

```bash
git clone YOUR_REPOSITORY_URL
```

2. Navigate to the project folder:

```bash
cd Finance-Analytics-with-Python
```

3. Install the required libraries:

```bash
pip install pandas numpy matplotlib seaborn openpyxl jupyter
```

4. Launch Jupyter Notebook:

```bash
jupyter notebook
```

5. Open `Python_Project_.ipynb` and run the notebook cells sequentially.

## Skills Demonstrated

- Python Programming
- Data Analysis
- Data Cleaning
- Data Preprocessing
- Data Manipulation
- Exploratory Data Analysis (EDA)
- Data Visualization
- Statistical Analysis
- Pandas and NumPy
- Business Insights Generation

## Project Information

**Project Name:** Finance Analytics with Python

**Domain:** Finance / Banking Analytics

**Project Type:** Data Analytics

**Environment:** Jupyter Notebook

**Dataset:** Retail Banking Transaction Data (Synthetic)

---

⭐ If you find this project useful, consider giving this repository a star!
