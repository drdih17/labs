# lab5 — обработка числовых рядов

Небольшой учебный проект на Python: генерация числовых рядов, статистика,
скользящие средние и сохранение/загрузка данных.

## Возможности

- Генераторы рядов: `random`, `sine`, `trend`, `gauss`.
- Статистика: среднее, медиана, мода, размах, минимум и максимум.
- Скользящие средние: SMA, CMA, EMA, WMA.
- Реализации SMA через список и `collections.deque`, замер времени.
- Чтение и запись JSON, TXT и CSV.
- Командная строка (`main.py`) и тесты на `pytest`.

## Структура

```text
lab5/
├── main.py                      # CLI
├── num_series/
│   ├── generator.py             # генерация рядов
│   ├── stats.py                 # статистика
│   ├── moving_average.py        # SMA, CMA, EMA, WMA, benchmark
│   ├── moving_average_deque.py  # варианты через deque
│   ├── io_json.py               # JSON
│   └── io_file.py               # TXT, CSV, автоопределение формата
├── tests/                       # тесты pytest
├── conftest.py
├── pytest.ini
└── run_self_tests.py            # проверки без pytest
```

## Запуск

Нужен Python 3.9+.

```bash
cd lab5

# обычный запуск
python main.py --kind gauss --n 500 --window 10 --seed 42

# сохранить ряд в JSON
python main.py --kind sine --n 30 --save data/series.json

# загрузить ряд и посчитать статистику
python main.py --load data/series.json --window 5

# экспортировать ряд в CSV (i, value)
python main.py --kind trend --n 30 --export out.csv

# сравнить SMA на list и deque
python main.py --kind random --n 1000 --window 20 --benchmark
```

Основные аргументы:

| Аргумент | Назначение | По умолчанию |
|---|---|---|
| `--kind` | тип ряда: `random`, `sine`, `trend`, `gauss` | `sine` |
| `--n` | длина ряда | `20` |
| `--seed` | зерно генератора | `42` |
| `--window` | размер окна | `3` |
| `--alpha` | коэффициент EMA | `0.3` |
| `--load PATH` | загрузить ряд из файла | — |
| `--save PATH` | сохранить ряд в JSON | — |
| `--export PATH` | экспортировать ряд в CSV | — |
| `--benchmark` | замерить время SMA | выключено |

## Форматы файлов

- **JSON**: `{"meta": {...}, "data": [...]}` или просто список чисел.
- **TXT**: по одному числу на строку; пустые строки и строки с `#` пропускаются.
- **CSV/TSV**: числа через запятую, точку с запятой, пробел или табуляцию;
  первая нечисловая строка может быть заголовком.

## Тесты

```bash
python -m pytest
python run_self_tests.py
```

`pytest` запускает полный набор тестов, `run_self_tests.py` — автономные
проверки без внешних зависимостей.
