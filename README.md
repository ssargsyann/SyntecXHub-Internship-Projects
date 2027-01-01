# SyntecXHub | Machine learning internship

I built four projects during my internship, from a linear regression model to a deployed movie recommender. Each folder contains its own setup instructions and dependencies.

**[Try Movie Match](https://movie-match-ssargsyann-2026.streamlit.app/) · [View the tests](https://github.com/ssargsyann/SyntecXHub-Internship-Projects/actions/workflows/ci.yml)**

## Projects and results

| Project | Approach | Recorded result |
| --- | --- | --- |
| [Movie Match](Project-4-Movie-Recommender/README.md) | TF-IDF and cosine similarity over genres, keywords and plot summaries | The Streamlit app recommends five films from a catalog of 4,803. |
| [Mobile money fraud](Project-3-Fraud_Detection/README.md) | Random Forest and XGBoost on synthetic PaySim transactions | XGBoost reached **0.9594 average precision**. The notebook also explores how changing the threshold affects false alarms. |
| [Spam filtering](Project-2-Spam-Detection/README.md) | TF-IDF with logistic regression and multinomial Naive Bayes | Logistic regression classified **98.07%** of 1,035 test emails correctly, compared with 95.17% for Naive Bayes. |
| [California housing](Project-1-House-Price-Prediction/README.md) | Linear regression on district-level housing data | The saved run reports **R² = 0.6488** for median house value. |

## Run Movie Match

Use Python 3.11 and a fresh virtual environment. The catalog is included. Recommendations work without a TMDb key, which is optional for posters.

```bash
git clone https://github.com/ssargsyann/SyntecXHub-Internship-Projects.git
cd SyntecXHub-Internship-Projects/Project-4-Movie-Recommender
python -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python -m pytest -q tests
python -m streamlit run app.py
```

On Windows PowerShell, replace the activation command with `.\.venv\Scripts\Activate.ps1`.

## Explore the notebooks

Open the saved outputs on GitHub or download the input files before rerunning. Put each CSV beside its notebook.

| Notebook | Required local file |
| --- | --- |
| [Housing](Project-1-House-Price-Prediction/house_price_prediction.ipynb) | `housing.csv` |
| [Spam](Project-2-Spam-Detection/NLP_Spam_Classifier.ipynb) | `spam_ham_dataset.csv` |
| [Fraud](Project-3-Fraud_Detection/Financial_Fraud_Detection.ipynb) | `AIML Dataset.csv` |

The fraud notebook selects a decision threshold on the evaluation split. Use a separate validation set for tuning and a fresh test set before drawing conclusions about the selected threshold.
