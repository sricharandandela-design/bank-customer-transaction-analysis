<a id="top"></a>

<p align="center">
  <img src="./bank-transaction-banner.svg" alt="Bank transaction analytics illustration" width="100%">
</p>

<h1 align="center">Bank Customer Transaction Analysis</h1>

<p align="center">
  A clean, visual look at customer spending, transaction categories, and patterns in a synthetic banking dataset.
</p>

<p align="center">
  <a href="https://bank-customer-transaction-analysis.onrender.com/"><img alt="Open Live Dashboard" src="https://img.shields.io/badge/OPEN%20LIVE%20DASHBOARD-168AAD?style=for-the-badge&logo=render&logoColor=white"></a>
</p>

<p align="center">
  <a href="#project-snapshot">Snapshot</a> ·
  <a href="#visual-story">Charts</a> ·
  <a href="#key-findings">Findings</a> ·
  <a href="#how-it-works">Method</a> ·
  <a href="#run-the-dashboard">Run it</a> ·
  <a href="#team">Team</a>
</p>

<p align="center">
  <img alt="Python 3.10+" src="https://img.shields.io/badge/Python-3.10%2B-102A43?style=for-the-badge&logo=python&logoColor=white">
  <img alt="Flask dashboard" src="https://img.shields.io/badge/Dashboard-Flask-168AAD?style=for-the-badge&logo=flask&logoColor=white">
  <img alt="SQLite database" src="https://img.shields.io/badge/Database-SQLite-E9A23B?style=for-the-badge&logo=sqlite&logoColor=white">
  <img alt="Five visualizations" src="https://img.shields.io/badge/Visuals-5%20charts-3C6E71?style=for-the-badge">
</p>

<a id="project-snapshot"></a>

## Project snapshot

| 29,733 | 4,026 | 15 | 180 days |
|:---:|:---:|:---:|:---:|
| sampled transactions | customers | spending categories | simulated period |

This FDE mini project explores how transaction activity and spending vary by category and over time. It includes a data-cleaning pipeline, encoded features, a SQLite database, seven SQL analyses, and a Flask dashboard with charts, filters, tables, and downloadable data.

> **Palette:** Midnight navy `#102A43` · teal `#168AAD` · warm gold `#E9A23B` · soft mist `#F4F7FA`

## Visual story

<p align="center">
  <a href="https://bank-customer-transaction-analysis.onrender.com/"><img src="./dashboard-preview.svg" alt="Open the live bank transaction dashboard showing sample metrics, spending charts, and key insights" width="100%"></a>
</p>

<p align="center">
  <a href="https://bank-customer-transaction-analysis.onrender.com/"><img alt="Open Live Dashboard" src="https://img.shields.io/badge/OPEN%20LIVE%20DASHBOARD-168AAD?style=for-the-badge&logo=render&logoColor=white"></a>
</p>

Click the preview or the button to open the interactive dashboard, charts, filters, and transaction tables.

<a id="key-findings"></a>

## Key findings

- **Transportation leads the sample:** 25,322 transactions, about 85% of all sampled rows, and 60% of sampled spend.
- **Spending is uneven across categories:** travel has a much higher average transaction amount than everyday categories in this sample.
- **1,248 amounts are flagged as outliers** by the 1.5 × IQR rule. Original amounts are retained; a capped amount is added for robust comparisons.
- **The source fraud label is about 1.27% of sampled rows.** Category rates are descriptive and should be interpreted carefully because the dataset is synthetic.

<details>
<summary><strong>See the project workflow</strong></summary>

1. Load a systematic sample from the BankSim source.
2. Standardize values; handle missing fields and duplicate rows; inspect inconsistent values and flag amount outliers.
3. Encode gender, source age codes, and transaction categories.
4. Save clean records to SQLite and run seven SQL insight queries.
5. Explore the results in the web dashboard.

</details>

<details>
<summary><strong>Explore the SQL questions</strong></summary>

The queries cover category spend and volume, daily and 30-day trends, top customers by sampled spend, fraud-label share by category, activity by source age code and gender, and data-quality/outlier counts. See [`sql/analysis.sql`](./sql/analysis.sql) and the saved results in [`outputs/sql_results.md`](./outputs/sql_results.md).

</details>

<a id="how-it-works"></a>

## How it works

| Layer | Tools | What it does |
|---|---|---|
| Data preparation | Python, Pandas | Cleans, validates, encodes, and exports the sample |
| Analysis | SQLite, SQL | Stores cleaned transactions and answers seven analysis questions |
| Visuals | Matplotlib / Seaborn | Produces five charts for category, amount, fraud-label, and time patterns |
| Web app | Flask, HTML, CSS, JavaScript | Serves metrics, charts, filters, records, and CSV download |

### Dataset and data quality

The source is **BankSim: Synthetic data from a financial payment system**, from the [source repository](https://github.com/prinz-nussknacker/banksim1), which links the [Kaggle dataset](https://www.kaggle.com/datasets/ntnu-testimon/banksim1). The packaged sample takes every twentieth source row; the preprocessing script can also use the full CSV. The source is synthetic, has no currency symbol, and uses numeric age codes rather than named age ranges.

<details>
<summary><strong>See cleaning and encoding details</strong></summary>

- Standardizes text and numeric fields, fills missing values using documented rules, and removes duplicate transaction rows.
- Drops the two source ZIP-code columns because they are constant in this dataset.
- Preserves each original amount and adds an IQR-based outlier flag plus a capped comparison value.
- Creates one-hot encoded gender, age-code, and category features.
- Keeps the source fraud field as a label for descriptive analysis; it is not a fraud prediction model.

</details>

<a id="run-the-dashboard"></a>

## Run the dashboard

```bash
python -m pip install -r requirements.txt
python scripts/preprocess.py
python app.py
```

Open `http://127.0.0.1:5000`. To process the full BankSim CSV, place it at `data/raw/banksim.csv` and run:

```bash
python scripts/preprocess.py --input data/raw/banksim.csv
```

<details>
<summary><strong>Browse the main project files</strong></summary>

```text
app.py                         Flask backend and database access
scripts/preprocess.py          Cleaning, encoding, charts, and SQL execution
sql/analysis.sql               Seven insight queries
data/raw/banksim_sample.csv    Packaged source sample
data/processed/                Cleaned records and encoded features
transactions.sqlite            SQLite database
static/charts/                 Dashboard chart assets
templates/                     Dashboard interface
outputs/                       Quality report and SQL results
```

</details>

## Deliverables

- [Complete source code ZIP](./Bank_Customer_Transaction_Analysis.zip)
- [Project presentation](./Bank_Customer_Transaction_Analysis.pptx)

<a id="team"></a>

## Team

| Member | Role |
|---|---|  
| G. V. Santosh reddy 250200192| Team member |
| D. Sri Charan Kumar Reddy 250200433| Team leader |
| S. Sai Teja 250200438 | Team member |
| Netibottu Shaik Mahammad Hujefa 250200162| Team member |

<p align="right"><a href="#top">Back to top ↑</a></p>
