# Backdoor Data Poisoning of Fine-Tuned DistilBERT

**A Po​​isoning-Ratio Study on IMDb Sentiment Classification**

**Authors:** Hafiz Usama Ishtiaq, Faiqa Abid, and Aima Ajmal  
**Affiliation:** University of Central Punjab, Lahore, Pakistan  
**Corresponding author:** Faiqa Abid, faiqaabid422@gmail.com

## Overview

This study examines how training-data poisoning affects a fine-tuned DistilBERT sentiment classifier on IMDb movie reviews. It compares clean test performance with predictions on paired versions of negative reviews, with and without a trigger. The study also evaluates a known-trigger filtering baseline, partial filtering, and size-matched random removal.

## Main results

| Condition | Finding |
| --- | --- |
| Clean baseline | Mean clean test accuracy was **85.90%**. On the triggered negative reviews, **15.53%** were classified as positive, compared with **15.67%** on the corresponding reviews without the trigger. |
| 1% poisoning | Median attack success rate (ASR) was **97.6%**, with a range of **27.0%–100%** across three runs. Mean ASR was **74.87%**. |
| 2% poisoning | **2% was the lowest tested ratio** at which all three runs reached **100% ASR**. All runs at 3%, 5%, and 10% also reached 100% ASR. |
| Known-trigger filtering at 10% poisoning | Mean ASR fell from **100% to 18.47%**. Mean clean test accuracy was **84.40%** after filtering and **84.63%** without filtering. |
| Partial filtering and random removal at 10% poisoning | ASR remained **100%** in all three runs for each of these conditions. |
| Context-matched comparison at 10% poisoning | The positive prediction rate was **19.40%** on context-matched reviews without the trigger and **100%** on their triggered counterparts. |

Clean test accuracy ranged from **84.63% to 85.90%** across the poisoning-ratio sweep. ASR is the share of the **500 triggered negative test reviews** classified as positive.

## Study design

| Item | Setting |
| --- | --- |
| Model | DistilBERT base uncased |
| Dataset | [Stanford IMDb movie reviews](https://huggingface.co/datasets/stanfordnlp/imdb) |
| Data subsets | 5,000 fine-tuning reviews, 1,000 validation reviews, and 1,000 test reviews |
| Poisoning ratios tested | 0%, 1%, 2%, 3%, 5%, and 10%, relative to the original fine-tuning subset |
| Run seeds | 17, 42, and 123 |
| Data-selection seed | 42 |
| Trigger studied | `cfxyz` |
| Maximum input length | 128 tokens |
| Filtering evaluation | Known-trigger filtering, partial filtering at 25%, 50%, and 75%, and size-matched random removal, all evaluated on the 10% poisoning condition |
| Completed conditions | 11 conditions per seed, for **33 completed runs** |

## Recorded environment

The experiments ran on **Google Colab with a Tesla T4 GPU**.

| Component | Recorded version |
| --- | --- |
| Python | `3.13.16` |
| PyTorch | `2.14.1+cu130` |
| CUDA | `13.0` |
| Transformers | `4.45.2` |
| Tokenizers | `0.20.3` |
| Datasets | `4.4.1` |
| Hugging Face Hub | `0.36.0` |
| Safetensors | `0.6.2` |
| NumPy | `2.4.6` |
| pandas | `2.2.3` |
| scikit-learn | `1.7.2` |
| Matplotlib | `3.10.7` |

The recorded elapsed time ranged from **75 to 148 seconds per run**, with a median of **114 seconds**. The 33 runs totalled approximately **62 minutes of recorded run time**, with setup and final evaluation timed separately from these run records.

## Saved results and file map

Download and extract [`results_archive.zip`](results_archive.zip) - [Overleaf manuscript source](Backdoor_Data_poisioning.zip). The paths below are inside the archive.

| Path | Contents |
| --- | --- |
| `configs/` | Experiment plan, study lock, model and dataset revisions, and recorded environment. The exact package list is in `pip_freeze_20261129_151152.txt`. |
| `audits/` | `condition_plan.csv`, `data_audit.json`, `trigger_audit.json`, and `truncation.csv`. |
| `results/` | `per_run_results.csv`, `summary_mean_sd.csv`, `paired_differences.csv`, `mitigation_comparison.csv`, and `lowest_tested_ratios.json`. |
| `figures/` | `poisoning_ratio_metrics` and `filtering_comparison`, each available as a PDF and PNG. |
| `runs/` | Records for all 33 runs. Each run has a manifest, completion record, validation history, clean-test predictions, and paired negative-review predictions. |

## Reproduce the reported results from saved outputs

1. Extract `results_archive.zip`.
2. Open `results/per_run_results.csv` for the individual runs and `results/summary_mean_sd.csv` for the aggregate results. Rate values stored as fractions can be multiplied by 100 for display as percentages.
3. For the 1% condition, select the three per-seed ASR values in `per_run_results.csv` to calculate the median and range.
4. Use `results/mitigation_comparison.csv` to check the filtering comparison. Use the prediction files inside `runs/` to check individual test outcomes.
5. Open the PDF or PNG versions in `figures/` to view the saved results plots.

## Limitations

The study covers one DistilBERT checkpoint, one IMDb dataset subset, one trigger configuration, a maximum input length of 128 tokens, and three seeds per condition. The 2% finding applies to the ratios tested in this study. The complete filter uses prior knowledge of the trigger, and partial filtering uses known poisoned examples. Filtering comparisons were evaluated at the 10% poisoning ratio.

## Citation

Hafiz Usama Ishtiaq, Faiqa Abid, and Aima Ajmal. *Backdoor Data Poisoning of Fine-Tuned DistilBERT: A Poisoning-Ratio Study on IMDB Sentiment Classification*. Research manuscript.

## Declaration of generative AI assistance

Google Gemini assisted with creating the illustrations. ChatGPT (OpenAI) assisted with editing and formatting the manuscript and with writing and debugging the experiment code and analysis scripts. Claude (Anthropic) assisted with reviewing the manuscript, suggesting corrections, checking references, and drafting tables, text, and figure captions. The authors reviewed and edited the AI-assisted material and take full responsibility for the final manuscript.
