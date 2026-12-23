# Data for the exercises

[Русский](README.ru.md) · [All topics](../README.md)

Download only the dataset needed by your notebook. Unzip it and place the indicated CSV under `data/`. The two templates both use a file named `train.csv`, so keep the subfolders separate. The paths below start at the repository root.

| Source | Local file | Used by |
|---|---|---|
| [Melbourne Housing Snapshot](https://www.kaggle.com/datasets/dansbecker/melbourne-housing-snapshot) | `data/melbourne/melb_data.csv` | Tree and forest regression examples |
| [Titanic](https://www.kaggle.com/competitions/titanic/data) | `data/titanic/train.csv` | Classification template |
| [House Prices](https://www.kaggle.com/competitions/house-prices-advanced-regression-techniques/data) | `data/housing_prices/train.csv` | Regression template |

Follow Kaggle's sign-in and competition instructions if prompted. For your own CSV, edit the settings in the first code cell of the chosen template. Local dataset files are ignored by Git.

The California Housing notebook uses `fetch_california_housing()`. The first run needs internet access unless scikit-learn has cached the data.
