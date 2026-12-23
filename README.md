# Machine learning practice

**English** · [Русский](README.ru.md) · [Notebook templates](templates/README.md) · [Data setup](data/README.md)

A collection of 14 Python notebooks on supervised learning. The exercises start with small NumPy implementations, compare them with scikit-learn and examine the mistakes models make. The notebooks are in Russian.

**A short tour.** Start with [gradient descent](01_linear_regression/gradient_descent.ipynb) to see how parameters change during training. Open [decision trees](05_decision_trees/decision_tree.ipynb) to follow a split from the Gini criterion to a fitted model. Finish with [feature engineering](07_feature_engineering/feature_engineering.ipynb) to see why a feature must be available at prediction time. These three examples run without Kaggle files.

## Topics

| Topic | What the notebooks examine | Notebooks |
|---|---|---|
| 01 · Linear regression | Gradient descent, scaling, residuals and MAE | [NumPy implementation](01_linear_regression/gradient_descent.ipynb) · [California Housing](01_linear_regression/regression_workflow.ipynb) |
| 02 · Logistic regression | Log loss, the ROC curve and decision thresholds | [Training loop](02_logistic_regression/logistic_regression.ipynb) · [Wisconsin classification](02_logistic_regression/breast_cancer_wisconsin.ipynb) |
| 03 · Nearest neighbors | Distances, voting, regression and choice of k | [Implementation](03_knn/knn.ipynb) · [Wine classification](03_knn/knn_wine.ipynb) |
| 04 · Naive Bayes | Bernoulli, multinomial and Gaussian likelihoods | [Three models](04_naive_bayes/naive_bayes.ipynb) · [Iris](04_naive_bayes/nb_iris.ipynb) |
| 05 · Decision trees | Split criteria, permutation importance and leaf limits | [Tree splits](05_decision_trees/decision_tree.ipynb) · [Melbourne Housing](05_decision_trees/melbourne_housing.ipynb) |
| 06 · Ensembles | Bagging, boosting, voting and stacking | [Ensembles](06_ensembles_and_boosting/ensembles.ipynb) · [Melbourne random forest](06_ensembles_and_boosting/random_forest.ipynb) |
| 07 · Feature engineering | Baselines, target encoding, time-aware features and selection within CV | [Baseline](07_feature_engineering/breast_cancer.ipynb) · [Feature experiments](07_feature_engineering/feature_engineering.ipynb) |

## Start a new experiment

Copy the [classification](templates/classification_template.ipynb) or [regression](templates/regression_template.ipynb) template and its [preprocessing helpers](templates/ml_tools.py). Both templates compare a dummy model with a baseline, inspect out-of-fold errors and evaluate a feature on fixed folds. Model tuning and final holdout evaluation are optional. See the [template guide](templates/README.md).

The full Titanic model comparison is a separate project, [titanic-survival-prediction](https://github.com/maxkirbaba/titanic-survival-prediction). The [original experiment and results](https://github.com/maxkirbaba/machine-learning-practice/pull/1) document why logistic regression was retained after testing a PyTorch network.

## Run locally

From the repository root on Linux with Python 3.13, create a virtual environment and install the dependencies.

```bash
python3.13 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
```

Open a notebook in VS Code with the Jupyter extension. Choose the `.venv` kernel and run all cells from the top. Each notebook starts independently. Use the repository root or the notebook folder as the working directory.

Most lessons generate their own examples or use built-in datasets. California Housing downloads on first use. The two Melbourne exercises and the default template examples use local CSVs. See [data sources and file paths](data/README.md).
