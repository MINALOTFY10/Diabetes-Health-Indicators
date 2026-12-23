# Diabetes Health Indicators

A machine learning project that predicts whether someone has diabetes or prediabetes from 21 health and lifestyle answers, such as blood pressure, BMI, age and general health.

## Data

`diabetes_binary_health_indicators_BRFSS2015.csv` has 253,680 answers from the 2015 BRFSS, a yearly health survey in the United States. About 14% of the people in it have diabetes or prediabetes.

## Results

That imbalance is the hard part. A model can reach 86% accuracy by almost always answering "no", so recall matters more: of the people who have diabetes, how many does the model find? Balancing the classes with SMOTE improved it a lot.

| Model | Accuracy | Recall | Accuracy with SMOTE | Recall with SMOTE |
|---|--:|--:|--:|--:|
| Decision tree | 86.3% | 13.0% | 81.3% | 82.4% |
| Linear SVM | 85.7% | 8.3% | 73.1% | 65.8% |
| Logistic regression | 86.1% | 15.9% | 75.2% | 78.0% |
| K-nearest neighbours | 84.7% | 18.9% | 82.7% | 97.8% |
| Voting (tree, logistic, SVM) | 86.3% | 9.4% | 79.0% | 87.8% |

The SMOTE scores are optimistic. The data was balanced before it was split, so the test set contains generated rows too.

## Run it

Everything is in one notebook, `Ai project/last.ipynb`.

```bash
git clone https://github.com/MINALOTFY10/Diabetes-Health-Indicators.git
cd "Diabetes-Health-Indicators/Ai project"
pip install notebook pandas numpy matplotlib seaborn scikit-learn imbalanced-learn featurewiz
jupyter notebook last.ipynb
```

## Team

[Mina Lotfy](https://github.com/MINALOTFY10), [Fatma Mahmoud Badr](https://github.com/FatmaMahmoudBadr) and [Mary Saad](https://github.com/Marysaadjousef)
