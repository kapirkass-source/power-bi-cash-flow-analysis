# Cash Flow Analysis | Анализ денежных потоков

[English](#english) · [Русский](#русский)

## English

### Project overview
An interactive Power BI report developed as part of the IT Career Hub Data Analytics training program. The objective is to analyze cash inflows, outflows and net cash flow across years, months and account types.

**Tools:** Power BI Desktop, Power Query, DAX, CSV.

### Dashboard
![Cash Flow dashboard](cash_flow_screenshots/cash_flow_dashboard.png)

The report includes KPI cards, a waterfall chart, a donut chart, monthly trends, an account-level matrix with conditional formatting, year filters and a metric switcher.

### Key findings
Reported figures for 2016–2020:

| Metric | Value |
|---|---:|
| Cash inflows | €116,202,233 |
| Cash outflows | €112,436,691 |
| Net cash flow | €3,765,542 |

- 2018 shows negative net cash flow of approximately €230,000.
- 2019 shows the highest annual net cash flow, approximately €1.77 million.
- Cash accounts account for approximately 87.3% of total net cash flow.

Net cash flow is not equivalent to accounting profit. These findings describe the displayed report; the underlying calculations have not been independently audited.

### Data model
![Data model](cash_flow_screenshots/cash_flow_data_model.png)

The star-schema model includes the Transactions fact table, four dimensions (banks, Cashflow_category, Suppliers and Calendar), one-to-many relationships, a dedicated DAX measures table and a disconnected metric selector.

### Files and instructions
- [Power BI report](cash_flow.pbix)
- [Source datasets and documentation](data/)
- [Report screenshots](cash_flow_screenshots/)

Download the PBIX file and open it in Power BI Desktop. To refresh the data, download the CSV files and update the source paths in Power Query if necessary.

Source data was provided by IT Career Hub for training and publication was authorized by the school.

---

## Русский

### О проекте
Интерактивный отчёт Power BI, выполненный в рамках обучения аналитике данных в IT Career Hub. Цель проекта — анализ поступлений, выбытий и чистого денежного потока в разрезе годов, месяцев и видов счетов.

**Инструменты:** Power BI Desktop, Power Query, DAX, CSV.

### Дашборд
[Посмотреть дашборд](cash_flow_screenshots/cash_flow_dashboard.png)

Отчёт включает карточки KPI, каскадную и кольцевую диаграммы, динамику денежных потоков по месяцам, матрицу с условным форматированием, фильтры по годам и переключатель показателей.

### Основные результаты
Показатели отчёта за 2016–2020 гг.:

| Показатель | Значение |
|---|---:|
| Поступления | 116 202 233 € |
| Выбытия | 112 436 691 € |
| Чистый денежный поток | 3 765 542 € |

- В 2018 году наблюдается отрицательный чистый денежный поток — около 230 тыс. евро.
- В 2019 году зафиксирован максимальный годовой чистый денежный поток — около 1,77 млн евро.
- На наличные денежные средства приходится около 87,3% общего чистого денежного потока.

Чистый денежный поток не равнозначен бухгалтерской прибыли. Выводы основаны на показателях отчёта; независимый аудит расчётов не проводился.

### Модель данных
[Посмотреть модель данных](cash_flow_screenshots/cash_flow_data_model.png)

Модель построена по схеме «звезда»: таблица фактов Transactions, четыре таблицы измерений (banks, Cashflow_category, Suppliers, Calendar), связи «один ко многим», отдельная таблица DAX-мер и несвязанная таблица переключения показателей.

### Файлы и запуск
- [Отчёт Power BI](cash_flow.pbix)
- [Исходные данные и их описание](data/)
- [Скриншоты](cash_flow_screenshots/)

Скачайте PBIX и откройте его в Power BI Desktop. Для обновления данных скачайте CSV-файлы и при необходимости измените пути к источникам в Power Query.

Исходные данные предоставлены IT Career Hub в рамках обучения. Публикация разрешена школой.
