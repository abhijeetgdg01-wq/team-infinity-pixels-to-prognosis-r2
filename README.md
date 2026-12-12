# team-infinity-pixels-to-prognosis-r2
# Pixels to Prognosis — Round 2 (Team Infinity)

Repository for the **Pixels to Prognosis** Round 2 submission by **Team Infinity**.

## Competition Constraints & Setup
- **Trained from scratch:** No pretrained weights or external datasets used.
- **Compute budget:** Executed within the 9 T4 GPU-hour budget.
- **Validation & Post-processing:** 5-fold cross-validation (`folds_5.csv`) and post-processing configuration (`best_postproc.json`).

## Repository Contents
- `01_EDA_and_Split.ipynb` — Exploratory data analysis and fold splitting.
- `02_Preprocess_and_Train.ipynb` — Preprocessing and scratch model training pipeline.
- `03_Inference_and_submission.ipynb` — Inference, post-processing, and submission generation.
- `TEAM_INFINITY_logs.csv` — Training/experiment logs.
- `best_postproc.json` — Selected post-processing parameters.
- `dataset_meta.json` — Dataset metadata.
- `eda_stats.csv` — EDA summary statistics.
- `folds_5.csv` — Cross-validation fold split table.

> **Note:** Heavy artifacts such as model weights (`.pt`), test prediction archives (`.zip`), and `submission.csv` are not stored in GitHub and are kept in the Kaggle Dataset instead.

## Related Resources
- **Kaggle Dataset (Private):** `TEAM INFINITY Pixels to Prognosis R2` — `https://www.kaggle.com/datasets/abhijeetkumarpatra/team-infinity-pixels-to-prognosis-r2`
- **Kaggle Notebook:** `team-infinity-p2p-r2-inference` — `https://www.kaggle.com/code/abhijeetkumarpatra/team-infinity-p2p-r2-inference`
## Running Inference on a Folder of Cases
- Open `03_Inference_and_submission.ipynb` (or the Kaggle inference notebook `team-infinity-p2p-r2-inference`) and point the input directory/path to the folder of test cases.
- Ensure trained weights and post-processing configuration (`best_postproc.json`) are accessible in the environment.
- Run the notebook cells to generate segmentation masks, prediction archives, and `submission.csv`.
