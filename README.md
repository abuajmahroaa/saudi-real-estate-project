# Saudi Real Estate Price Analysis and Predictive Modeling

**Student Name:** Roaa Abu Ajmah
**Course:** Statistical Methods for Data Science
**Instructor:** Dr. Ayman Qahmash
**Project Type:** Individual Final Project

*Price per square metre in Ministry of Justice sale transactions, 2020–2025.*

Final project — *Statistical Methods for Data Science*.

**Research question:** Which characteristics of a registered sale transaction (region, city, property classification,
plot area, time) explain differences in the **price per square metre**, and how accurately can they predict it for
future (2025) transactions?

## Repository structure
```
analysis.ipynb              # the full analysis: load → clean → describe → outliers → charts → tests → model → conclusion
requirements.txt            # Python packages
data/raw/                   # MOJ sales CSV files (download, see below; not committed because of size)
data/processed/             # clean_sample_50k.csv — a reproducible sample of the cleaned data (created by the notebook)
figures/                    # all charts used in the report (created by the notebook)
results/                    # all tables used in the report (created by the notebook)
AI_USE_STATEMENT.md         # statement on the use of generative AI
```

## Data
- **Source:** Ministry of Justice (MOJ), Kingdom of Saudi Arabia — real estate sale transactions, open data,
  consolidated in the public repository https://github.com/civillizard/Saudi-Real-Estate-Data (folder `moj/sales/`).
- **Size:** about 1.4 million transactions, 2020–2025, ~10 columns per file (region, city, district, reference number,
  Hijri and Gregorian date, property classification, number of properties, price, area).
- **License:** KSA Open Data License — attribution to the Ministry of Justice is required; the raw files are used
  unmodified and all derived results are the author's own work.

### Download
1. Open https://github.com/civillizard/Saudi-Real-Estate-Data → **Code → Download ZIP** (or `git clone` the repository).
2. Copy the quarterly sales CSV files from `moj/sales/` (the files named `MOJ-Sales-*.csv`, 2020–2025) into `data/raw/`
   of this project. Do **not** copy the price-index or enforcement-sale files.
3. Write the download date in the report.

## How to run
```bash
python -m venv venv
venv\Scripts\activate           
pip install -r requirements.txt
jupyter notebook analysis.ipynb
```
Then **Kernel → Restart & Run All**. The full run takes a few minutes on a laptop; all random steps use
`RANDOM_STATE = 42`, so results are reproducible. Charts are written to `figures/` and tables to `results/`.

If the first validation cell reports a missing column, print the header of one raw file and adjust the
keywords in `COLUMN_RULES` (Part 1) — the code finds columns by Arabic keywords, not by position.

## Methods in brief
- **Cleaning:** numeric parsing of comma-formatted prices/areas, `YYYY/MM/DD` date parsing, harmonizing 33 region
  spellings into 13 regions, removing duplicates and invalid values by fixed domain rules, IQR outlier flagging on the
  log scale.
- **Hypothesis tests (α = 0.05):** Kruskal–Wallis (regions, years), Spearman (area vs price per m²), one-sided
  Mann–Whitney (commercial vs residential), χ² independence (region × classification) — each with an effect size.
- **Model:** target = log(price per m²); median baseline vs multiple linear regression vs random forest; 5-fold CV on
  2020–2024 for model comparison; **temporal hold-out test on 2025**; all preprocessing inside a scikit-learn
  `Pipeline` fitted on training data only (no data leakage). Metrics: MAE, RMSE, R², median absolute percentage error.

## Limitations
- The analysis depends on the availability and quality of publicly released Ministry of Justice data.
- Some missing or invalid records may affect the results.
- The model's performance on 2025 transactions does not guarantee the same accuracy in future periods.