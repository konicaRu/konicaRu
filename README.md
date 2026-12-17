<p align="center">
  <img src="./assets/readme/hero.svg" width="100%"
       alt="Дмитрий Кочетов — продуктовый аналитик и аналитик данных. От гипотезы до продакшена: A/B-тесты, продуктовые метрики, BI, RAG/LLM. В активном поиске работы. +10% конверсии в оплату, −18% негативных отзывов о поиске, +8% выручки за квартал.">
</p>

<p align="center">
  <img src="./assets/readme/stack.svg" width="100%"
       alt="Стек. SQL: PostgreSQL, MySQL, ClickHouse. Excel и BI: Excel, Power BI (DAX), DataLens, Grafana, Redash. Python: pandas, numpy, scikit-learn, statsmodels, plotly. Методы: A/B-тесты, RFM, когорты, юнит-экономика, финмодели. AI и LLM: RAG, локальные LLM (Qwen), LLM-разметка текстов. ИИ-агенты: Claude Code, Codex, MCP.">
</p>

<p align="center">
  <a href="mailto:dimkochetow@gmail.com"><img src="https://img.shields.io/badge/Email-dimkochetow%40gmail.com-555?logo=gmail&logoColor=white" alt="Email"></a>
  <a href="https://t.me/konica_f1"><img src="https://img.shields.io/badge/Telegram-konica__f1-26A5E4?logo=telegram&logoColor=white" alt="Telegram"></a>
  <a href="https://www.linkedin.com/in/dimkochetov/"><img src="https://img.shields.io/badge/LinkedIn-dimkochetov-0A66C2?logo=linkedin&logoColor=white" alt="LinkedIn"></a>
</p>

<p align="center">
  <img src="./assets/readme/overview.svg" width="100%"
       alt="Бизнес-результаты: +10% конверсии в оплату, +6% конверсии, ~9% сегмента «на грани оттока» вернули к активности, −18% негативных отзывов о поиске, +8% выручки за квартал. Строю с ИИ-агентами: Vacancy Digest, Local RAG, Interview Trainer, Telegram-бот напоминаний, F1 Predict.">
</p>

<p align="center">
  <b>Проекты:</b>
  <a href="https://github.com/konicaRu/vacancy-digest">Vacancy Digest</a> ·
  <a href="https://github.com/konicaRu/a3_product_759_RAG_public">Local RAG</a> ·
  <a href="https://github.com/konicaRu/sobes_voice">Interview Trainer</a> ·
  <a href="https://github.com/konicaRu/tg_reminder_bot">Telegram-бот напоминаний</a> ·
  <a href="https://github.com/konicaRu/f1-predict">F1 Predict</a>
  <br>
  <b>Кейсы с цифрами:</b> <a href="CASES.md">CASES.md</a>
</p>

---

## Кейсы: задача → результат

Опыт: банковская аналитика (Power BI/DAX, KPI в реальном времени), продуктовая аналитика B2B-платформы (A/B-тесты, RFM, когорты, финмодели тарифов), финтех (юнит-экономика, geo-аналитика, ML-прогноз потенциала). Название кейса — ссылка на подробный разбор.

| Кейс |
| --- |
| **[+10% конверсии в оплату — A/B-тест напоминаний о долге](CASES.md#case-1)**<br>Гипотеза: многие должники не неплатёжеспособны, а просто забывают. Сегментировал базу по глубине просрочки и поведению, тестовая группа получала напоминания через банк. 2 800 человек в каждой группе, рост относительно контроля. Результат лёг в основу запуска продукта. |
| **[+6% конверсии в оплату — ABCD-тест страниц поставщика](CASES.md#case-2)**<br>Четыре версии интерфейса одновременно, мониторинг в Grafana. Новая версия сократила путь от первого визита до оплаты на 2 дня — её раскатили на всю аудиторию. Тест командный, мой вклад — анализ и мониторинг. |
| **[~9% «уходящих» клиентов вернулись к активности — RFM-сегментация](CASES.md#case-3)**<br>Пять сегментов от «чемпионов» до «потерянных». Сегмент «на грани оттока» — 12% базы; точечные коммуникации вернули около 9% из него за квартал. |
| **[−18% негативных отзывов — LLM-разметка 36 тыс. отзывов о поиске](CASES.md#case-4)**<br>Локальные модели (Qwen, DeepSeek) разметили тональность и темы за полгода, топ-3 жалобы ушли в разработку. После доработок доля негатива снизилась на 18% за квартал. |
| **[Прогноз +10%, факт +8% выручки — финмодель нового тарифа](CASES.md#case-5)**<br>Модель на статистике оплат за 2 года. Прогноз на квартал +10%, после запуска фактический прирост +8% — модель признали рабочей для тарифных решений. |
| **[Локальная RAG-система по базе знаний компании](CASES.md#case-6)**<br>Confluence → эмбеддинги → двухэтапный отбор → ответ LLM со ссылками на источники; данные не покидают контур. Прототип: ~1300 документов, ответ за 5–20 секунд, пилот на ~50 коллег. |
| **[До 15–20% прироста валовой прибыли — карта регионов + ML-прогноз](CASES.md#case-7)**<br>Сопоставил плотность населения с покрытием и проникновением, добавил ML-прогноз потенциала. Выделил 10 регионов с высоким потенциалом — по предварительной оценке. |

---

## Проекты с ИИ-агентами

Ставлю задачу ИИ-агентам (Claude Code, Codex), задаю критерии готовности и проверяю результат тестами и метриками. Название проекта — ссылка на репозиторий.

| Проект |
| --- |
| **[Vacancy Digest — ежедневный пайплайн данных](https://github.com/konicaRu/vacancy-digest)**<br>Каждое утро обходит 25+ источников — Telegram-каналы, карьерные сайты, агрегаторы, LinkedIn. Нормализует и убирает дубли, отбирает вакансии по правилам и локальной LLM, присылает письмо утром и вечером. История в SQLite, 295 автотестов.<br>**Стек:** Python · SQLite · Playwright · LM Studio |
| **[Local RAG Pipeline — поиск по документации компании](https://github.com/konicaRu/a3_product_759_RAG_public)**<br>Двухэтапный отбор (эмбеддинги + оценка LLM), реранкер, память диалога. Ни одного внешнего API-вызова: всё работает локально. ~1300 документов, ответ за 5–20 секунд. Анонимизированная версия рабочего прототипа.<br>**Стек:** Python · FastAPI · bge-m3 · Qwen2.5 · llama-cpp-python |
| **[Interview Trainer — голосовой тренажёр собеседований](https://github.com/konicaRu/sobes_voice)**<br>Задаёт вопрос голосом, распознаёт ответ, локальная LLM разбирает его по шкале 1–5. Оценку и итоговые цифры считает код, а не модель, — защита от галлюцинаций и завышенных оценок. Работает офлайн на RTX 3060.<br>**Стек:** Python · GigaAM · Silero · Qwen2.5 · LM Studio |
| **[Telegram-бот напоминаний — голосом и текстом](https://github.com/konicaRu/tg_reminder_bot)**<br>Пишешь или наговариваешь «завтра в 11 встреча» — в нужное время приходит сообщение. Голос распознаёт Whisper, простые фразы разбирают правила, сложные даты — LLM. Serverless, на бесплатных тарифах.<br>**Стек:** Deno / TypeScript · Supabase · Groq Whisper |
| **[F1 Predict — лига прогнозов на Формулу-1](https://github.com/konicaRu/f1-predict)**<br>Закрытая лига: участники прогнозируют гонки, система считает очки и шлёт уведомления в Telegram. Авторизация и права доступа на уровне базы, автоматизация через CI/CD.<br>**Стек:** React · Supabase (Postgres, Auth, RLS) · GitHub Actions |
| <p align="center"><b>Ещё небольшие инструменты</b></p> |
| **[Biathlon TV — расписание трансляций биатлона](https://github.com/konicaRu/tv_program_match)**<br>Собирает телепрограмму, обновляется дважды в день. [Открыть демо](https://konicaru.github.io/tv_program_match/) |
| **[A3 PDF Markdown — документы в Markdown](https://github.com/konicaRu/a3_pdf_markdown)**<br>Пакетная конвертация PDF, DOCX, PPTX, XLSX с OCR и vision-моделью для схем. |
| **[Cover Letter Prompt — промпт, который учится на замечаниях](https://github.com/konicaRu/cover-letter-prompt)**<br>Каждое замечание к письму превращается в атомарное правило промпта. |
| **[Поровну — делим счёт после поездки](https://github.com/konicaRu/porovnu_app)**<br>Считает, кто кому должен. [Открыть демо](https://konicaru.github.io/porovnu_app/) |
| **[Напоминалка о перерывах](https://github.com/konicaRu/webcam_sit_timer)**<br>Через 30 минут сидения напоминает размяться, во время созвонов молчит. |

---

<details>
<summary><b>Ранние проекты — Яндекс.Практикум</b> (Excel, Python, SQL, Tableau, ML — период обучения)</summary>
<br>

| №   | Проект | Что сделано | Навыки |
| --- | --- | --- | --- |
| 1   | [Рынок недвижимости Петербурга](https://nbviewer.jupyter.org/github/konicaRu/i_am_data_analyst/blob/master/2_project_research_data_analysis/2_project_flat_for_sale.ipynb) | Определил, какие параметры сильнее всего влияют на цену квартиры — для автоматической системы оценки | Python, Pandas, Matplotlib, EDA |
| 2   | [Тарифы телеком-оператора](https://nbviewer.jupyter.org/github/konicaRu/data_analyst/blob/master/3_project_statistical_analysis_data/3_project_telecom_tariff.ipynb) | Проверил статистическую разницу в выручке между тарифами, дал рекомендации отделу маркетинга | Python, Pandas, SciPy, проверка гипотез |
| 3   | [Продажи компьютерных игр, 1992–2016](https://nbviewer.jupyter.org/github/konicaRu/i_am_data_analyst/blob/master/4_complete_project_1/complete_project_1_computer%20games.ipynb) | Исследовал рынок игр для планирования рекламных кампаний и закупок | Python, Pandas, NumPy, EDA |
| 4   | [Юнит-экономика Яндекс.Афиши](https://nbviewer.jupyter.org/github/konicaRu/i_am_data_analyst/blob/master/6_project_analytics_in_yandex_afisha_3send/6_project%20_analytics_in_yandex_afisha_3send.ipynb) | Когортный анализ окупаемости клиентов — нашёл, где теряется конверсия на мобильных устройствах | Python, когортный анализ, юнит-экономика |
| 5   | [Приоритизация гипотез + A/B-тест](https://nbviewer.jupyter.org/github/konicaRu/i_am_data_analyst/blob/master/7_project_a_b_test_2_send/7_project%20_a_b_test_2_send.ipynb) | ICE/RICE-приоритизация гипотез роста выручки и анализ результатов A/B-теста интернет-магазина | Python, SciPy, A/B-тестирование |
| 6   | [Рынок общепита Москвы](https://nbviewer.jupyter.org/github/konicaRu/i_am_data_analyst/blob/master/8_project_public_catering_msk/8_project%20_public_catering_1send.ipynb) | Оценил перспективность формата кафе с роботами-официантами для презентации инвесторам | Python, Pandas, Plotly, Seaborn |
| 7   | [Воронка продаж в мобильном приложении](https://nbviewer.jupyter.org/github/konicaRu/i_am_data_analyst/blob/master/9_project_ab_test/9_together_in_git_ab_test.ipynb) | A/A/B-тест и анализ воронки продуктового стартапа: конверсия в оплату 47% | Python, событийная аналитика, A/B-тестирование |
| 8   | [Дашборд для Яндекс.Дзена](https://public.tableau.com/profile/dim6669#!/vizhome/10_project_ya_practik/Dashboard1) | Интерактивный дашборд по взаимодействиям с карточками статей с сортировкой по темам, времени, возрасту аудитории | Tableau, PostgreSQL, SQLAlchemy |
| 9   | [Отток клиентов фитнес-клуба (ML)](https://nbviewer.jupyter.org/github/konicaRu/i_am_data_analyst/blob/master/11_project_ML_fitness_club/11_ML_project_1_send.ipynb) | Прогноз вероятности оттока и кластеризация клиентских портретов | Python, scikit-learn, классификация, кластеризация |

Весь список с разбором — в [i_am_data_analyst](https://github.com/konicaRu/i_am_data_analyst).

- [my_learning_tracker](https://github.com/konicaRu/my_learning_tracker) — трекер пройденных курсов
- [data_structures_and_algorithms](https://github.com/konicaRu/data_structures_and_algorithms) — задачи по алгоритмам и структурам данных
- [Блог](https://konicaru.github.io) — заметки о процессе обучения

</details>

