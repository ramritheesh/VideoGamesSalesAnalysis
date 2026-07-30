# 🎮 Video Games Sales Data Analysis

## 📌 Project Overview

This project analyzes video game sales data using Python to identify sales patterns and trends across different countries, regions, platforms, genres, and years.

The project focuses on **data cleaning, preprocessing, exploratory data analysis (EDA), and data visualization** using popular Python data analysis libraries.

---

## 🎯 Objectives

- Clean and preprocess raw video game sales data
- Handle missing and duplicate values
- Standardize categorical data
- Detect and handle sales outliers
- Analyze national and global video game sales
- Compare sales across countries and regions
- Visualize sales patterns using different types of charts

---

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

---

## 📂 Project Structure

```text
VideoGamesProject/
│
├── VideoGamesProject.ipynb
├── VideoGamesSales.csv
└── README.md
```

---

## 🧹 Data Cleaning and Preprocessing

The dataset is cleaned before performing the analysis.

### 1. Removing Duplicate Records

```python
df = df.drop_duplicates()
```

Duplicate rows are removed to prevent repeated records from affecting the analysis.

### 2. Handling Missing Values

Missing region values are filled with an appropriate value.

```python
df['Region'] = df['Region'].fillna('North')
```

Missing National Sales values are handled using the average sales value.

### 3. Converting Sales Data

Currency symbols are removed and sales values are converted into numeric format.

```python
df['NA_Sales'] = df['NA_Sales'].replace('[$]', '', regex=True)
df['NA_Sales'] = pd.to_numeric(df['NA_Sales'], errors='coerce')
```

### 4. Standardizing Country Names

Country names are standardized for consistency.

```python
df['Country'] = df['Country'].replace({'USA': 'United States'})
df['Country'] = df['Country'].str.title()
```

### 5. Renaming Columns

Columns are renamed to make them easier to understand.

Examples:

- `NA_Sales` → `National Sales`
- `Global_Sales` → `Global Sales`
- `NA_Profit` → `National Profit`
- `Global_Profit` → `Global Profit`

### 6. Handling Outliers

Extreme National Sales values are capped using the **95th percentile**.

```python
sales_cap = df['National Sales'].quantile(0.95)

df['National Sales'] = np.where(
    df['National Sales'] > sales_cap,
    sales_cap,
    df['National Sales']
)
```

This reduces the effect of unusually large sales values on the analysis.

---

## 📊 Exploratory Data Analysis & Visualizations

### 📊 National Sales by Region and Country

A bar chart is used to compare total National Sales across different regions and countries.

This helps identify regions and countries contributing the most to video game sales.

---

### 📦 National Sales by Country and Genre

A box plot is used to understand the distribution of National Sales across countries while comparing different video game genres.

It also helps identify the spread and central tendency of sales.

---

### 🥧 National vs Global Sales by Country

Pie charts are used to visualize each country's contribution to:

- National Sales
- Global Sales

This provides an easy comparison of the geographical distribution of video game sales.

---

### 📈 National and Global Sales Over Time

A line chart is used to analyze changes in National and Global Sales across different years.

This helps identify historical sales trends and changes in the video game market.

---

## 📚 Libraries

```python
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
import seaborn as sns
```

---

## 🚀 How to Run the Project

### 1. Clone the repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

### 2. Install the required libraries

```bash
pip install pandas numpy matplotlib seaborn jupyter
```

### 3. Open Jupyter Notebook

```bash
jupyter notebook
```

### 4. Open

```text
VideoGamesProject.ipynb
```

Run the notebook cells sequentially to perform the analysis.

---

## 📈 Key Skills Demonstrated

- Data Cleaning
- Data Preprocessing
- Exploratory Data Analysis (EDA)
- Missing Value Handling
- Outlier Handling
- Data Aggregation
- Data Visualization
- Pandas Data Manipulation
- NumPy
- Matplotlib
- Seaborn

---

## 🔮 Future Improvements

The project can be extended by:

- Analyzing the best-selling video game genres
- Finding the most successful publishers
- Comparing sales across gaming platforms
- Creating correlation analysis between sales and profit
- Building an interactive Power BI or Tableau dashboard
- Developing a machine learning model to predict video game sales

---

## 👤 Author

**KILARI VENKATA RAM RITHEESH**
### 🔗 Connect with Me

- **LinkedIn:** [KILARI VENKATA RAM RITHEESH](https://www.linkedin.com/in/kilari-venkata-ram-ritheesh-068122300/)
- **GitHub:** [KILARI VENKATA RAM RITHEESH](https://github.com/ramritheesh)

Video Games Sales Data Analysis Project
