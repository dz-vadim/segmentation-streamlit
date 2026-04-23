# 🎓 Student Segmentation & Recommendation System

Інтерактивний веб-додаток для сегментації студентів на основі їх навчальних показників з використанням машинного навчання (K-Means кластеризація).

## Опис проєкту

Цей проєкт аналізує дані студентів (години навчання, кількість проєктів, оцінки) та автоматично групує їх у кластери для надання персоналізованих рекомендацій щодо покращення навчання.

## Функціональність

- Генерація синтетичних даних студентів
- Exploratory Data Analysis (EDA)
- K-Means кластеризація студентів
- Інтерактивна візуалізація через Streamlit
- Персоналізовані рекомендації для кожного кластера
- Аналіз нових студентів у реальному часі

## Структура проєкту

```
segmentation-streamlit/
├── app.py                      # Streamlit веб-додаток
├── main.py                     # Основний скрипт генерації та аналізу
├── eda_segmentation.py         # EDA та сегментація
├── src/
│   ├── generate_data.py        # Генерація даних
│   ├── load_data.py            # Завантаження CSV
│   ├── basic_stats.py          # Базова статистика
│   └── analysis.py             # Аналіз даних
├── analysis/
│   ├── segmentation.py         # K-Means кластеризація
│   ├── recommendation.py       # Генерація рекомендацій
│   ├── eda_basic.py            # Базовий EDA
│   ├── eda_advanced.py         # Розширений EDA
│   └── eda_visual.py           # Візуалізація
├── challenges/
│   └── challenge.py            # Додаткові завдання
└── data/
    ├── raw/                    # Сирі дані
    └── processed/              # Оброблені дані
```

## Встановлення

1. Клонуйте репозиторій:
```bash
git clone <repository-url>
cd segmentation-streamlit
```

2. Створіть віртуальне середовище:
```bash
python -m venv .venv
source .venv/bin/activate  # Linux/Mac
# або
.venv\Scripts\activate     # Windows
```

3. Встановіть залежності:
```bash
pip install -r requirments.txt
```

## Використання

### Генерація даних та базовий аналіз

```bash
python main.py
```

### EDA та сегментація

```bash
python eda_segmentation.py
```

### Запуск веб-додатку

```bash
streamlit run app.py
```

Додаток буде доступний за адресою: `http://localhost:8501`

## Технології

- **Python 3.x**
- **Pandas** - обробка даних
- **Scikit-learn** - машинне навчання (K-Means, StandardScaler)
- **Matplotlib & Seaborn** - візуалізація
- **Streamlit** - веб-інтерфейс
- **Faker** - генерація синтетичних даних

## Кластери студентів

Система виділяє 3 кластери:

- **Low** - студенти з низькою ефективністю
- **Medium** - студенти з середньою ефективністю
- **High** - студенти з високою ефективністю

Для кожного кластера генеруються персоналізовані рекомендації.
