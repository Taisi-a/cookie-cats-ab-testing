# Cookie Cats — A/B Testing & Product Analytics

Исследование влияния переноса первого игрового ограничения с 30-го на 40-й уровень на удержание пользователей.

`Python` · `Pandas` · `SciPy` · `Statsmodels` · `Jupyter`

## Визуальный отчёт

![Experiment overview](reports/visual/01_overview.png)

![Statistical evidence](reports/visual/02_evidence-2.png)

![Product decision](reports/visual/03_decision.png)

## Результаты

| Метрика | Gate 30 | Gate 40 |
|---|---:|---:|
| Игроки | 44 700 | 45 489 |
| D1 retention | 44,82% | 44,23% |
| D7 retention | 19,02% | 18,20% |

Разница D7 (B − A): −0,82 п.п., 95% ДИ [−1,33; −0,31] п.п., номинальное p=0,00155. При предполагаемом сплите 50/50 выявлен SRM (p=0,00861). Поэтому причинный вывод преждевременен: рекомендуется сохранить текущую механику до проверки назначения групп и полноты данных.

![Retention](reports/figures/retention.png)
![Treatment effect](reports/figures/effect_ci.png)

## Методология

- Проверка качества данных и SRM.
- Z-тест пропорций, интервалы Newcombe, bootstrap.
- Анализ вовлечённости, тест Манна — Уитни и чувствительность к выбросу.
- MDE и оценка мощности для планирования экспериментов.
- Продуктовое решение с учётом ограничений.

[Ноутбук с результатами](notebooks/cookie_cats_analysis.ipynb)

## Воспроизведение

Скачайте [датасет](https://www.kaggle.com/datasets/mursideyarkin/mobile-games-ab-testing-cookie-cats) в data/raw/cookie_cats.csv. Из корня проекта:

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
jupyter notebook notebooks/cookie_cats_analysis.ipynb
```

D7 выбрана ретроспективно. Исходный протокол, фактическая пропорция назначения, монетизация и достижение ограничения неизвестны.
