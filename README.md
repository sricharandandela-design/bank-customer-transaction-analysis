<a id="top"></a>

<p align="center">
  <img src="./bank-transaction-banner.svg" alt="Bank transaction analytics illustration" width="100%">
</p>

<h1 align="center">Bank Customer Transaction Analysis</h1>

<p align="center">A visual exploration of customer activity, spending habits, and transaction categories using the BankSim sample dataset.</p>

<p align="center">
  <a href="#overview">Overview</a> · <a href="#visual-story">Charts</a> · <a href="#findings">Findings</a> · <a href="#method">Method</a> · <a href="#team">Team</a> · <a href="#deliverables">Downloads</a>
</p>

<p align="center">
  <img alt="Python" src="https://img.shields.io/badge/Python-Data%20analysis-102A43?style=for-the-badge&logo=python&logoColor=white">
  <img alt="SQLite" src="https://img.shields.io/badge/SQLite-Database-168AAD?style=for-the-badge&logo=sqlite&logoColor=white">
  <img alt="Flask" src="https://img.shields.io/badge/Flask-Web%20dashboard-E9A23B?style=for-the-badge&logo=flask&logoColor=white">
</p>

<a id="overview"></a>

## Project overview

| 29,733 | 4,026 | 15 | 180 days |
|:---:|:---:|:---:|:---:|
| transactions | customers | categories | simulated period |

This FDE mini project looks for patterns in transaction volume, customer spending, and merchant categories. The results are shown in a web dashboard with charts, summary figures, and tables.

<strong>Color palette:</strong> Midnight navy <code>#102A43</code> · teal <code>#168AAD</code> · warm gold <code>#E9A23B</code> · soft mist <code>#F4F7FA</code>

<a id="visual-story"></a>

## Visual story

<p align="center">
  <a href="./category-spend.svg"><img src="./category-spend.svg" alt="Transaction amount by category" width="48%"></a>
  <a href="./transaction-volume.svg"><img src="./transaction-volume.svg" alt="Transaction volume over time" width="48%"></a>
</p>
<p align="center">
  <a href="./amount-distribution.svg"><img src="./amount-distribution.svg" alt="Distribution of transaction amounts" width="48%"></a>
  <a href="./fraud-rate.svg"><img src="./fraud-rate.svg" alt="Source fraud label share by category" width="48%"></a>
</p>
<p align="center">
  <a href="./daily-spend.svg"><img src="./daily-spend.svg" alt="Daily sampled spending trend" width="75%"></a>
</p>

<a id="findings"></a>

## Key findings

- Transportation is the most frequent category in this sample, with 25,322 transactions.
- Transportation accounts for about 60% of sampled transaction amount.
- The cleaning process flagged 1,248 transaction amounts as outliers for careful comparison.
- The source dataset is synthetic. Its fraud field is shown only as a descriptive label, not as a prediction about real people.

<details>
<summary><strong>See what the project includes</strong></summary>

- Data collection from the BankSim financial transaction dataset.
- Cleaning for missing values, duplicates, inconsistent values, and unusually high or low amounts.
- Encoding of category, gender, and source age-code fields where needed.
- Cleaned records stored in SQLite, with seven SQL queries for project insights.
- Five charts and a web interface for viewing results.

</details>

<a id="method"></a>

## Dataset and method

The project uses a systematic sample from <strong>BankSim: Synthetic data from a financial payment system</strong>. The <a href="https://github.com/prinz-nussknacker/banksim1">source repository</a> links the <a href="https://www.kaggle.com/datasets/ntnu-testimon/banksim1">Kaggle dataset</a>. The packaged dataset represents a simulation, not real bank customers, and the source does not specify a currency.

<details>
<summary><strong>Explore the analysis steps</strong></summary>

1. Standardize text and numeric fields and review data quality.
2. Fill missing values using documented rules and remove duplicate transaction rows.
3. Flag amount outliers while retaining original transaction amounts for reference.
4. Encode category, gender, and source age-code values where needed.
5. Store cleaned data in SQLite and query category, customer, time, and data-quality patterns.
6. Show charts and summary results in the project dashboard.

</details>

<a id="team"></a>

## Team

| Member | Role |
|---|---|
| G. V. Santhosoh | Team member |
| D. Sri Charan Kumar Reddy | Team leader |
| S. Sai Teja | Team member |
| Hujaifa | Team member |

<a id="deliverables"></a>

## Project downloads

- [Complete source code ZIP](./Bank_Customer_Transaction_Analysis.zip)
- [Project presentation](./Bank_Customer_Transaction_Analysis.pptx)

<p align="right"><a href="#top">Back to top ↑</a></p>
