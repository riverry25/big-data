# High-Value E-Commerce Cancellation Risk Prediction (V6)

Research artifacts for **Prediksi Risiko Pembatalan Transaksi E-Commerce Bernilai Tinggi Berbasis Pengendalian Temporal dan Biaya**. This repository accompanies a manuscript prepared for JURIKOM (Jurnal Riset Komputer). It does not imply acceptance or publication by the journal.

## Overview

The study investigates whether historical features constructed using information available at prediction time and a 90-day full-label maturity rule improve the validity of risk evaluation. It also examines probability calibration, expected cancellation value, cost-sensitive intervention policies, and model interpretation. The unit of analysis is a purchase invoice snapshot; cancellation labels are reconstructed using FIFO quantity matching over 90 days. They are proxies, not verified pre-shipment cancellations. The high-value threshold is the development 80th percentile (GBP 539.032); local thresholds are used within development folds.

## Main results

Results below are from the completed V6 retrospective run, not synthetic smoke-test output. Original CSVs and figures are provided under `results/`.

| Metric | Result |
| --- | ---: |
| Raw records | 1,067,371 |
| Cleaned product records | 794,163 |
| FIFO matched quantity coverage | 92.70% |
| Train / calibration-fit / calibration-policy / test | 1,580 / 424 / 253 / 411 |
| Selected model | Voting_optimized |
| Test ROC-AUC | 0.7289 |
| Test average precision | 0.5486 |
| Test F1 (raw threshold 0.470) | 0.5437 |
| Brier score, raw / Platt | 0.2141 / 0.1719 |
| Reconstructed cancellation value on test | GBP 26,520.23 |
| Selected two-stage estimated total | GBP 7,992.71 |
| Selected direct estimated total | GBP 8,792.00 |

Naive historical label features yielded ROC-AUC increases of 0.0427–0.0621 over the strict as-of mature-label counterpart across four configurations. In the block-length-9 paired bootstrap, the four individual 95% intervals were positive, but the Holm-adjusted approximate p-values exceeded 0.05. The selected two-stage policy yielded a hypothetical net benefit of GBP 2,073.59 in the primary reconstructed-value scenario; its confidence interval crossed zero. These are simulation results, not demonstrated financial savings. The holdout had been explored in earlier V4/V5 experiments; this is retrospective analysis, not independent confirmatory validation.

## Repository structure

```text
big-data/
├── README.md
├── requirements.txt
├── .gitignore
├── notebooks/
│   └── High_Value_Ecommerce_Risk_AntiLeakage_90d_V6.ipynb
└── results/
    ├── tables/      # 27 aggregate CSV files
    ├── figures/     # 13 original experiment plots
    └── metadata/    # locked configuration, audit metadata, run notes
```

## Data and reproducibility

Dataset: Daqing Chen, *Online Retail II*, UCI Machine Learning Repository (2012), DOI [10.24432/C5CG6D](https://doi.org/10.24432/C5CG6D). Obtain it from the [official UCI dataset page](https://archive.ics.uci.edu/dataset/502/online+retail+ii). The raw data are not bundled. Use both 2009–2011 workbook sheets, not an unrelated e-commerce dataset. The notebook can read the original Excel workbook directly, a merged CSV, or a merged Parquet file. The source used by the archived run was a merged Parquet file; its SHA-256 is recorded in `results/metadata/audit_metadata.json`. An equivalent workbook may have a different file hash. Verify record counts and cleaning outputs when reproducing the run.

### Run in Google Colab

1. Open `notebooks/High_Value_Ecommerce_Risk_AntiLeakage_90d_V6.ipynb` in Colab (upload the notebook or open it from GitHub).
2. Upload the UCI workbook to your Drive. The notebook mounts Drive automatically when not in smoke-test mode. In the setup cell, set `DATA_PATH` to the full location of your workbook, e.g. `/content/drive/MyDrive/big data/online_retail_II.xlsx`. Keep `SMOKE_TEST=False` for the research experiment.
3. Install missing dependencies using `requirements.txt` as a reference. Restart the runtime if required, then run all cells from the beginning.
4. The notebook creates a separate timestamped run under `outputs_90d_final_v6/`. Keep that output directory private; it contains both aggregate and row-level artifacts. `outputs_90d_v6_SMOKE/` is for synthetic diagnostics only.

### Run locally

The original run recorded Python 3.13.16. In a compatible Python environment, install packages with `python -m pip install -r requirements.txt` and, if needed, `python -m pip install jupyterlab`. Open the notebook in JupyterLab. In the setup cell, set `DATA_PATH` to the absolute path of the downloaded workbook or Parquet file; run all cells. The workbook reader uses `openpyxl`; Parquet uses `pyarrow`. The exact versions of these readers were not captured by the original run. The dependency list is therefore a recorded core environment, not a fully locked transitive environment. This packaging has not been rerun end-to-end in a new environment.

The notebook is the V6 code from the completed experiment, with cell outputs and execution counts cleared for public sharing. The cell source is unchanged. The original results in `results/` remain separate from regenerated runs. Model selection, calibration, and policy settings must not be tuned on the test partition. The notebook uses random seed 42 and 1,000 bootstrap draws in the full experiment.

## Results index

| File or group | Content |
| --- | --- |
| `01`–`05` | Cleaning, prefix invariance, partitions, temporal CV, development selection |
| `07`–`14` (except withheld files) | Severity, classification, calibration, ablation, diagnostic split, cost policies |
| `15`–`18` | Paired AUC and calibration bootstrap, cost bootstrap, full sensitivity grid |
| `19`–`23` | Matching coverage and sensitivity, calibration bins, global SHAP importance |
| `26`–`28`, `30`–`31` | Direct-value models, expected-value evaluation, rolling-origin, uncertainty and value bins |
| `fig01`–`fig13` (except local `fig09` examples) | Original plots from V6 |
| `locked_config.json` | Selected configurations and policy parameter grid |
| `audit_metadata.json` | Data fingerprint, audit results, software versions |
| `README_results.txt` | Original experiment limitations and governance notice |

## Privacy and limitations

Four row-level CSVs (`06_dev_oof.csv`, `24_shap_examples.csv`, `25_test_predictions.csv`, `29_rolling_predictions.csv`), the three local SHAP waterfall plots, and `fitted_models.joblib` are intentionally excluded from the public bundle. They can be regenerated locally by running the notebook. Hashed identifiers are pseudonyms, not anonymization. The global SHAP plot is a summary of per-observation contributions without explicit identifiers; use appropriate care before public release, particularly for small groups. Keep raw data, individual exports and fitted model files private unless their release has been reviewed and authorized. The supplied `.gitignore` is a precaution for Git clients, not a filter for manual browser uploads.

The model explains predictive associations rather than causal effects; TreeSHAP explains a tree component, not the entire voting model. Financial benefits rely on assumed intervention costs and effectiveness. Independent validation and operational evaluation are required before deployment.

## Citation and use

Please cite the original UCI dataset when using the data. If referring to the manuscript, use its verified publication metadata once available. No software license is selected in this package; the authors should agree on a license before granting reuse rights. Dataset rights are separate from code rights.
