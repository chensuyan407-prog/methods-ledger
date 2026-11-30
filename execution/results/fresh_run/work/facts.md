# Facts for case `fresh_xgb_credit` (methods-ledger 0.1.1)
profile: **generic** · target language: **en** · 24 facts from 4 files · 0 conflicts · 11 gaps/questions
Cite a fact in the draft as `[[F12]]` right after the sentence part it supports (several: `[[F12,F30]]`).

## Elements the chapter must cover (one clause each; `[[GAP: ...]]` where the materials are silent)
| element | category | level | citable facts | material status |
|---|---|---|---|---|
| ordered procedure (input -> operation -> output per step) (E_steps) | steps | required | - | materials silent (missing) - write [[GAP: Confirm the order of the processing stages and the...]] |
| dataset name and source (E_dataset) | data | required | - | materials silent (only_mentioned_in_text) - write [[GAP: Name the dataset and where it was obtained (URL/DO...]] |
| dataset version / release / snapshot date (E_dataset_version) | data | required | - | materials silent (missing) - write [[GAP: Which dataset version/release (or download date) w...]] |
| split sizes/ratios and how they were drawn (E_split) | data | required | F12, F15 | facts available |
| preprocessing / filtering (E_preproc) | data | recommended | - | materials silent (missing) - write [[GAP: Describe preprocessing and filtering (what was rem...]] |
| software and versions (E_software) | setup | required | F10 | facts available |
| random seed(s) (E_seed) | repro | required | F24 | facts available |
| number of repetitions / replicates and how results are aggregated (E_repeats) | control | required | - | materials silent (missing) - write [[GAP: How many independent runs/replicates per condition...]] |
| baselines with versions and same-budget conditions (E_baseline) | control | required | - | materials silent (missing) - write [[GAP: Which baselines (implementation + version) were co...]] |
| evaluation metrics / measured outcomes (E_metric) | control | required | F2, F4, F6, F18 | facts available |
| statistical test / uncertainty estimate (E_stats) | control | recommended | - | materials silent (missing) - write [[GAP: Which statistical test or uncertainty estimate sup...]] |
| code version and run commands (E_code) | repro | required | - | materials silent (missing) - write [[GAP: Give the code commit/tag and the exact commands to...]] |
| data availability / access (E_data_access) | repro | recommended | - | materials silent (missing) - write [[GAP: How can readers obtain the data (URL/DOI, license,...]] |
| limitations tied to concrete failure scenarios (E_limits) | repro | required | - | no structured fact - read the material text, then cite [[SRC: file:line]] or add a GAP |

## Files
- `case.json` — case, 2 lines, 0 facts
- `metrics.csv` — table, 5 lines, 7 facts
- `model.ipynb` — code, 40 lines, 11 facts
- `xgb_params.json` — config, 8 lines, 6 facts

## Task (excerpt)
Write the Methods section (English) for the credit-default model from the notebook, params file and metrics.

## Experimental setup / 实验设置
| id | key (canonical) | value | source | kind | flags |
|---|---|---|---|---|---|
| F10 | version.xgboost (software) | `2.0.3` | model.ipynb:14 | log |  |

## Parameters / 参数
| id | key (canonical) | value | source | kind | flags |
|---|---|---|---|---|---|
| F21 | learning_rate (learning_rate) | `0.05` | xgb_params.json:4 | config |  |
| F20 | max_depth (max_depth) | `5` | xgb_params.json:3 | config |  |
| F19 | n_estimators (n_estimators) | `400` | xgb_params.json:2 | config |  |

## Datasets and splits / 数据集与划分
| id | key (canonical) | value | source | kind | flags |
|---|---|---|---|---|---|
| F15 | n_splits (k_folds) | `5` | model.ipynb:6 | code | keyword argument |
| F16 | shuffle (shuffle) | `True` | model.ipynb:6 | code | keyword argument |
| F13 | random_state (split_seed) | `11` | model.ipynb:5 | code | keyword argument |
| F17 | random_state (split_seed) | `11` | model.ipynb:6 | code | keyword argument |
| F14 | stratify (stratify) | `y` | model.ipynb:5 | code | keyword argument |
| F12 | test_size (test_size) | `0.25` | model.ipynb:5 | code | scope test; keyword argument |

## Baselines / controls and evaluation / 对照与评价
| id | key (canonical) | value | source | kind | flags |
|---|---|---|---|---|---|
| F18 | metric (metric) | `roc_auc_score` | model.ipynb:12 | code |  |
| F2 | auc_cv_mean.metric (metric) | `auc_cv_mean` | metrics.csv:2 | table |  |
| F4 | auc_cv_sd.metric (metric) | `auc_cv_sd` | metrics.csv:3 | table |  |
| F6 | auc_test.metric (metric) | `auc_test` | metrics.csv:4 | table |  |

## Reproducibility and limitations / 可复现性与限制
| id | key (canonical) | value | source | kind | flags |
|---|---|---|---|---|---|
| F24 | random_state (seed) | `11` | xgb_params.json:7 | config |  |

## Other structured values (not mapped to a known key)
| id | key | value | source | kind |
|---|---|---|---|---|
| F1 | n_rows | `3` | metrics.csv:1 | table |
| F3 | auc_cv_mean.value | `0.776` | metrics.csv:2 | table |
| F5 | auc_cv_sd.value | `0.006` | metrics.csv:3 | table |
| F7 | auc_test.value | `0.781` | metrics.csv:4 | table |
| F22 | subsample | `0.8` | xgb_params.json:5 | config |
| F23 | colsample_bytree | `0.8` | xgb_params.json:6 | config |

## Lines with numbers in notes / data cards / drafts (cite them like any fact)
- F8 `model.ipynb:8` train rows: 22500, test rows: 7500
- F9 `model.ipynb:14` xgboost 2.0.3
- F11 `model.ipynb:15` test AUC 0.781

## Conflicts (must be marked [[CONFIRM: ...]] or resolved in agent.json)
none found

## Gaps / author questions (write [[GAP: ...]] in the draft where the information belongs)
- **G1** [steps, required, missing] ordered procedure (input -> operation -> output per step): Confirm the order of the processing stages and the output of each stage.
- **G2** [data, required, only_mentioned_in_text] dataset name and source: Name the dataset and where it was obtained (URL/DOI/accession).
- **G3** [data, required, missing] dataset version / release / snapshot date: Which dataset version/release (or download date) was used? Different versions change sample counts and splits.
- **G4** [data, recommended, missing] preprocessing / filtering: Describe preprocessing and filtering (what was removed and how many items).
- **G5** [control, required, missing] number of repetitions / replicates and how results are aggregated: How many independent runs/replicates per condition, and is mean ± SD/SE or a single run reported?
- **G6** [control, required, missing] baselines with versions and same-budget conditions: Which baselines (implementation + version) were compared, and were they trained/tuned under the same budget and data?
- **G7** [control, recommended, missing] statistical test / uncertainty estimate: Which statistical test or uncertainty estimate supports comparisons (test, alpha, correction)?
- **G8** [repro, required, missing] code version and run commands: Give the code commit/tag and the exact commands to reproduce the reported numbers.
- **G9** [repro, recommended, missing] data availability / access: How can readers obtain the data (URL/DOI, license, access restrictions)?
- **G10** [repro, required, author_input] limitations tied to concrete failure scenarios: Which conditions were not tested (data, scale, hardware, settings) and where is the method expected to fail?
- **G11** [control, required, ambiguous] single seed only?: Only one seed value appears in the materials: were results from a single run? If several runs, list their seeds.
