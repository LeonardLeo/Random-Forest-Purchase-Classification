# Random Forest Classification

Customer purchase classification using an ensemble of 100 decision trees. The classifier combines tree predictions to distinguish purchase and non-purchase groups from age and estimated salary.

## Data and evaluation

The `Social_Network_Ads.csv` dataset contains 400 observations, split into 300 training and 100 test records. The target is `Purchased` (0 or 1).

Entropy-based splitting with a fixed random seed.

The script reports accuracy, error rate, class-0 precision and recall, and ten-fold cross-validation accuracy. Training and test decision regions are plotted with Matplotlib.

## Usage

```bash
python -m pip install numpy pandas matplotlib scikit-learn
cd "random forest"
python "Random Forest Regression.py"
```

*June 2022 | Machine learning fundamentals. The historical code standardises features before the split, so its evaluation is exploratory rather than an independent performance estimate.*
