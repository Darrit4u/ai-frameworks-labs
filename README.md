# Лабораторные работы по фреймворкам ИИ

## Лабораторная № 1. Метод ближайших соседей

В ноутбуке сравниваются базовые и подобранные по кросс-валидации модели KNN из sklearn и собственная реализация на NumPy. Метрики рассчитаны на отложенных тестовых выборках. [Ноутбук с результатами](lab01_knn.ipynb)

| Задача | Данные | Целевая переменная | Метрика |
|---|---|---|---|
| Классификация | Phoneme | Тип гласного, носовой или ротовой | macro-F1 |
| Регрессия | SAT and GPA | Средний балл за первый курс (`fy_gpa`) | MAE |

Данные для классификации взяты из PMLB, данные для регрессии подготовлены OpenIntro и загружаются из зеркала Rdatasets. [Phoneme](https://github.com/EpistasisLab/pmlb/tree/master/datasets/phoneme), [SAT and GPA](https://www.openintro.org/data/index.php?data=satgpa), [Rdatasets](https://vincentarelbundock.github.io/Rdatasets/doc/openintro/satgpa.html)

### Результаты на тесте

| Датасет и метрика | sklearn, базовая | sklearn, по CV | NumPy, базовая | NumPy, по CV |
|---|---:|---:|---:|---:|
| Phoneme, macro-F1 ↑ | 0,825944 | 0,834150 | 0,825944 | 0,834150 |
| SAT and GPA, MAE ↓ | 0,526640 | 0,492630 | 0,527750 | 0,491784 |

## Лабораторная № 2. Логистическая и линейная регрессия

Логистическая регрессия классифицирует гласные в Phoneme. Линейная регрессия прогнозирует средний балл за первый курс в SAT and GPA. Для обеих задач сравниваются sklearn и реализация на NumPy с базовыми и подобранными на CV настройками. Разбиения и метрики совпадают с первой работой. [Ноутбук с результатами](lab02_regression.ipynb)

### Результаты на тесте

| Датасет и метрика | sklearn, базовая | sklearn, по CV | NumPy, базовая | NumPy, по CV |
|---|---:|---:|---:|---:|
| Phoneme, macro-F1 ↑ | 0,653028 | 0,755411 | 0,653028 | 0,755411 |
| SAT and GPA, MAE ↓ | 0,485567 | 0,484818 | 0,485567 | 0,484818 |

## Лабораторная № 3. Решающие деревья

Дерево классификации различает типы гласных в Phoneme. Дерево регрессии предсказывает средний балл за первый курс в SAT and GPA. Сравниваются sklearn и собственный CART на NumPy с базовыми и подобранными на CV ограничениями. [Ноутбук с результатами](lab03_decision_trees.ipynb)

### Результаты на тесте

| Датасет и метрика | sklearn, базовая | sklearn, по CV | NumPy, базовая | NumPy, по CV |
|---|---:|---:|---:|---:|
| Phoneme, macro-F1 ↑ | 0,853540 | 0,847968 | 0,855828 | 0,854680 |
| SAT and GPA, MAE ↓ | 0,633625 | 0,506967 | 0,620275 | 0,506967 |

## Лабораторная № 4. Случайный лес

На Phoneme лес классифицирует тип гласного, на SAT and GPA прогнозирует средний балл за первый курс. В sklearn и в реализации на NumPy сравниваются леса из 100 деревьев с базовыми и подобранными на CV параметрами. [Ноутбук с результатами](lab04_random_forest.ipynb)

### Результаты на тесте

| Датасет и метрика | sklearn, базовый | sklearn, по CV | NumPy, базовый | NumPy, по CV |
|---|---:|---:|---:|---:|
| Phoneme, macro-F1 ↑ | 0,868254 | 0,880846 | 0,871341 | 0,868520 |
| SAT and GPA, MAE ↓ | 0,528710 | 0,498957 | 0,521638 | 0,500897 |

## Лабораторная № 5. Градиентный бустинг

Градиентный бустинг классифицирует типы гласных в Phoneme и прогнозирует средний балл за первый курс в SAT and GPA. Сравниваются базовые и подобранные по CV модели sklearn и NumPy. [Ноутбук с результатами](lab05_gradient_boosting.ipynb)

### Результаты на тесте

| Датасет и метрика | sklearn, базовый | sklearn, по CV | NumPy, базовый | NumPy, по CV |
|---|---:|---:|---:|---:|
| Phoneme, macro-F1 ↑ | 0,813958 | 0,851252 | 0,813958 | 0,853540 |
| SAT and GPA, MAE ↓ | 0,508410 | 0,497519 | 0,508548 | 0,497519 |

## Итоги работ № 1–5

Итоговый ноутбук собирает 40 сохранённых тестовых оценок из пяти лабораторных и сравнивает модели по macro-F1 и MAE. Запускайте его после лабораторных, чтобы он прочитал их актуальные результаты. [Сравнение моделей](summary_labs_01_05.ipynb)

## Запуск

Для запуска нужны Python, NumPy, pandas, scikit-learn и Jupyter с ядром Python. Результаты получены на Python 3.10.11 и scikit-learn 1.7.2. Выполните все ячейки в Jupyter или запустите из корня репозитория с установленным `nbconvert`.

```powershell
python -m nbconvert --to notebook --execute --inplace lab01_knn.ipynb
python -m nbconvert --to notebook --execute --inplace lab02_regression.ipynb
python -m nbconvert --to notebook --execute --inplace lab03_decision_trees.ipynb
python -m nbconvert --to notebook --execute --inplace lab04_random_forest.ipynb
python -m nbconvert --to notebook --execute --inplace lab05_gradient_boosting.ipynb
python -m nbconvert --to notebook --execute --inplace summary_labs_01_05.ipynb
```

При обычном запуске лабораторные ноутбуки загружают данные из интернета. Для запуска с локальными копиями сохраните оба файла в одной папке и укажите путь к ней. [phoneme.tsv.gz](https://media.githubusercontent.com/media/EpistasisLab/pmlb/master/datasets/phoneme/phoneme.tsv.gz), [satgpa.csv](https://raw.githubusercontent.com/vincentarelbundock/Rdatasets/master/csv/openintro/satgpa.csv)

```powershell
$env:LAB01_DATA_DIR = 'C:/path/to/data'
python -m nbconvert --to notebook --execute --inplace lab01_knn.ipynb
python -m nbconvert --to notebook --execute --inplace lab02_regression.ipynb
python -m nbconvert --to notebook --execute --inplace lab03_decision_trees.ipynb
python -m nbconvert --to notebook --execute --inplace lab04_random_forest.ipynb
python -m nbconvert --to notebook --execute --inplace lab05_gradient_boosting.ipynb
python -m nbconvert --to notebook --execute --inplace summary_labs_01_05.ipynb
```
