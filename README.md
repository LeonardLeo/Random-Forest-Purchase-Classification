# Random Forest Classification

An ensemble of 100 decision trees classifies customer purchases from age and estimated salary. The trees use entropy-based splitting and combine their predictions to determine the final class.

## Data and evaluation

The included `Social_Network_Ads.csv` contains 400 records. Age and estimated salary are the inputs; `Purchased` is the binary target.

The data is split into 300 training and 100 test observations using a stratified split. The tree-based model operates directly on the numerical features without scaling. Ten-fold stratified cross-validation uses only the training set. The held-out test set is used to report accuracy, error rate, purchase-class precision and recall, and the confusion matrix.

## Usage

```bash
python -m pip install -r requirements.txt
python "random forest/Random Forest Classifier.py"
```

The scripts print evaluation metrics and display training and test decision regions in the original feature units.

Run `python -m unittest -v` to check the evaluation and plots.
