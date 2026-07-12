# 📊 US Customer Insights – Exploratory Data Analysis (EDA)

> **A comprehensive Exploratory Data Analysis (EDA) project that uncovers customer demographics, spending behavior, engagement patterns, and actionable business insights using Python.**

---

# 📌 Table of Contents

- [Overview](#-overview)
- [Problem Statement](#-problem-statement)
- [Dataset](#-dataset)
- [Project Structure](#-project-structure)
- [Tools & Technologies](#-tools--technologies)
- [Project Workflow](#-project-workflow)
- [Visualizations](#-visualizations)
- [Key Insights](#-key-insights)
- [How to Run](#-how-to-run)
- [Results & Business Recommendations](#-results--business-recommendations)
- [Future Improvements](#-future-improvements)
- [Author & Contact](#-author--contact)

---

# 📖 Overview

Understanding customer behavior is one of the most important aspects of making data-driven business decisions.

In this project, I performed a complete Exploratory Data Analysis (EDA) on a US Customer Insights dataset to identify customer spending patterns, demographic trends, engagement levels, and relationships between different variables.

The project covers the entire analytics workflow—from importing and cleaning data to visualization, statistical analysis, hypothesis testing, and business recommendations.

---

# ❓ Problem Statement

Businesses often collect large amounts of customer data but struggle to answer questions such as:

- Who are our highest-value customers?
- Does age influence spending?
- Which states generate the highest revenue?
- Does education level affect customer purchases?
- Are married customers spending differently?
- Which customer segments deserve more marketing investment?

This project answers these questions through data analysis and statistical testing.

---

# 📊 Dataset

| Field | Details |
|-------|----------|
|Rows|10675|
|Columns|12|
| Source | US Customer Insights Dataset (CSV) |
| Domain | Customer Analytics |
| Rows | Customer records |
| Features | Demographics, Transactions, Customer Activity |
| Date Columns | JoinDate, TransactionDate |
| Target Analysis | Spending & Customer Behavior |

### Key Columns

- CustomerID
- Name
- Age
- Gender
- State
- Education
- Married
- MonthlySpend
- JoinDate
- TransactionDate
- DaysSinceLastInteraction
- NumPets

---

# 📂 Project Structure

```
Customer-EDA/
│
├── data/
│   └── US_Customer_Insights_Dataset.csv
│
├── notebook/
│   └── Project_EDA.ipynb
│
├── assets/
│   ├── age_distribution.png
│   ├── spending_distribution.png
│   ├── scatter_plot.png
|   ├── Spending_patterns_by_KDE_plot.png
│   └── correlation_matrix.png
│
├── README.md
└── requirements.txt
```

# 🛠 Tools & Technologies

| Category | Tools |
|----------|-------|
| Language | Python |
| Libraries | Pandas, NumPy |
| Visualization | Matplotlib, Seaborn |
| Statistics | SciPy |
| Environment | Google Colab / Jupyter Notebook |
| Version Control | Git & GitHub |

---

# 🔄 Project Workflow

## 1️⃣ Data Collection

- Imported CSV dataset
- Loaded into Pandas DataFrame

---

## 2️⃣ Data Understanding

- Dataset information
- Shape
- Data types
- Missing value inspection

---

## 3️⃣ Data Cleaning

Performed several preprocessing steps including:

- Converted date columns into DateTime format
- Fixed mixed date formats
- Validated numerical columns
- Prepared dataset for analysis

---

## 4️⃣ Descriptive Statistics

Calculated:

- Mean
- Median
- Standard Deviation
- Mode

Generated summary statistics for:

- Age
- Monthly Spend
- Customer Activity

---

## 5️⃣ Exploratory Data Analysis

Created multiple visualizations including:

- Histogram
- Box Plot
- Bar Chart
- Scatter Plot
- KDE Plot
- Correlation Matrix
- Cross Tabulation

---

## 6️⃣ Statistical Analysis

Performed hypothesis testing using SciPy:

### Independent T-Test

Compared:

- Male vs Female Monthly Spending

### ANOVA Test

Compared:

- Monthly Spending across Education Levels

### Correlation Analysis

Measured relationship between:

- Age
- Customer Activity

---

# 📈 Visualizations

The project includes multiple visualizations such as:

- Customer Age Distribution
- Monthly Spending Distribution
- Gender Distribution
- Education Distribution
- State-wise Customers
- Spending vs Age Scatter Plot
- Spending by Marital Status
- Spending by Education
- Spending by State
- Correlation Heatmap

---

# 💡 Key Insights

✅ Customer spending is nearly independent of age.

✅ Customers with Master's degrees showed the highest average spending.

✅ Arizona and Ohio generated the highest average monthly spending.

✅ Texas recorded comparatively lower spending, indicating an opportunity for targeted marketing campaigns.

✅ Customers owning more pets appeared to interact more frequently with the business.

✅ No strong statistical relationship was observed between customer age and spending.


---

# ▶️ How to Run

Clone the repository

```bash
git clone https://github.com/Giridhari-khan/Customer-EDA.git
```

Navigate into the project

```bash
cd Customer-EDA
```

Install dependencies

```bash
pip install pandas numpy matplotlib seaborn scipy
```

Launch Jupyter Notebook

```bash
jupyter notebook
```

Open

```
Project_EDA.ipynb
```

Run all cells.

---

# 📌 Results & Business Recommendations

Based on the analysis:

- Focus marketing campaigns on high-performing states.
- Build customer loyalty programs around active customer segments.
- Create region-specific offers for low-performing markets.
- Use customer demographics to personalize campaigns.
- Continue collecting behavioral data to improve customer segmentation.

---

# 🚀 Future Improvements

- Add Customer Segmentation using K-Means Clustering
- Perform RFM Analysis
- Build Customer Lifetime Value (CLV) model
- Develop an interactive Power BI dashboard
- Create predictive models for customer spending
- Deploy the project as a Streamlit application

---

# 👨‍💻 Author & Contact

**Giridhari Khan**
:- Data Analytics 

| Platform | Link |
|---|---|
| 🐙 GitHub | [github.com/Giridhari-khan](https://github.com/Giridhari-khan) |
| 💼 LinkedIn | [Linkedin](https://linkedin.com/in/your-profile) |
| 📊 Dune | [dune.com/giridharikhan](https://dune.com/giridharikhan) |
| 📧 Email | khangiridhari8967@gmail.com |
| Tableau Public | [Tableau Public](https://public.tableau.com/app/profile/giridhari.khan/vizzes) |
---

⭐ *If you found this project useful, consider giving it a star on GitHub!*
