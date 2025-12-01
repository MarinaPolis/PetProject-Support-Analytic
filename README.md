## 🚀 Operational Excellence: Customer Support Optimization Case Study (Tableau, Python)

This repository contains the full analysis and visualization files for a comprehensive operational audit of a major online marketplace's customer support division (Retail/Wholesale).

---

## 🇺🇦 Український Підсумок | Ukrainian Summary

### 1. 🎯 Постановка задачі 

Провести аналіз роботи відділу підтримки (Retail та Wholesale), який зіткнувся зі скаргами, для підвищення якості обслуговування.

**Ключові цілі (SLAs) для відділу:** Середній час відповіді – 15 хвилин; Максимальний час очікування – 45 хвилин.

#### **🛠️ Інструменти та Методи**
* **Data Validation:** Python (NumPy, Pandas) для перевірки чистоти та валідності даних, пошуку логічних помилок.
* **Візуалізація та Аналіз:** Tableau Public для динамічного дослідження, ідентифікації аномалій та побудови дашбордів.

---

### 2. 🔬 Деталізовані Висновки за Результатами Аналізу

| Категорія | Ключові Висновки | Підтвердження (Дані) |
| :--- | :--- | :--- |
| **Якість Даних** | Виявлено критичний період технічних збоїв (близько 21-28 жовтня), який був виключений з подальшого аналізу. **Логічних помилок** (наприклад, початок обробки раніше запиту) **не знайдено**. | Відсутні дані: 4 дні у даті запиту та 8 днів у датах початку/завершення обробки. Час очікування досягав $\approx 2000$ годин. |
| **Ефективність** | Відділ підтримки **не відповідає** очікуванням менеджменту. Критичний час очікування у Wholesale-команді. | Середній час відповіді < 5 хвилин (OK), але Медіана часу очікування Retail: **50-60 хвилин**; Wholesale: **60-70 годин**. |
| **Причина (Навантаження)** | Кількість запитів **різко зросла** після 22 листопада, тоді як середня кількість модераторів **залишилася незмінною** (7 осіб). | Сплеск навантаження Wholesale: **у 7,42 рази** (з $\approx 63$ до $\approx 468$ запитів/день); Retail: **у 2,07 рази**. |
| **Причина (Графік)** | Графік роботи Wholesale команди **не відповідає** піковому навантаженню. | Пікові запити Wholesale: **ніч/ранок (00:00 – 10:00)**. Робочий день починається о 7:00, що спричиняє накопичення беклогу. |
| **Ефективність Агентів**| Виявлено модераторів із високою ефективністю (99 запитів/день), що вимагає додаткового аналізу щодо складності їхніх завдань. | Модератор-188 (Wholesale) обробив 3746 запитів (99/день). |

---

### 3. 💡 Рекомендації для Оптимізації

1.  **Штат:** Необхідно **суттєво збільшити штат модераторів**, особливо для команди Wholesale, щоб ліквідувати накопичений беклог та забезпечити обробку запитів вчасно.
2.  **Графік Wholesale:** **Змінити графік** та запровадити **нічні/ранкові зміни** (з 00:00 до 10:00) для синхронізації з піковими годинами та обробки запитів у режимі реального часу.
3.  **Графік Retail:** **Оптимізувати графік** на вихідних (враховуючи сезонність) та перенаправити вивільнені ресурси на покриття пікових годин у будні або в команду Wholesale.
4.  **Моніторинг:** Слід **продовжувати моніторинг**, оскільки лінія тренду кількості запитів для Wholesale **спадає** після сплеску. Якщо спад продовжиться, це може зменшити потребу в надлишковому наймі.
5.  **Об'єднання Команд:** **Відкласти** це питання. Пріоритет — збільшення пропускної здатності. Об'єднання може призвести до зниження фокусу та додаткового часу на навчання.

---
---

## 🇬🇧 English Summary | English Summary

### 1. 🎯 Project Goal and Methodology

To analyze the performance of a Customer Support department (Retail and Wholesale) to improve service quality.

**Key SLAs:** 15 minutes Average Response Time; 45 minutes Max Wait Time.

#### **🛠️ Tools and Methods**
* **Data Validation:** Python (NumPy, Pandas) was used for data cleaning, confirming validity and checking for logical errors.
* **Visualization & Analysis:** Tableau Public for dynamic analysis, anomaly detection, and dashboard construction.

---

### 2. 🔬 Detailed Analysis Findings

| Category | Key Findings | Data Evidence |
| :--- | :--- | :--- |
| **Data Quality** | A critical technical failure period (around Oct 21-28) was identified and excluded from subsequent analysis. **No logical errors** (e.g., start time before request time) were found. | Missing data: 4 days in request dates, 8 days in start/finish dates. Waiting time reached $\approx 2000$ hours. |
| **Performance Gap** | The Support department is **failing** to meet management expectations. Wholesale waiting time is critical. | Average response time < 5 minutes (OK), but Retail Median Wait Time: **50-60 minutes**; Wholesale Median Wait Time: **60-70 hours**. |
| **Root Cause (Load)** | Request volume **spiked sharply** after November 22nd, while the average moderator count **remained static** (7 people). | Wholesale load increase: **7.42x** (from $\approx 63$ to $\approx 468$ reqs/day); Retail increase: **2.07x**. |
| **Root Cause (Schedule)** | The Wholesale team's schedule **does not align** with peak demand. | Wholesale peak demand: **Night/Morning (00:00 – 10:00)**. The workday starts at 7:00 AM, leading to backlog accumulation. |
| **Agent Efficiency**| Highly efficient moderators were identified (99 requests/day), suggesting a need for task complexity review. | Moderator-188 (Wholesale) processed 3746 requests (99/day). |

---

### 3. 💡 Recommendations for Optimization

1.  **Staffing:** **Significantly increase the moderator staff**, especially for the Wholesale team, to clear the accumulated backlog and ensure timely processing.
2.  **Wholesale Scheduling:** **Implement night/early morning shifts** (00:00 – 10:00) to align with peak demand hours and allow for real-time processing.
3.  **Retail Scheduling:** **Optimize the weekend schedule** (due to lower load/seasonality) and reallocate these resources to cover weekday peaks or reinforce the Wholesale team.
4.  **Monitoring:** **Continue monitoring** the request volume trend, as Wholesale's volume is currently **declining** post-spike, which may mitigate the need for excessive hiring.
5.  **Team Consolidation:** **Postpone** this decision. The priority is throughput and stability. Merging teams risks reduced focus and requires additional cross-training time.

---

### 🔗 Project Resources

| Resource | Description |
| :--- | :--- |
| **Interactive Dashboard** | [**LINK TO YOUR TABLEAU PUBLIC DASHBOARD HERE**] | Live visualization of performance metrics (Wait Time, Load, Scheduling). |
| **Analysis Scripts** | [**LINK TO YOUR /ANALYSIS\_SCRIPTS FOLDER**] | Python/SQL code used for data cleaning and metric calculation. |
| **Visualizations** | [**LINK TO YOUR /VISUALIZATIONS FOLDER**] | Static images of all key charts used in the analysis. |