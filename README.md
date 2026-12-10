
# 📊 Exploratory Data Analysis — Retail Transactions

## 📌 Project Overview

A comprehensive Exploratory Data Analysis (EDA) project involving 100,000 retail transactions and 18 variables using Python, statistical techniques, and machine learning-based analytical methods.

The project focuses on understanding customer purchasing patterns, revenue distribution, product performance, transaction anomalies, and relationships between retail business variables.

## 🎯 Project Objectives

- Perform univariate, bivariate, and multivariate analysis.
- Evaluate dataset quality and statistical distributions.
- Identify and interpret transaction outliers.
- Analyze correlations between numerical variables.
- Perform statistical hypothesis testing.
- Investigate revenue concentration.
- Apply dimensionality reduction techniques.
- Generate data-driven business recommendations.

## 📊 Dataset Overview

| Attribute | Description |
|---|---|
| Total Records | 100,000 |
| Total Variables | 18 |
| Domain | Retail and E-commerce |
| Data Format | CSV |
| Dataset Source | NextHikes IT Solutions |
| Period | 2023–2025 |

The dataset includes:

- Customer demographics
- Customer segments
- Product categories
- Product prices
- Order quantities
- Discount percentages
- Payment methods
- Shipping information
- Delivery duration
- Return status
- Final transaction value

## 🛠️ Technologies & Libraries

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- SciPy
- Scikit-learn
- Jupyter Notebook
- Git & GitHub

## 🏗️ Analytical Workflow

```text
Data Collection
      ↓
Data Quality Assessment
      ↓
Descriptive Statistics
      ↓
Univariate Analysis
      ↓
Bivariate Analysis
      ↓
Multivariate Analysis
      ↓
Statistical Hypothesis Testing
      ↓
Advanced Analytical Techniques
      ↓
Business Insights
```

## 🔬 Statistical & Analytical Techniques

### Descriptive Statistics

- Mean, median, and standard deviation
- Frequency distributions
- Skewness and kurtosis
- Distribution analysis

### Exploratory Data Analysis

- Univariate analysis
- Bivariate analysis
- Multivariate analysis
- Pearson correlation
- Correlation heatmaps
- Pair plots
- Pivot table analysis

### Outlier Detection

- Interquartile Range (IQR)
- Z-score
- Boxplots
- Mahalanobis distance
- Isolation Forest

### Hypothesis Testing

- One-way ANOVA
- Kruskal-Wallis test
- Chi-square test
- Welch's t-test
- D'Agostino's K² normality test
- Bootstrap confidence intervals
- Statistical effect size analysis

### Advanced Analytics

- Principal Component Analysis (PCA)
- Standardization
- Logarithmic transformation
- Mutual Information
- Cramér's V
- Cohen's d
- Lorenz Curve
- Pareto Analysis
- Gini Coefficient

## 📈 Key Findings

| Metric | Approximate Result |
|---|---:|
| Transactions analyzed | 100,000 |
| Overall return rate | 15% |
| High-value IQR outliers | 1,800 |
| Product price vs final price correlation | 0.73 |
| Quantity vs final price correlation | 0.58 |
| Discount vs final price correlation | -0.14 |
| Gini coefficient | 0.40 |

### Business Insights

- Product price and quantity exhibit the strongest relationships with final transaction value.
- Final transaction prices demonstrate a right-skewed distribution.
- High-value outliers represent meaningful premium and bulk purchases rather than obvious data errors.
- Customer segments show minimal differences in average spending.
- Express shipping shows no statistically significant delivery-speed advantage in the supplied dataset.
- Revenue concentration highlights the importance of high-value transactions.

## 💼 Business Recommendations

- Prioritize high-value customer transactions.
- Investigate shipping service efficiency.
- Evaluate discount strategies through controlled experiments.
- Retain valid high-value transactions during preprocessing.
- Collect additional customer behavioral data for deeper analysis.

## 📂 Repository Contents

- `EDA_Retail_Transactions.ipynb` — Complete exploratory and statistical analysis
- `retail_large_dataset.csv` — Retail transaction dataset
- Project presentation — Analysis findings and visualizations
- `project 3.pdf` — Original project requirements
- `README.md` — Project documentation
- `LICENSE` — MIT License

## 🚀 Getting Started

### Clone the Repository

```bash
git clone https://github.com/mahimathorecha/exploratory-data-analysis.git
```

### Navigate to the Project

```bash
cd exploratory-data-analysis
```

### Install Dependencies

```bash
pip install pandas "numpy>=2.0" matplotlib seaborn scipy scikit-learn notebook
```

### Run the Notebook

```bash
jupyter notebook
```

Open `EDA_Retail_Transactions.ipynb` and execute the cells sequentially.

## ⚠️ Project Limitations

- The dataset exhibits synthetic-looking statistical distributions.
- Observed correlations do not establish causation.
- Customer-level historical behavior is unavailable.
- Return reasons are not included in the dataset.
- Findings may not generalize to real-world retail environments.
- Currency is assumed to be INR based on geographical information.

## 🔮 Future Improvements

- Customer segmentation using clustering algorithms
- Predictive sales forecasting
- Customer lifetime value analysis
- Interactive business intelligence dashboards
- Return probability prediction
- Automated analytical reporting

## 👩‍💻 Author

**Mahima Thorecha**

Data Science | Machine Learning | Artificial Intelligence

GitHub: [mahimathorecha](https://github.com/mahimathorecha)

## 📜 License

This project is licensed under the MIT License.
