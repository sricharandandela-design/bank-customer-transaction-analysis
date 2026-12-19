# Bank Customer Transaction Analysis

An FDE mini project exploring customer activity and spending categories in BankSim. The project includes a repeatable cleaning pipeline, a SQLite database, seven executable SQL analyses, five charts, and a small web dashboard.

## Dataset

The sample comes from **BankSim: Synthetic data from a financial payment system**, published in the [prinz-nussknacker/banksim1 repository](https://github.com/prinz-nussknacker/banksim1). The source README links the [Kaggle dataset](https://www.kaggle.com/datasets/ntnu-testimon/banksim1) and states the dataset uses the **CC BY-NC-SA 4.0** license. The dataset is synthetic. It does not represent real bank customers and it does not define a currency symbol.

The packaged input is a systematic sample containing every 20th row from the source file. This gives coverage across the simulated timeline without shipping the full 46 MB CSV. The script accepts the full CSV too. The source `step` field is a simulated day offset spanning about 180 days. `simulation_day` is calculated as `step + 1`.

## What the pipeline does

- Removes surrounding quote marks and whitespace, standardizes category labels, and converts numeric fields.
- Fills missing IDs/categories with `unknown`, missing age codes with the mode, missing amounts with the median, and missing fraud flags with zero.
- Removes duplicate transaction rows.
- Drops `zipcodeOri` and `zipMerchant`, which are constant across this source file and add no comparison value.
- Flags amount outliers using the 1.5 × IQR rule. It keeps the original `amount` and adds `amount_capped` for robust comparisons.
- Creates one-hot encoded gender, age-code, and category columns in `data/processed/encoded_features.csv`.
- Writes the clean table to SQLite and produces five Matplotlib SVG charts when Matplotlib is installed. A built-in SVG renderer keeps the preview usable before packages are installed.

## Run it

Python 3.10 or newer is recommended.

```bash
python -m pip install -r requirements.txt
python scripts/preprocess.py
python app.py
```

Open `http://127.0.0.1:5000` in a browser. The backend uses Python's standard library and SQLite. The dashboard shows the saved charts, database summary, category table, filtered transaction records, data-quality notes, and a cleaned CSV download.

To process the full BankSim CSV, download `bs140513_032310.csv` from Kaggle or the linked source repository and run:

```bash
python scripts/preprocess.py --input data/raw/banksim.csv
```

The bundled sample and full dataset share the same column structure. Keep the full source file out of public repositories when a smaller sample is sufficient.

## SQL analysis

`sql/analysis.sql` contains seven queries. `scripts/preprocess.py` runs all seven against the generated `transactions.sqlite` database and writes the results to `outputs/sql_results.md` and `outputs/sql/`.

## Project files

```text
app.py                            Local web backend
scripts/preprocess.py             Cleaning, encoding, SQLite, charts, SQL execution
sql/analysis.sql                  Seven insight queries
data/raw/banksim_sample.csv       Packaged source sample
data/processed/                   Cleaned data and encoded features
transactions.sqlite               SQLite database
static/charts/                    Five dashboard charts
templates/index.html              Dashboard interface
outputs/                          Quality report and executed query results
```

## Team and assignment

The Google Sheet lists this project as Project 12 for Team 18. The row contains four members, with the fifth member cell empty. D. Sri Charan Kumar Reddy is the team leader.

## Limits

BankSim is synthetic and the packaged sample is one row in twenty from the source file. It supports descriptive analysis of this sample. The fraud label is treated as a source field, not as a prediction or a claim about real-world fraud risk. Age is available as a numeric category code, with `U` for unknown. The project preserves the source codes without guessing age ranges.
