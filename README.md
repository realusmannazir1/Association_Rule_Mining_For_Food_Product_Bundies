# Grocery Basket Association Mining (DS-A38)

**Student:** Muhammad Usman Nazir  
**Registration:** 24PWDSC0178

This project prepares grocery baskets, explores product prevalence and basket size, discovers frequent itemsets, derives directional association rules, and compares Apriori with FP-Growth. It includes a detailed Jupyter notebook, a command-line pipeline, and the Basket Insights desktop dashboard.

> **Important data note:** `data/groceries.csv` contains 20 illustrative baskets. It is a workflow example, not Dunnhumby data. Do not report its results as findings from the assigned dataset. The notebook, generated charts, and existing output files reflect whichever input was used when they were last run; check the recorded input and thresholds before citing them.

## Project contents

- `Association_Rule_Mining_DS-A38.ipynb` — guided analysis with data checks, EDA, algorithm validation, rule diagnostics, threshold sensitivity, and exports.
- `main.py` — command-line analysis entry point.
- `app.py` — Basket Insights desktop dashboard with a rule explorer, frequent itemsets, algorithm comparison, chart studio, data settings, and report exports.
- `src/apriori.py` — transaction loading, one-hot encoding, and rule-mining helpers.
- `src/pipeline.py` — shared pipeline used by the dashboard.
- `src/visualize.py` — analysis charts.
- `data/groceries.csv` — small illustrative sample.
- `output/` — generated tables, figures, and report artifacts from prior runs.
- `VIVA_PREPARATION.md` — oral-defense prompts and sample-only demonstration notes.

## Data and provenance

The assigned source is [The Complete Journey from Dunnhumby](https://www.dunnhumby.com/source-files/). It contains two years of purchases from 2,500 frequent-shopping households across related tables. For your analysis, record the exact downloaded file names, download date, selected period and sample, columns, and applicable license or usage conditions.

Prepare a basket-item CSV with headers `basket_id,product_name`: join transaction and product records using the source keys, map product IDs to readable descriptions, and aggregate to one row per basket-product pair. The loader also accepts a wide file with one basket per row. Document join keys, missing IDs, duplicate line items, quantity handling, filtering, and any sampling choices. The analysis is presence-based: a product appears at most once per basket regardless of quantity.

## Setup and run

Install dependencies:

```powershell
python -m pip install -r requirements.txt
```

Run the sample through the command-line pipeline:

```powershell
python main.py --data data/groceries.csv --support 0.10 --confidence 0.30 --lift 1.0
```

Run on a prepared assigned-data extract:

```powershell
python main.py --data data/dunnhumby_basket_items.csv --support 0.01 --confidence 0.20 --lift 1.1
```

Open the desktop app with `Run_Project.bat`, or run `python main.py --gui`. To work through the analysis interactively, open `Association_Rule_Mining_DS-A38.ipynb` from the project folder and run its cells from top to bottom. Set `DATA_PATH` and thresholds in the configuration cell first.

Choose thresholds after checking the number of baskets and product prevalence. On a large dataset, document the period or sample and begin with a support level that keeps computation manageable. Apply the same support threshold to both miners. Apriori and FP-Growth should agree on frequent itemsets; timings depend on the hardware, software, input shape, and run conditions. One timing on the 20-row example is not a meaningful performance benchmark.

## Measures and interpretation

- **Support:** fraction of all baskets containing the full itemset. Multiply by basket count for an approximate reach in baskets.
- **Confidence for X → Y:** fraction of X baskets that also contain Y. It is directional and does not adjust for how common Y is overall.
- **Lift:** confidence(X → Y) divided by support(Y). Lift near 1 indicates co-occurrence close to the independent baseline; above 1 indicates positive association; below 1 indicates negative association.
- **Leverage:** observed joint support minus the joint support expected under independence.
- **Conviction:** a directional measure comparing expected rule violations under independence with observed violations.

Read support, confidence, and lift together. A large lift on a rare pair may have little reach and be unstable. These are co-occurrence measures: they do not establish that one product causes another to be purchased. Promotions, seasonality, household behavior, placement, and stock availability can shape the patterns.

## Outputs

The pipeline writes dataset summary and item-frequency files, EDA plots, frequent itemsets and rules for each algorithm, an algorithm comparison, a combined ranked-rule table, and rule visualizations under `output/`. The dashboard can also export a multi-sheet Excel workbook, filtered rules CSV, and PDF report. Notebook-specific tables and figures are prefixed with `notebook_` so they can be distinguished from pipeline outputs.

Before presenting results, verify the input path and thresholds in `output/dataset_summary.json` or the notebook configuration, then regenerate outputs from the actual assigned data. Explain threshold choices and interpret selected rules in plain language. For robust recommendations, compare across periods or held-out samples and review reach, margin, availability, promotions, and customer experience.

## Academic integrity and limitations

The included sample cannot support commercial conclusions. Association does not imply causation, and mining many patterns can surface chance associations, particularly for rare products. Replace the sample with the assigned data, independently inspect data joins and analysis choices, explain the code in your own words, and disclose external or AI assistance as required by course policy.
