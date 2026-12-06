# Telco Customer Churn Analysis

An end-to-end exploratory analysis of customer churn in a telecom company, built in Python as part of the **SaiKet Systems Data Analytics Internship Programme**.

The project covers dataset exploration, data cleaning, exploratory data analysis (EDA), customer segmentation by tenure, and deeper churn analysis by demographics, payment method and contract type.

---

## Business Problem

Customer churn is expensive: keeping an existing customer costs far less than acquiring a new one. This project aims to answer:

- How many customers churn, and what do churners look like compared with customers who stay?
- How do tenure and monthly charges relate to churn?
- Which customer groups (by contract, payment method, demographics) are most at risk?

---

## Dataset

**Telco Customer Churn dataset**: one row per customer, 21 columns.

| Group | Columns |
|---|---|
| Identifier | `customerid` |
| Demographics | `gender`, `seniorcitizen`, `partner`, `dependents` |
| Account | `tenure`, `contract`, `paperlessbilling`, `paymentmethod` |
| Services | `phoneservice`, `multiplelines`, `internetservice`, `onlinesecurity`, `onlinebackup`, `deviceprotection`, `techsupport`, `streamingtv`, `streamingmovies` |
| Charges | `monthlycharges`, `totalcharges` |
| Target | `churn` (Yes / No) |

> Dataset source: [add link here]

---

## Tools and Libraries

- **Python 3**
- **pandas**: data loading, cleaning, grouping
- **Matplotlib** and **Seaborn**: statistical charts (histograms, box plots, count plots)
- **Plotly**: interactive charts
- **Jupyter Notebook** in VS Code

---

## Project Structure

```
telco-churn-analysis/
├── data/
│   └── Telco_Customer_Churn_Dataset.csv
├── notebooks/
│   └── telco_churn_analysis.ipynb
├── images/
│   └── (exported charts)
└── README.md
```

> Adjust the folder and file names to match your repository.

---

## Methodology

### Task 1: Understand the Dataset
- Loaded the data with `pd.read_csv()`
- Previewed the first 10 rows, checked shape and column names
- Checked the data type of every column
- Counted missing values per column

### Task 2: Data Cleaning
- Standardized column names (lowercase, spaces replaced with underscores)
- Removed duplicate records
- Converted `totalcharges` to a numeric type so that blank text entries surface as real missing values
- Handled missing values: [describe your choice, e.g. filled with 0 / median, or dropped, and why]

```python
df_clean = df.copy()
df_clean.columns = (
    df_clean.columns.str.strip()
    .str.lower()
    .str.replace(" ", "_")
)
df_clean = df_clean.drop_duplicates()
df_clean["totalcharges"] = pd.to_numeric(df_clean["totalcharges"], errors="coerce")
```

### Task 3: Exploratory Data Analysis
- Summary statistics (mean, median, mode) for `tenure`, `monthlycharges` and `totalcharges`
- Histograms to view each distribution
- Box plots to detect outliers
- Churn vs non-churn proportions

### Task 4: Customer Segmentation Visualization
- [ ] Group customers into tenure bands (0-12, 13-36, 37+ months)
- [ ] Pie / donut chart of customers per tenure band
- [ ] Clustered bar chart of average monthly charges per tenure band, with annotations

### Task 5: Advanced Analysis
- [ ] Churn and charge statistics grouped by tenure
- [ ] Churn rate by gender, senior citizen status, payment method and contract type
- [ ] Trends across customer lifecycle stages

---

## Key Findings

> Fill these in from your own results.

- **Churn rate:** [X]% of customers churned and [Y]% stayed
- **Distributions:** [e.g. monthly charges are skewed / tenure shows two clusters]
- **Outliers:** [e.g. none found / found in totalcharges]
- **Tenure segments:** [add after Task 4]
- **Highest-risk groups:** [add after Task 5]

---

## Recommendations

> Add after completing Tasks 4 and 5, for example:

1. [Target the highest-churn segment with retention offers]
2. [Encourage customers to move to longer contracts]
3. [Review the payment method or service group with the weakest retention]

---

## How to Run

```bash
# 1. Clone the repository
git clone https://github.com/Davidojenabor/<repo-name>.git
cd <repo-name>

# 2. Install dependencies
pip install pandas matplotlib seaborn plotly jupyter

# 3. Launch the notebook
jupyter notebook notebooks/telco_churn_analysis.ipynb
```

Update the file path in the `pd.read_csv()` cell to point to where you saved the dataset.

---

## Author

**David Ojenabor**: Data Analyst

- GitHub: [github.com/Davidojenabor](https://github.com/Davidojenabor)
- LinkedIn: [linkedin.com/in/davidojenabor](https://linkedin.com/in/davidojenabor)

Completed as part of the SaiKet Systems Data Analytics Internship Programme.
