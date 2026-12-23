# Данные для упражнений

[English](README.md) · [Все темы](../README.ru.md)

Скачайте только тот набор, который нужен выбранному ноутбуку. Распакуйте архив и поместите CSV в соответствующий подкаталог `data/`. У примеров из двух шаблонов имена файлов совпадают, поэтому важны названия папок. Пути указаны от корня проекта.

| Источник | Локальный файл | Где используется |
|---|---|---|
| [Melbourne Housing Snapshot](https://www.kaggle.com/datasets/dansbecker/melbourne-housing-snapshot) | `data/melbourne/melb_data.csv` | Дерево и случайный лес для регрессии |
| [Titanic](https://www.kaggle.com/competitions/titanic/data) | `data/titanic/train.csv` | Шаблон классификации |
| [House Prices](https://www.kaggle.com/competitions/house-prices-advanced-regression-techniques/data) | `data/housing_prices/train.csv` | Шаблон регрессии |

Если потребуется, войдите на Kaggle и следуйте инструкциям соревнования. Для своего CSV измените настройки в первой ячейке с кодом выбранного шаблона. Git игнорирует локальные файлы с данными.

Ноутбук California Housing использует `fetch_california_housing()`. Для первой загрузки нужен интернет, если в кеше scikit-learn ещё нет данных.
