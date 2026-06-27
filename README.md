# 📊 E-commerce A/B Testing Analysis using Python

![Python](https://img.shields.io/badge/Python-3.12-blue?logo=python)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-black?logo=pandas)
![NumPy](https://img.shields.io/badge/NumPy-Numerical%20Computing-blue?logo=numpy)
![Matplotlib](https://img.shields.io/badge/Matplotlib-Visualization-orange)
![Statsmodels](https://img.shields.io/badge/Statsmodels-Statistical%20Analysis-green)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-orange?logo=jupyter)

---

# 📌 Project Overview

This project performs an **end-to-end A/B Testing analysis** for an e-commerce website to evaluate whether a **new landing page** improves user conversion rates compared to the existing landing page.

The analysis follows a complete data analytics workflow—from data cleaning and exploratory data analysis (EDA) to statistical hypothesis testing and business recommendations.

---

# 🎯 Business Problem

An e-commerce company introduced a **new landing page** to increase customer conversions.

The goal of this project is to answer the following business question:

> **Does the new landing page significantly improve conversion rates compared to the existing landing page?**

Instead of relying on intuition, this project uses statistical methods to support business decisions.

---

# 📂 Dataset Information

| Feature | Description |
|---------|-------------|
| Dataset | E-commerce A/B Testing Dataset |
| Source | Udacity / Kaggle |
| Original Records | **294,478** |
| Final Cleaned Users | **290,584** |
| Features | User ID, Timestamp, Group, Landing Page, Conversion Status |

---

# 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Statsmodels
- Jupyter Notebook

---

# 📊 Project Workflow

## 1️⃣ Data Understanding

- Loaded the dataset
- Explored data structure
- Checked data types
- Identified missing values
- Examined duplicate records

---

## 2️⃣ Data Cleaning

Performed multiple validation checks to ensure experiment integrity.

### ✔ Removed:

- Missing values (None found)
- Duplicate rows
- Duplicate users
- Mismatched Control/Treatment assignments
- Invalid landing page assignments

Final dataset contained **290,584 unique users**.

---

## 3️⃣ Exploratory Data Analysis (EDA)

Performed analysis on:

- Group distribution
- Landing page distribution
- Conversion distribution
- Conversion rates
- Duplicate users
- Data quality checks

---

## 4️⃣ Statistical Analysis

The following statistical techniques were applied:

- Two-Proportion Z-Test
- Hypothesis Testing
- 95% Confidence Interval
- Effect Size Analysis

---

# 📈 Key Results

| Metric | Result |
|--------|--------|
| Control Conversion Rate | **12.04%** |
| Treatment Conversion Rate | **11.88%** |
| Absolute Difference | **-0.16%** |
| Z-Statistic | **1.3109** |
| P-Value | **0.1899** |

---

# 🧪 Hypothesis Testing

### Null Hypothesis (H₀)

The new landing page does **not** change the conversion rate.

\[
H_0 : p_{old} = p_{new}
\]

---

### Alternative Hypothesis (H₁)

The new landing page **does** change the conversion rate.

\[
H_1 : p_{old} \neq p_{new}
\]

---

### Significance Level

**α = 0.05**

---

### Statistical Decision

Since:

- **P-value = 0.1899**
- **P-value > α (0.05)**

✅ **Fail to Reject the Null Hypothesis**

---

# 📊 Business Insights

- The experiment was well balanced between the Control and Treatment groups.
- Around **12%** of users completed the desired conversion.
- The Control page achieved a slightly higher conversion rate (**12.04%**) than the Treatment page (**11.88%**).
- The observed difference was very small (**0.16 percentage points**).
- Statistical testing showed that this difference was **not statistically significant**.

---

# 💼 Business Recommendation

Based on the statistical analysis:

- There is **insufficient evidence** to conclude that the new landing page performs differently from the existing landing page.
- The company **should continue using the current landing page**.
- Consider running a longer experiment, increasing sample diversity, or testing a different landing page design before making a production rollout.

---

# 📚 Skills Demonstrated

- Data Cleaning
- Exploratory Data Analysis (EDA)
- A/B Testing
- Statistical Analysis
- Hypothesis Testing
- Two-Proportion Z-Test
- Confidence Intervals
- Effect Size Analysis
- Business Communication
- Data Visualization

---

# 🚀 Future Improvements

- Perform country-wise conversion analysis.
- Analyze user behavior by device type.
- Estimate required sample size for future A/B tests.
- Build an interactive Power BI dashboard.
- Compare multiple landing page variations using multivariate testing.
- Automate statistical reporting using Python.

---

# 📌 Key Learnings

Through this project, I gained hands-on experience in:

- Designing and validating A/B experiments
- Cleaning real-world experimental data
- Applying statistical inference to business problems
- Interpreting p-values and confidence intervals
- Translating statistical findings into business recommendations

---

# 👩‍💻 Author

**Sakshi Gangawane**

Aspiring Data Analyst | Python | SQL | Power BI | Excel | Statistics | Machine Learning

📌 If you found this project interesting, feel free to ⭐ this repository!
