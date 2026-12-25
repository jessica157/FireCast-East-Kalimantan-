# FIRECAST: Week-Ahead Ordinal Forest and Land Fire Risk Forecasting in East Kalimantan

Code for the SML final project (Group 3, Department of Statistics, ITS):
*Week-Ahead Ordinal Forest and Land Fire Risk Forecasting in East Kalimantan*
by R. D. Anggari, Jessica, L. K. Devi, and D. D. Rusli.

The notebook forecasts five ordered fire-risk levels one week ahead for 164 grid cells of 0.25° in East Kalimantan.
Inputs are ERA5 weather, Sentinel-2 spectral indices, and frozen RemoteCLIP embeddings weighted by the cloud-free share
of each cell. The output head is CORN. Labels come from VIIRS hotspot counts.
Data split: train 2022–2024, validation 2025, test January–November 2026.

## Team

| Member | Role |
|---|---|
| R. D. Anggari | initial research idea, assisted with acquiring the ERA5 data, and contributed to writing the manuscript. |
| Jessica | developed the base implementation and contributed to writing the manuscript. |
| L. K. Devi | assisted with debugging and refactoring the code and contributed to writing the manuscript. |
| D. D. Rusli | reviewed the overall code, contributed to writing the manuscript, and was responsible for verifying the references and organizing the citation numbering. |

## Repository structure

```
fp-sml-firecast/
├── README.md
├── LICENSE                     # MIT
├── requirements.txt            # pinned package versions
├── .gitignore                  # keeps secrets, large data and checkpoints out of the repo
├── src/
│   └── FireCast code.ipynb     # the whole pipeline (Sections 0–13)
├── configs/
│   ├── paper.yaml              # switches and hyperparameters of the main design
│   └── ext.yaml                # switches of the post-hoc extension
├── results/
│   ├── README.md               # which file belongs to which table or figure
│   ├── paper/                  # result tables and figures, MODE = "paper"
│   └── ext/                    # result tables and Fig. 7, MODE = "ext"
└── paper/
    └── FP_SML_Kel3_paper.pdf
```

Raw data, embeddings, predictions, and model checkpoints are not in this repository. Data and predictions are hosted as
Kaggle datasets (see [Data](#data)); model checkpoints are not saved, because every table is rebuilt from the saved
predictions.

## Quick start: reproduce every table and figure without training

This path trains no model. It restores the saved predictions and rebuilds every result table and figure.

1. Open [kaggle.com/code](https://www.kaggle.com/code) → **New Notebook** → **File → Import Notebook** → upload
   `src/firecast_fp_sml.ipynb`.
   The original code with an output can also be accessed in https://www.kaggle.com/code/tmjessica/fp-sml-en
3. In the right panel set **Accelerator: None** (or GPU T4 x2) and **Internet: On**.
4. **Add Input** → add these three Kaggle datasets:
   - `dataset-fire-forecast`: grid, ERA5, Sentinel-2 statistics, VIIRS, RGB GeoTIFFs
   - `firecast-embeddings`: `embeddings_npz.zip`
   - `firecast-outputs`: saved outputs (`predictions/`, `predictions_B/`, `predictions_ext/`, `dataset_final.csv`, `emb_final.npy`)
5. Leave the **SWITCHES** cell (Section 0) at its defaults (`configs/paper.yaml`):

   ```python
   RUN_ERA5_DOWNLOAD = False
   RUN_GEE = False
   EXTRACT_EMB = "auto"
   USE_SAVED_PRED = True
   MODE = "paper"
   ```

6. Click **Run All**. This writes Tables V–VIII and Figs. 2–6.
7. Download `/kaggle/working/fp_sml_outputs.zip` (link under the last cell) and copy its contents to `results/paper/`.
8. Set `MODE = "ext"` (`configs/ext.yaml`), click **Run All** again, and copy the outputs to `results/ext/`.
   This writes Table IX and Fig. 7.

Section 8-0 copies all saved `pred_*.csv` files from Input. Section 8d then skips every model whose predictions match
`dataset_final.csv`, so no model is retrained.

## Full reproduction: train all models

1. Follow steps 1–3 above, but **do not** add `firecast-outputs`, and set **Accelerator: GPU T4 x2**.
2. Run All with the default switches (`MODE = "paper"`). This trains 13 models × 3 seeds (42, 123, 2026).
   One run took 17–95 s on 2× Tesla T4.
3. Copy the outputs to `results/paper/`. For the post-hoc extension (paper Section V-G, Table IX, Fig. 7), set
   `MODE = "ext"` (`configs/ext.yaml`), Run All again, and copy the outputs to `results/ext/`.
   The extension predictions go to `predictions_ext/`. All 40 extension runs took 28 minutes.

> **Warning:** the result tables (`results_*.csv`) are written to the same folder in both modes. Download
> `fp_sml_outputs.zip` after the `"paper"` run **before** starting the `"ext"` run, or run the extension in a separate
> Kaggle session.

## Rebuilding the raw data (optional)

You only need this to recreate the inputs of `dataset-fire-forecast`.

| Step | Switch | Requirement |
|---|---|---|
| ERA5 download (Section 3) | `RUN_ERA5_DOWNLOAD = True` | Kaggle secret `CDS_KEY` with your Copernicus CDS API key |
| Sentinel-2 export (Section 5) | `RUN_GEE = True` | Kaggle secret `PROJECT_ID` with a Google Earth Engine project registered for non-commercial use |
| RemoteCLIP extraction (Section 6) | `EXTRACT_EMB = "auto"`, no embedding dataset in Input | GPU; runs only for weeks without an embedding |

Add secrets under **Add-ons → Secrets** in the Kaggle editor. **Never write keys in the notebook or commit them to this
repository.** `.gitignore` already excludes `.cdsapirc`, `.env`, and `kaggle.json`.

## Data

| Source | Use | Access | Reference |
|---|---|---|---|
| ERA5 hourly single levels | Weather inputs | Copernicus Climate Data Store | doi:10.24381/cds.adbb2d47 |
| VIIRS NOAA-20 375 m active fire | Risk labels | NASA FIRMS | doi:10.5067/FIRMS/VIIRS/VJ114IMGT_NRT.002 |
| Sentinel-2 L2A (harmonized) | Indices and RGB patches | Google Earth Engine, `COPERNICUS/S2_SR_HARMONIZED` | doi:10.5270/S2_-znk9xsj |
| RemoteCLIP ViT-B/32 | Frozen image encoder | Hugging Face `chendelong/RemoteCLIP` (`RemoteCLIP-ViT-B-32.pt`) | Liu et al., IEEE TGRS 2024 |
| GADM | East Kalimantan boundary for the grid | `kaltim_grid.shp` in `dataset-fire-forecast` | gadm.org |

Kaggle datasets used by the notebook:

- `Dataset_Fire_Forecast`: https://www.kaggle.com/datasets/tmjessica/dataset-fire-forecast
  This dataset stored in https://github.com/jessica157/firecast-east-kalimantan/tree/main and used as the main input for the dataset.
  Use this data so you don't have to download it from scratch and to speed up the training process (the training log also stored here)
- `SENTINEL2_RGB_Datasets` : https://www.kaggle.com/datasets/tmjessica/sentinel2-rgb-datasets
  Since the file is very large (about 3–4 GB) it’s easier to upload it and turn it into a dataset on Kaggle. 

The data in the datasets obtained from :
- VIIRS : https://firms.modaps.eosdis.nasa.gov/download/
- ERA5 : https://cds.climate.copernicus.eu/datasets/reanalysis-era5-single-levels?tab=download
- Sentinel2 : https://developers.google.com/earth-engine/datasets/catalog/sentinel-2 

## Environment

Tested on a Kaggle notebook: Python 3.13, PyTorch 2.11.0 (CUDA 13.0), 2× Tesla T4, 4 vCPUs, 31 GB RAM.
The notebook writes the exact hardware and software versions to `env_info.json` (Section 8a-env). -> env_info stored in the results
`requirements.txt` lists the pinned versions recorded there.

To pin every package in your own session, run this in a Kaggle cell:

```python
!pip freeze | grep -iE "^(torch|numpy|pandas|scikit-learn|open.clip.torch|coral.pytorch|xgboost|xarray|geopandas|rasterio|earthengine-api|cdsapi|netcdf4|dask|shapely|geemap|huggingface.hub|matplotlib)==" > requirements.txt
```

The notebook installs what Kaggle lacks with `pip install` at the top of Sections 0, 6, and 8.

## Notebook outline and how to reproduce each table and figure

| Section | Content | Main output |
|---|---|---|
| 0–1 | Setup, switches, Input file index | – |
| 2 | 0.25° grid, 164 cells | – |
| 3 | ERA5 → weekly values per cell | `era5_weekly.csv` |
| 4 | VIIRS → five levels (training-year quartiles) | `labels_weekly.csv`, `level_thresholds.csv` |
| 5 | Sentinel-2 in GEE | `s2_stats_*.csv`, `rgb_*.tif` |
| 6 | RemoteCLIP embeddings | `embeddings/emb_*.npz` |
| 7 | Merge and alignment checks | `dataset_final.csv`, `emb_final.npy` |
| 8 | Training of all models | `predictions/pred_{ID}_seed{seed}.csv` |
| 9 | Result tables and block bootstrap | `results_*.csv` |
| 10 | Validation year, confusion matrices | `results_validation_*.csv` |
| 11 | Scenario B | `results_scenario_AB.csv` |
| 12 | Figures | `figures/*.png` |
| 13 | Package outputs | `fp_sml_outputs.zip` |

After Run All (with the switches given), each paper item is written to `/kaggle/working/SML/FP/data/`:

| Paper | Switch | Notebook output |
|---|---|---|
| Table II (samples per level) | `paper` | printed in Section 8 |
| Table IV (descriptive statistics) | `paper` | printed in Sections 3 and 7 |
| Table V (test performance) | `paper` | `results_table_performance.csv` |
| Table VI (block bootstrap) | `paper` | `results_bootstrap_M1.csv` |
| Table VII (precision and recall per level) | `paper` | printed in Section 10, per seed (the paper averages three seeds) |
| Table VIII (scenario A vs B) | `paper` | `results_scenario_AB.csv` |
| Table IX (post-hoc extension) | `ext` | `results_table_performance.csv` |
| Fig. 2, 3, 4 | `paper` | `figures/F2_hotspot_weekly.png`, `figures/F5_era5_fire.png`, `figures/F9_confusion.png` |
| Fig. 5 (cloud bins) | `paper` | `figures/F8_cloud_bins.png`, `results_table_cloud.csv`, `results_bootstrap_bins.csv` |
| Fig. 6 | `paper` | `figures/F11_test_timeseries.png` |
| Fig. 7 | `ext` (needs `predictions/` and `predictions_ext/`) | `figures/F11b_test_timeseries.png` |

Fig. 1 (framework diagram) was drawn separately.

Model IDs: the notebook uses `E5` for M1 (main model), `E4` for A1 (softmax), and `E1`–`E3` for S1–S3. All other IDs
(B0–B3, A2–A6) match the paper.

## Seeds, hardware, and reproducibility notes

- Seeds 42, 123, and 2026 are fixed for Python, NumPy, and PyTorch, and cuDNN runs in deterministic mode. The block
  bootstrap uses seed 2026.
- Hardware: Kaggle notebook with 2× NVIDIA Tesla T4, 4 vCPUs (Intel Xeon 2.0 GHz), 31 GB RAM. One training run took
  17–95 s; the 40 runs of the extension took 28 minutes.
- Level thresholds, standardization, and imputation means come from the training years only.
- The test split (2026) is used once.
- All intermediate files are saved, so every table and figure can be rebuilt without retraining.

## License

Code is released under the MIT License (see `LICENSE`). The data keep the licences of their providers (Copernicus,
NASA FIRMS, Google Earth Engine terms of use).

## Citation

```
R. D. Anggari, Jessica, L. K. Devi, and D. D. Rusli, "Week-Ahead Ordinal Forest and Land Fire Risk
Forecasting in East Kalimantan," SML Final Project, Department of Statistics, Institut Teknologi
Sepuluh Nopember, 2026.
```
