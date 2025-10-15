## Всем привет! 👋
## Мои навыки 
1. Основы Python
   - Работа с массивами
   - Работа с CSV
   - Flask
3. Понимание HTML/CSS
## Расписание на неделю
 
| День недели   | Занятие                     | Время     | 
|---------------|-----------------------------|-----------| 
| Понедельник   | Лекция по алгоритмам        | 10:00     | 
| Вторник       | Практика по Python          | 14:00     | 
| Среда         | Свободный день              | —         | 
| Четверг       | Лабораторная по БД          | 16:00     | 
| Пятница       | Семинар по английскому      | 12:00     | 

## Пример кода на Python
```Python
app = Flask(__name__)

def read_file(file_path):
    """Чтение CSV файла"""
    return pd.read_csv(file_path, encoding='utf-8')

def get_sales_data(dataset, year):
    """Выручка по городам за конкретный год с учетом штата"""
    year_data = dataset[dataset['order_date'].str[:4] == year].copy()
    # Группируем по городу и штату вместе
    result = year_data.groupby(['city', 'state'], as_index=False).agg(
        count=('order_date', 'count'), 
        sales=('sales', 'sum')
    )
    # Создаем объединенное название "Город, Штат"
    result['city_state'] = result['city'] + ', ' + result['state']
    return result.sort_values('sales', ascending=False)    
```
<!--
**lizapython/lizapython** is a ✨ _special_ ✨ repository because its `README.md` (this file) appears on your GitHub profile.

Here are some ideas to get you started:

- 🔭 I’m currently working on ...
- 🌱 I’m currently learning ...
- 👯 I’m looking to collaborate on ...
- 🤔 I’m looking for help with ...
- 💬 Ask me about ...
- 📫 How to reach me: ...
- 😄 Pronouns: ...
- ⚡ Fun fact: ...
-->
