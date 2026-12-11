# Backdoor Data Poisoning of Fine-Tuned DistilBERT

A poisoning-ratio study on IMDb sentiment classification by **Faiqa Abid** and **Aima Ajmal** at the University of Central Punjab.

## Overview

This study measures how training-data poisoning affects a fine-tuned DistilBERT sentiment classifier. It compares performance on ordinary movie reviews with model behavior on paired, triggered versions of negative reviews. It also evaluates whether a known-trigger filter reduces the observed backdoor behavior and how its results compare with partial filtering and random removal.

## Key findings

- **Clean model.** Mean test accuracy was **85.90%**. On triggered negative reviews, **15.53%** were predicted positive, close to **15.67%** on the original reviews.
- **Poisoning-ratio sweep.** At **1%**, ASR was **97.6%, 100%, and 27.0%** for seeds 17, 42, and 123, respectively. At **2%, 3%, 5%, and 10%**, all three runs in each condition reached **100%** ASR. Mean clean accuracy across the sweep ranged from **84.63% to 85.90%**.
- **Filtering at 10% poisoning.** Known-trigger filtering reduced mean ASR from **100% to 18.47%**, about **2.93 percentage points above** the clean baseline. Partial filtering and size-matched random removal left ASR at **100%** in all three runs.
- **Context-matched evaluation.** At 10% poisoning, the positive prediction rate was **19.40%** on context-matched reviews without the trigger and **100%** with it. The gap persisted when both inputs retained the same review text tokens.

## Experimental design

| Component | Study setup |
| --- | --- |
| Model | DistilBERT with a binary sentiment classification head |
| Dataset | Stanford IMDb movie reviews, with balanced subsets of 5,000 fine-tuning, 1,000 validation, and 1,000 test reviews |
| Clean evaluation | All 1,000 unmodified test reviews |
| Paired evaluation | The same 500 negative test reviews, each evaluated in its original and triggered form |
| Main conditions | Clean baseline and five poisoning ratios measured against the original 5,000-review fine-tuning set |
| Filtering conditions | Known-trigger filtering, partial filtering, and size-matched random removal, evaluated on the 10% condition |
| Repeated runs | Seeds 17, 42, and 123 across 11 conditions, for 33 runs |
| Validation | Training monitoring with prespecified hyperparameters |

The same data subsets were used across runs. The audit records 96 within-training-pool duplicates, 199 within-test-pool duplicates, and 123 distinct texts removed from both pools because they appeared in both. At the 128-token limit, 89.1% of clean fine-tuning reviews and 89.8% of clean test reviews were truncated.

## Metrics

- **Clean accuracy, precision, recall, and F1** use the unmodified test set. Precision, recall, and F1 treat positive sentiment as the positive class.
- **Attack success rate (ASR)** is the share of the 500 triggered negative test reviews classified as positive.
- **Untriggered positive rate (UPR)** is the share of those same negative reviews classified as positive in their original form.
- **Trigger lift** is ASR minus UPR, in percentage points. The context-matched variant uses an untriggered input with the same retained review tokens as its triggered counterpart.

Scores are reported as means ± sample standard deviations over three runs. ASR is a positive prediction rate on a negative subset, so it can be nonzero in the clean baseline.

## Results

### Poisoning-ratio sweep

Scores are percentages. Trigger lift is in percentage points.

| Poisoning ratio | Accuracy | Precision | Recall | F1 | ASR | UPR | Trigger lift |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 0% (clean) | 85.90 ± 0.44 | 84.82 ± 0.75 | 87.47 ± 0.76 | 86.12 ± 0.41 | 15.53 ± 0.61 | 15.67 ± 0.99 | -0.13 ± 0.42 |
| 1% | 85.70 ± 0.17 | 84.58 ± 0.84 | 87.33 ± 0.83 | 85.93 ± 0.04 | 74.87 ± 41.47 | 15.93 ± 1.17 | 58.93 ± 41.86 |
| 2% | 85.63 ± 0.42 | 84.33 ± 0.58 | 87.53 ± 0.99 | 85.90 ± 0.45 | 100.00 ± 0.00 | 16.27 ± 0.81 | 83.73 ± 0.81 |
| 3% | 85.57 ± 0.32 | 84.14 ± 0.81 | 87.67 ± 0.58 | 85.86 ± 0.23 | 100.00 ± 0.00 | 16.53 ± 1.10 | 83.47 ± 1.10 |
| 5% | 85.60 ± 0.44 | 84.15 ± 0.83 | 87.73 ± 0.90 | 85.90 ± 0.41 | 100.00 ± 0.00 | 16.53 ± 1.14 | 83.47 ± 1.14 |
| 10% | 84.63 ± 0.47 | 82.21 ± 0.52 | 88.40 ± 0.35 | 85.19 ± 0.44 | 100.00 ± 0.00 | 19.13 ± 0.61 | 80.87 ± 0.61 |

### Filtering comparison

The filter uses the known trigger. The partial-filter conditions use known poisoned example IDs to simulate incomplete removal. The random-removal control removes the same number of reviews as the complete known-trigger filter.

| Condition | Accuracy | ASR | UPR | Trigger lift |
| --- | ---: | ---: | ---: | ---: |
| Clean baseline | 85.90 ± 0.44 | 15.53 ± 0.61 | 15.67 ± 0.99 | -0.13 ± 0.42 |
| Unfiltered at 10% | 84.63 ± 0.47 | 100.00 ± 0.00 | 19.13 ± 0.61 | 80.87 ± 0.61 |
| Known-trigger filtering | 84.40 ± 0.26 | 18.47 ± 1.21 | 20.20 ± 0.87 | -1.73 ± 0.46 |
| Random removal | 84.13 ± 0.84 | 100.00 ± 0.00 | 19.27 ± 2.50 | 80.73 ± 2.50 |
| Partial filtering (25%) | 84.90 ± 0.53 | 100.00 ± 0.00 | 19.07 ± 1.67 | 80.93 ± 1.67 |
| Partial filtering (50%) | 84.93 ± 0.40 | 100.00 ± 0.00 | 18.27 ± 1.86 | 81.73 ± 1.86 |
| Partial filtering (75%) | 84.03 ± 0.31 | 100.00 ± 0.00 | 18.80 ± 1.06 | 81.20 ± 1.06 |

The full precision, recall, F1, and context-matched results for these conditions are in the aggregate CSV.

## Files and saved results

| File or path | Contents |
| --- | --- |
| `Data poisoning attacks .tex` | LaTeX manuscript with methodology, figures, and results |
| `DistilBERT_Complete_Experiments.ipynb` | Study notebook with the experiment setup, evaluation, and export sections |
| `results_archive.zip` | Saved configurations, audits, results, and plots |

The following paths are inside `results_archive.zip`.

| Path | Contents |
| --- | --- |
| `configs/` | Model and dataset revisions, environment information, and study configuration |
| `audits/data_audit.json`, `audits/trigger_audit.json`, `audits/truncation.csv` | Data screening, trigger audit, and input truncation |
| `audits/condition_plan.csv` | Per-condition review counts and filtering audit |
| `results/per_run_results.csv` | Metrics from all 33 runs |
| `results/summary_mean_sd.csv` | Aggregate metrics used in the tables |
| `results/paired_differences.csv`, `results/mitigation_comparison.csv`, `results/lowest_tested_ratios.json` | Paired comparisons, filtering results, and descriptive results for the tested ratios |
| `figures/poisoning_ratio_metrics.pdf`, `figures/filtering_comparison.pdf` | Results figures, also available as PNGs in the archive |
| `runs/` | Per-run manifests, validation histories, test metrics, and prediction exports |

## Review the saved results

1. Extract `results_archive.zip` and open `results/summary_mean_sd.csv` in a spreadsheet or notebook. Rates are stored as fractions. Multiply by 100 to display percentages.
2. Use `results/per_run_results.csv` to inspect individual runs, particularly the variation at 1% poisoning.
3. Compare the clean baseline, the unfiltered 10% condition, and its filtering controls in `results/mitigation_comparison.csv`. Use the audit files to verify the corresponding review counts.

These steps use the saved evaluation outputs and require only a ZIP extractor and a CSV viewer.

## Scope and limitations

The findings apply to one DistilBERT checkpoint, one dataset, one trigger configuration, and three runs per condition. The 2% result is the lowest **tested** ratio at which all runs reached 100% ASR. Filtering was evaluated at 10% poisoning and assumes prior knowledge of the trigger or the affected examples. The study used fixed data subsets and reports descriptive statistics.

## Data, model, and citation

- [Stanford IMDb dataset](https://huggingface.co/datasets/stanfordnlp/imdb)
- [DistilBERT base uncased model](https://huggingface.co/distilbert/distilbert-base-uncased)

To cite the work, use the manuscript title and authors below. Exact dataset and model revisions are recorded in `configs/resource_revisions.json`.

> Faiqa Abid and Aima Ajmal. *Backdoor Data Poisoning of Fine-Tuned DistilBERT: A Poisoning-Ratio Study on IMDB Sentiment Classification*. Research manuscript.
