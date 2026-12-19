# Multi-Model Classification on Security Datasets

Semester project for Programming for AI (Python).
By Seerat Abbas (25F0801) and Ammar Haider (25F0052).

## Overview
We compare 4 classifier families on 3 binary security tasks:
| Dataset | Task | Rows |
|---|---|---|
| Web Page Phishing Detection | Phishing vs legitimate URL | 11,430 |
| Android Malware (Drebin-215) | Malware vs benign app | 15,036 |
| CSE-CIC-IDS2018 (2 daily files) | Benign vs attack flow | 2.1M (100k sample used) |

Models: Logistic Regression (with/without scaling), KNN (k=3, k=15),
Decision Tree (no limit, depth 5) and Random Forest (100 trees).

## Code structure (OOP)
- `DataSetManager`: load, inspect, clean, split, impute/scale/encode (fit on train only)
- `Visualizer`: EDA plots, confusion matrices, comparison charts -> `figures/`
- `ModelBenchmark`: trains and evaluates all models on the same split

## Results (F1-score)
| Model | Phishing | Android | IDS2018 |
|---|---|---|---|
| LogReg (scaled) | 0.937 | 0.935 | 0.9996 |
| KNN (k=3) | 0.936 | 0.927 | 0.9995 |
| Decision Tree (no limit) | 0.935 | 0.879 | 0.9996 |
| Random Forest | 0.959 | 0.949 | 1.000 |

Key findings: Random Forest was the best and most consistent model.
Unscaled Logistic Regression missed over half of the attacks on IDS2018
despite 90% accuracy. Unlimited decision trees overfit.

## Run it
pip install numpy pandas matplotlib seaborn scikit-learn
Download the datasets from Kaggle into `data/` and open `classification_project.ipynb`.

## Datasets
- Phishing: https://www.kaggle.com/datasets/shashwatwork/web-page-phishing-detection-dataset
- Android: https://www.kaggle.com/datasets/shashwatwork/android-malware-dataset-for-machine-learning
- IDS2018: https://www.kaggle.com/datasets/solarmainframe/ids-intrusion-csv
