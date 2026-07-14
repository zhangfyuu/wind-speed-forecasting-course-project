# Wind Speed Time-Series Forecasting

Course project for wind-speed forecasting using multilevel (10 m, 50 m, and 100 m) meteorological sensor data.

## Contents

- `1.ipynb` — complete, runnable analysis and model-training notebook.
- `data/` — raw sensor files and the merged dataset used by the notebook.
- `models/` — saved preprocessing objects and trained `.pth` model checkpoints.
- `results/` — model metrics and diagnostic result tables.
- `img/` — figures used in the experimental report.

## Tasks and models

The notebook covers single-step prediction and multi-step prediction with 8-hour history windows for 1-hour and 16-hour horizons. It compares Linear Regression, LSTM, Transformer, and XGBoost, and reports MSE, RMSE, MAE, and R².

## Reproducibility

Open and run `1.ipynb` from the project root. The supplied data, saved model files, result tables, and figures are included for reproducibility.
