# Практика машинного обучения

[English](README.md) · **Русский** · [Шаблоны ноутбуков](templates/README.ru.md) · [Подготовка данных](data/README.ru.md)

14 учебных ноутбуков о машинном обучении с учителем. На небольших примерах разбираем алгоритмы на NumPy, сравниваем результаты со scikit-learn и исследуем ошибки моделей. Все ноутбуки на русском языке.

**С чего начать.** В [градиентном спуске](01_linear_regression/gradient_descent.ipynb) можно проследить, как меняются параметры модели. В [деревьях решений](05_decision_trees/decision_tree.ipynb) — пройти от вычисления критерия Джини до обучения дерева. В [работе с признаками](07_feature_engineering/feature_engineering.ipynb) — разобраться, как учитывать доступность данных на дату прогноза. Для этих трёх примеров файлы с Kaggle не нужны.

## Содержание

| Тема | Что изучаем | Ноутбуки |
|---|---|---|
| 01 · Линейная регрессия | Градиентный спуск, масштабирование, остатки и MAE | [Реализация на NumPy](01_linear_regression/gradient_descent.ipynb) · [Жильё в Калифорнии](01_linear_regression/regression_workflow.ipynb) |
| 02 · Логистическая регрессия | Логарифмические потери, ROC-кривая и порог классификации | [Цикл обучения](02_logistic_regression/logistic_regression.ipynb) · [Классификация на Wisconsin](02_logistic_regression/breast_cancer_wisconsin.ipynb) |
| 03 · Ближайшие соседи | Расстояния, голосование, регрессия и выбор числа соседей | [Реализация](03_knn/knn.ipynb) · [Классификация вин](03_knn/knn_wine.ipynb) |
| 04 · Наивный Байес | Бернуллиевская, мультиномиальная и гауссовская модели | [Три варианта](04_naive_bayes/naive_bayes.ipynb) · [Iris](04_naive_bayes/nb_iris.ipynb) |
| 05 · Деревья решений | Критерии разбиения, перестановочная важность и ограничение числа листьев | [Разбиения дерева](05_decision_trees/decision_tree.ipynb) · [Жильё в Мельбурне](05_decision_trees/melbourne_housing.ipynb) |
| 06 · Ансамбли | Бэггинг, бустинг, голосование и стекинг | [Ансамбли](06_ensembles_and_boosting/ensembles.ipynb) · [Случайный лес на данных Мельбурна](06_ensembles_and_boosting/random_forest.ipynb) |
| 07 · Работа с признаками | Кодирование по целевой переменной, признаки на дату прогноза и отбор внутри кросс-валидации | [Базовая модель](07_feature_engineering/breast_cancer.ipynb) · [Эксперименты с признаками](07_feature_engineering/feature_engineering.ipynb) |

## Быстрый старт для новой задачи

Скопируйте шаблон [классификации](templates/classification_template.ipynb) или [регрессии](templates/regression_template.ipynb) вместе с [функциями подготовки данных](templates/ml_tools.py). Шаблоны позволяют сравнить простую модель с константным прогнозом, разобрать ошибки на проверочных фолдах и проверить идею для нового признака. Поиск параметров и финальная проверка включаются отдельно. Подробнее в [инструкции к шаблонам](templates/README.ru.md).

Полное сравнение моделей на Titanic вынесено в самостоятельный проект [titanic-survival-prediction](https://github.com/maxkirbaba/titanic-survival-prediction/blob/main/README.ru.md). В [исходном Pull Request](https://github.com/maxkirbaba/machine-learning-practice/pull/1) видно, почему после проверки нейросети на PyTorch итоговой моделью осталась логистическая регрессия.

## Как запустить

В Linux с Python 3.13 выполните команды из корня репозитория.

```bash
python3.13 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
```

Откройте любой ноутбук в VS Code с расширением Jupyter, выберите ядро `.venv` и выполните ячейки сверху вниз. Каждый ноутбук запускается независимо. Рабочая папка ядра может быть корнем проекта или каталогом ноутбука.

Большинство примеров используют созданные в коде данные или встроенные наборы scikit-learn. California Housing загружается при первом запуске. Для двух задач по Мельбурну и примеров из шаблонов нужны локальные CSV. См. [источники и пути к файлам](data/README.ru.md).
