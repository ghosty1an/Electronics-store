
# Анализ пользовательской активности и метрик удержания для магазина электроники

### Это учебный проект, на котором проводилсь оттачивание хард-скиллов и продуктового мышления.
### Данное исследование направлено на изучение поведения пользователей, расчет ключевых продуктовых метрик (Retention, Churn, ARPU) и оценку эффективности различных каналов привлечения.

### Описание данных
| Столбец  	| Описание                                             	|
|----------	|------------------------------------------------------	|
| order_id 	| Уникальный идентификатор заказа                      	|
| user_id  	| Уникальный идентификатор пользователя                	|
| date     	| Дата оформления заказа                               	|
| platform 	| Платформа, с который был оформлен заказ (web/mobile) 	|
| category 	| Категория товара                                     	|
| revenue  	| Доход магазина с заказа                              	|
### Используемый стек
Язык: Python (Pandas, NumPy, Datetime)

Визуализация: Matplotlib, Seaborn.

Инструменты: Jupyter Notebook.

### Основные этапы работы
Предобработка данных: так как датасет искусственный, чистка данных от пропусков и неправильных значений не понадобилась.

EDA (Исследовательский анализ): изучение распределения чеков, сегментация по каналам, визуализация нескольких метрик.

Расчет метрик: написание функций для расчета Retention и Churn.

Когортный анализ: визуализация через Heatmap.

### Ключевые выводы
Retention: "Удержание второго месяца составляет 11%, при этом канал *web* показывает себя на 5% лучше канала *mobile*
Средний чек: Канал *web* демонстрирует самый высокий средний чек и наименьший Churn Rate.
Рекомендации: Проведение A/B теста онбординга, т.к. спад Renetion на 89% - очень плохой показатель. 

### Как запустить
git clone [ссылка]

pip install -r requirements.txt

jupyter notebook

# In English


# User Activity & Retention Analysis for Electronics E-commerce

### This is a portfolio project focused on developing analytical hard skills and product-driven thinking.
### The study explores user behavior, calculates key product metrics (Retention, Churn, ARPU), and evaluates the performance of different acquisition channels.

### Data Dictionary
| Column  	| Description                                             	|
|----------	|------------------------------------------------------	|
| order_id 	| Unique identifier of the order                      	|
| user_id  	| Unique identifier of the user            	|
| date     	| Order placement date          	|
| platform 	| Platform used for the order (Web / Mobile) 	|
| category 	| Product category                             	|
| revenue  	| Store revenue generated from the order                        	|
### Tech Stack
Language: Python (Pandas, NumPy, Datetime)

Visualization: Matplotlib, Seaborn

Tools: Jupyter Notebook

### Project Workflow
Data Preprocessing: Since the dataset is synthetic, it did not require extensive cleaning for missing or incorrect values.

Exploratory Data Analysis (EDA): Analyzed order value distribution, segmented data by platform, and visualized core metrics.

Metrics Calculation: Developed custom functions to calculate Retention and Churn Rates.

Cohort Analysis: Visualized user retention dynamics using Heatmaps.

### Key Insights
Retention: Month 2 Retention stands at 11%. Notably, the *Web* platform performs 5% better than *Mobile*.

Average Order Value (AOV): The *Web* platform demonstrates the highest AOV and the lowest Churn Rate.

Recommendations: A critical 89% drop in Retention suggests a need for an A/B test on the onboarding process to improve early-stage engagement.

### How To Run
git clone [repository-link]

pip install -r requirements.txt

jupyter notebook

