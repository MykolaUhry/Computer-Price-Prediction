# Computer Price Analysis and Prediction (2025)

**Автор:** Угринюк Микола  
**Дисципліна:** Data Science with Python  
**Тип:** Open-Ended Project

## Мета
З’ясувати, які характеристики комп’ютерів пов’язані з ціною, та побудувати модель її прогнозування. Результат орієнтований на покупців і продавців техніки.

Джерело: paperxd, *Computer Prices 2025*, Kaggle, 2025: https://www.kaggle.com/competitions/computer-prices-2025. В архіві використано надані користувачем файли конкурсу. Валюту та метод збору у доступному описі не зазначено; ціни подано в одиницях датасету. Конкурс завершився 31.12.2025; локальні результати не є результатом Kaggle leaderboard.

## Основні результати

- 100 000 навчальних записів, 50 000 записів для прогнозування.
- 0 пропусків і 0 повних дублікатів; після підготовки — 30 ознак моделі.
- Медіанна ціна: 1 863,99 одиниці датасету.
- Найсильніші з досліджених числових зв’язків з ціною: клас GPU (r = 0,763), клас CPU (r = 0,759), RAM (r = 0,759).

### Порівняння моделей (16 000 валідаційних записів)

| Модель | MAE ↓ | RMSE ↓ | R² ↑ |
|---|---:|---:|---:|
| Baseline | 462,93 | 584,09 | ≈ 0,000 |
| Ridge Regression | **146,74** | **227,75** | **0,848** |
| Random Forest | 167,80 | 250,35 | 0,816 |

Найкраща модель — **Ridge Regression**. На окремих 20 000 контрольних записах після перенавчання: MAE = **145,21**, RMSE = **204,99**, R² = **0,873**. R² не є відсотком точних прогнозів.

![Ціна та клас компонентів](charts/03_component_tiers.png)

![Порівняння моделей](charts/07_model_comparison.png)

**Практичний висновок:** порівнювати спочатку клас процесора, відеокарти та обсяг RAM, а потім бренд. Модель дає орієнтир, а не гарантію актуальної ринкової ціни.

## Структура

- [`analysis.ipynb`](analysis.ipynb) — усі чотири етапи в одному ноутбуці зі збереженими результатами.
- [`data/`](data/) — оригінальні та очищені CSV у локальній копії.
- [`charts/`](charts/) — 8 PNG-графіків.
- [`results/`](results/) — метрики, звіти та детальні прогнози у локальній копії.
- [`presentation/Presentation.pptx`](presentation/Presentation.pptx) — 10 слайдів.
- [`presentation/Speech.docx`](presentation/Speech.docx) — текст виступу.
- [`reports/Defense.md`](reports/Defense.md) — підготовка до захисту.
- `requirements.txt` — залежності Python.

## Як запустити (Windows, PowerShell, VS Code)
Відкрийте у VS Code корінь проєкту, де лежить `analysis.ipynb`. Потрібні розширення Microsoft Python і Jupyter. Запуск перевірено на Python 3.13.12.

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe -m ipykernel install --sys-prefix --name python3 --display-name "Python 3.13 (.venv)"
```

У VS Code відкрийте `analysis.ipynb` і виберіть **Select Kernel → Python Environments → .venv**, потім натисніть **Run All**. Якщо вже вибрано інше ядро, натисніть його назву, а далі **Select Another Kernel**. Для запуску Jupyter у браузері виконайте `.\.venv\Scripts\python.exe -m notebook` з кореня проєкту. Ноутбук містить збережені результати. Random Forest може потребувати кількох хвилин залежно від ПК.

Перевірені версії бібліотек — pandas 3.1.2, numpy 2.5.5, matplotlib 3.11.2, scikit-learn 1.9.1, scipy 1.18.1, ipykernel 7.4.0. Метрики можуть дещо відрізнятися між середовищами.

## GitHub
Створіть порожній репозиторій `computer-price-prediction` у власному акаунті. Не публікуйте дані конкурсу без перевірки дозволу на їх поширення: `.gitignore` за замовчуванням виключає CSV у `data/` та детальні прогнози. У збережених виводах ноутбука є приклади окремих рядків. Перед публікацією звірте правила конкурсу щодо таких прикладів або видаліть ці виводи в публічній копії. Для відтворення завантажте три вихідні CSV з Kaggle та покладіть у `data/`. У PowerShell у корені проєкту:

```powershell
git init
git add .
git commit -m "Complete computer price analysis project"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/computer-price-prediction.git
git push -u origin main
```

Замініть YOUR_USERNAME своїм логіном. Реальний репозиторій створюється у вашому акаунті; адресу потрібно вставити в таблицю викладача після push.

## Обмеження
Датасет історичний, репрезентативність і походження не підтверджені. Кореляції не встановлюють причинність. Випадковий контрольний поділ не вимірює прогноз на майбутні роки. Для застосування в реальному магазині потрібні актуальні незалежні ціни.
