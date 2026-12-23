# Templates for tabular learning

[Русский](README.ru.md) · [Practice index](../README.md) · [Example data](../data/README.md)

Choose [classification](classification_template.ipynb) for a binary target or [regression](regression_template.ipynb) for a continuous target. The two notebooks are in Russian and ship without saved output. Both use [ml_tools.py](ml_tools.py) for preprocessing, score comparisons and permutation importance.

## Run an example

Use the repository environment or install the smaller [template requirements](requirements.txt) with `python -m pip install -r templates/requirements.txt` from the repository root. Start the kernel in the repository root or this directory. The defaults use [Titanic](https://github.com/maxkirbaba/titanic-survival-prediction) for classification and House Prices for regression.

| Sections | Action | What to check |
|---|---|---|
| 1–3 | Load the data, choose a split and run a baseline | Compare a dummy predictor with logistic regression or Ridge |
| 4–5 | Inspect out-of-fold errors and try one feature | Compare score differences on the same folds |
| 6 | Test a forest and gradient boosting | Compare the effect of the feature within each model |
| 7 | Set `RUN_SEARCH = True` to tune parameters | Use the best feature set found for each algorithm |
| 8 | Keep `choice = None` until the final check | Set `choice = best_key` to evaluate the selected pipeline on the holdout |

## Use your own data

Copy the notebook, `ml_tools.py`, `requirements.txt` and `.gitignore` into a new directory. Put your CSV in its `data/` subfolder. Start the kernel in that directory. Set `CSV = Path("data/train.csv")` in the first code cell, then update the other settings.

| Setting | Meaning |
|---|---|
| `TARGET` | Column to predict |
| `ID` | Identifier to exclude, or `None` |
| `DROP` | Fields unavailable when the prediction is made, plus any unwanted columns |
| `GROUP` | Optional error-analysis column, independent of how folds are selected |
| `SCORING` | A scikit-learn scorer suited to the decision you need to make |

The supplied splits assume independent rows. For new customers, keep each customer in a single group at both holdout and cross-validation stages. For time series, hold out future observations, split the remaining rows chronologically and build validation predictions only for rows that have a training history.

## Compare one change at a time

Write down the hypothesis, change `add_feature` and compare the candidate against the same baseline. The example counts missing fields per row. For classification, consider a flag for passengers traveling alone. For regression, try a property's age at sale.

Accuracy is a proportion. Multiply a difference by 100 for percentage points. The regression example reports mean absolute error in dollars. Scikit-learn returns the negative score, and the comparison helper converts it back to a positive error. A positive gain always means an improvement.

Record the mean change, its direction on each fold and your decision. If the rows or splits change, recompute the baseline. Before sharing a project, restart the kernel and check that all cells run in order.
