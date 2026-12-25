# Results

Files produced by `src/firecast_fp_sml.ipynb` and used in the paper. Copy them from `fp_sml_outputs.zip`
(`/kaggle/working/SML/FP/data/`) after each run.

## results/paper/ (MODE = "paper")

| File | Paper |
|---|---|
| `results_table_performance.csv` | Table V (test performance, mean ± s.d. over 3 seeds) |
| `results_bootstrap_M1.csv` | Table VI (paired block bootstrap) |
| `results_table_cloud.csv`, `results_bootstrap_bins.csv` | Fig. 5 (QWK per cloud bin) |
| `results_validation_summary.csv` | Validation-year scores (Section V-B) |
| `results_scenario_AB.csv` | Table VIII (scenario A vs B) |
| `results_by_seed.csv`, `results_by_seed_all_splits.csv` | Per-seed metrics |
| `env_info.json` | Hardware and software versions |
| `figures/F2_hotspot_weekly.png` | Fig. 2 |
| `figures/F5_era5_fire.png` | Fig. 3 |
| `figures/F9_confusion.png` | Fig. 4 |
| `figures/F8_cloud_bins.png` | Fig. 5 |
| `figures/F11_test_timeseries.png` | Fig. 6 |

## results/ext/ (MODE = "ext")

| File | Paper |
|---|---|
| `results_table_performance_ext.csv` | Table IX (post-hoc extension) |
| `results_bootstrap_M1.csv` | Intervals quoted in Section V-G |
| `figures/F11b_test_timeseries.png` | Fig. 7 |

Prediction files (`predictions*/pred_*.csv`), `dataset_final.csv`, and the embeddings are not stored here because of
their size. They are in the Kaggle dataset `firecast-outputs` (see the main README).
