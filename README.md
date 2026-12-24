# BML - Bayesian Machine Learning 1.2

**Developed by Dr. Nazmul Haque**

A desktop tool that runs statistical and machine-learning models next to their Bayesian (MCMC) versions, for regression and classification.

## Install on Windows 10 or 11 (64 bit)

1. Unzip the folder to a place you can write to, for example `Documents\BML`. Avoid folders synchronised by OneDrive.
2. Double-click `install_windows.bat`. If Python 3.10 to 3.14 is missing, it offers to download it into the BML folder. No administrator rights are needed.
3. Start with the desktop shortcut or `run_bml.bat`.

| File | Purpose |
|---|---|
| `install_windows.bat` | installs everything, runs the self-check, makes the shortcut |
| `run_bml.bat` | starts BML |
| `run_bml_debug.bat` | starts BML with messages visible, if something goes wrong |
| `run_selftest.bat` | 132 checks; with `--full` also simulation-based calibration (about 30 minutes) |
| `install_optional.bat` | readers for SPSS, Parquet and old `.xls` files |
| `make_offline_package.bat` | collects the packages for a computer without internet |

Linux / macOS: `python3 -m venv .venv && .venv/bin/pip install -r requirements.txt && .venv/bin/python run_bml.py`

## Pages

1 Data, 2 Statistics, 3 Design (target, predictors, how much data), 4 Models, 5 Tuning (hyperparameter search, 12 techniques), 6 Compare,
7 Robustness (repeated splits, training size, sensitivity), 8 Convergence and posterior predictive checks, 9 Explain (ranking, Shapley values), 10 Architecture,
11 Run everything (all models with all optimizers and samplers), 12 Predict and export (all rows with X, Y and predictions), 13 Report, 14 Diagnostics, 15 Manual (F1).

## New in 1.2

- Tuning page: base and Bayesian models, 12 search techniques, editable ranges, choice of criterion, folds and repeats, nested cross-validation, importance of the settings.
- Export of the whole data set (X and Y) with predictions, intervals, residuals or class probabilities of every model, as Excel or CSV.
- Repeated random splits with the corrected resampled t-test, sensitivity to any setting, posterior predictive checks, external validation, prediction of single cases.
- TPE and CMA-ES added to the optimizers of the Models and Run everything pages.
- Corrected: with a whole-groups split, the hyperparameter search of base models now keeps groups together in its folds. Results of tuned models on such designs can differ from 1.1.
- Session files of 1.0 and 1.1 can still be opened.

## Code

| Folder | Content |
|---|---|
| `bml/seeds` | the three original programs, unmodified |
| `bml/models` | all models; `registry.py` lists every pair with parameters and references |
| `bml/core` | data, statistics, MCMC, optimizers, scores, tuning, robustness, export, Shapley values, figures, report, diagnostics, calibration |
| `bml/gui` | the interface |
| `examples` | five open data sets |
| `tests/gui_flow.py` | drives the window through two complete analyses |

To add a model: write a base class (`fit`, `predict_out`) and a Bayesian class (`chain`, `eval_draw`), then add one `Spec` to `registry.py`. It then appears on every page,
in the report, the manual and the self-check.

## Developer and seal

BML is developed by Dr. Nazmul Haque. The name is part of a signed record (`bml/credit.json`) that also lists a fingerprint of every program file. If the name or any program file is changed, BML refuses to start. After a legitimate change the developer seals the program again with his private key, which is not in this folder.
