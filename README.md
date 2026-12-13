# Parkinson's Disease Detection

Detects Parkinson's disease from voice measurements. A learning project, not a diagnostic tool.

## How it works

- Data: `Data/parkinsons.csv` (195 recordings, 22 features)
- Model: support vector machine with a linear kernel

## Result

87% accuracy on a held-out 20% test split (39 recordings).

## Run it

```bash
pip install pandas numpy scikit-learn matplotlib seaborn jupyter
jupyter notebook "parkinsons.ipynb"
```
