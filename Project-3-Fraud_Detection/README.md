# Mobile money fraud detection with XGBoost

I compared Random Forest and XGBoost on synthetic [PaySim transactions](https://www.kaggle.com/datasets/ealaxi/paysim1). The [executed notebook](Financial_Fraud_Detection.ipynb) includes the class distribution, sampling experiments, feature ablation, precision-recall curves and confusion matrices.

## Results

XGBoost achieved **0.9594 average precision** using scikit-learn’s `average_precision_score`. Raising the decision threshold reduced the number of legitimate transactions flagged as fraud.

| Threshold | False positives | Precision |
| --- | ---: | ---: |
| 0.50 | 1,176 | 57.50% |
| 0.8465 | 105 | 93.23% |

At the selected threshold, the model detected 1,446 of 1,643 fraud cases (88.01% recall). The notebook used the same split to choose and assess this threshold. These figures describe the tuning run. A deployment decision would require independent evaluation and a cost model for missed fraud and false alarms.

## Reproduce the experiment

Use Python 3.11. Download the PaySim CSV separately and place it beside the notebook as `AIML Dataset.csv`. The notebook reads this exact filename.

```bash
git clone https://github.com/ssargsyann/SyntecXHub-Internship-Projects.git
cd SyntecXHub-Internship-Projects/Project-3-Fraud_Detection
python -m venv .venv
source .venv/bin/activate
python -c "import tomllib, subprocess, sys; p=tomllib.load(open('pyproject.toml','rb'))['project']; subprocess.check_call([sys.executable, '-m', 'pip', 'install', *p['dependencies'], *p['optional-dependencies']['notebook']])"
python -m notebook Financial_Fraud_Detection.ipynb
```

For Windows PowerShell, use `.\.venv\Scripts\Activate.ps1` to activate the environment. The install command reads the pinned dependencies directly from [pyproject.toml](pyproject.toml).

Run the cells in order. The final cells write `fraud_detection_xgb.pkl` locally and define `predict_fraud` for example transactions.

[More projects by Sargis Sargsyan](https://github.com/ssargsyann) · [Internship overview](../README.md)
