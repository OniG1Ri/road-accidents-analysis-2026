# Дослідження дорожньо-транспортних пригод (2023–2024)

Курсова робота з дисципліни **«Мови програмування для аналізу даних»** (Тема 29).  
**Виконав:** Самойленко Сергій Вʼячеславович  
**Університет:** НУ «Полтавська політехніка імені Юрія Кондратюка»

## Мета проєкту
Розробити відтворюваний програмний проєкт для очищення, статистичного аналізу, візуалізації та інтерактивного дослідження даних про дорожньо-транспортні пригоди.

## Структура репозиторію
```text
course-project/
├── data/
│   ├── raw/                 # Вихідні файли (road_accidents_raw.csv, regions_info.csv)
│   └── processed/           # Очищений і збагачений датасет (road_accidents_clean.csv)
├── notebooks/
│   └── analysis.ipynb       # Основний Jupyter Notebook із повним циклом аналізу
├── results/
│   ├── figures/             # Побудовані графіки (PNG)
│   └── exports/             # Агреговані CSV-таблиці для звітів і Tableau
├── tableau/
│   └── TABLEAU_GUIDE.md     # Інструкція для збірки дашборда в Tableau Public
├── requirements.txt         # Залежності Python
├── .gitignore
└── README.md
```

## Технології
Python 3.11+, Pandas, NumPy, Matplotlib, Seaborn, Jupyter Notebook, Tableau Public.

## Інструкція із запуску
```bash
pip install -r requirements.txt
jupyter notebook notebooks/analysis.ipynb
```
