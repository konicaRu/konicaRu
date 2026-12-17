<p align="center">
  <img src="./assets/readme/hero.svg" width="100%"
       alt="Дмитрий Кочетов — продуктовый аналитик и аналитик данных. От гипотезы до продакшена: A/B-тесты, продуктовые метрики, BI, RAG/LLM. В активном поиске работы. +10% конверсии в оплату, −18% негативных отзывов о поиске, +8% выручки за квартал.">
</p>

<p align="center">
  <img src="./assets/readme/stack.svg" width="100%"
       alt="Стек. Данные и методы: Python, pandas, scikit-learn, SQL, A/B-тесты, RFM, когорты, юнит-экономика. BI: Power BI (DAX), Grafana, Redash, DataLens, plotly. AI и агенты: RAG, Ragas, LM Studio / Qwen, Claude Code, Codex, MCP.">
</p>

<p align="center">
  <a href="mailto:dimkochetow@gmail.com"><img src="https://img.shields.io/badge/Email-dimkochetow%40gmail.com-555?logo=gmail&logoColor=white" alt="Email"></a>
  <a href="https://t.me/konica_f1"><img src="https://img.shields.io/badge/Telegram-konica__f1-26A5E4?logo=telegram&logoColor=white" alt="Telegram"></a>
  <a href="https://www.linkedin.com/in/dimkochetov/"><img src="https://img.shields.io/badge/LinkedIn-dimkochetov-0A66C2?logo=linkedin&logoColor=white" alt="LinkedIn"></a>
</p>

<p align="center">
  <img src="./assets/readme/overview.svg" width="100%"
       alt="Бизнес-результаты: +10% конверсии в оплату, +6% конверсии, ~9% сегмента «на грани оттока» вернули к активности, −18% негативных отзывов о поиске, +8% выручки за квартал. Строю с ИИ-агентами: Vacancy Digest, Local RAG, RAG Testing, Interview Trainer, AI Agent Router.">
</p>

<p align="center">
  <b>Проекты:</b>
  <a href="https://github.com/konicaRu/vacancy-digest">Vacancy Digest</a> ·
  <a href="https://github.com/konicaRu/a3_product_759_RAG_public">Local RAG</a> ·
  <a href="https://github.com/konicaRu/rag_testing">RAG Testing</a> ·
  <a href="https://github.com/konicaRu/sobes_voice">Interview Trainer</a> ·
  <a href="https://github.com/konicaRu/ai_agent_router">AI Agent Router</a>
  <br>
  <b>Кейсы с цифрами:</b> <a href="CASES.md">CASES.md</a>
</p>

<details>
<summary><b>Все кейсы подробнее</b> — задача, решение, результат</summary>
<br>

| Задача | Результат |     |
| --- | --- | --- |
| A/B-тест напоминаний о долге: сегментировал должников по глубине просрочки и поведению, гипотеза — часть просто забывчивы | Конверсия в оплату **+10%**, легло в основу запуска продукта | [подробнее →](CASES.md#case-1) |
| ABCD-тест новых страниц поставщика (тест командный, мой вклад — анализ и мониторинг) | Конверсия в оплату **+6%**, путь до оплаты короче на 2 дня — раскатили на всю аудиторию | [подробнее →](CASES.md#case-2) |
| RFM-сегментация поставщиков (5 сегментов) + точечные коммуникации по сегменту «на грани оттока» — 12% базы | Около **9%** сегмента вернулись к активности за квартал | [подробнее →](CASES.md#case-3) |
| LLM-разметка тональности и тем 36 тыс. отзывов о поиске, топ-3 жалобы переданы в разработку | Доля негативных отзывов **−18%** за квартал после доработок | [подробнее →](CASES.md#case-4) |
| Финмодель нового тарифа на статистике оплат за 2 года | Прогноз **+10%** выручки за квартал, факт — **+8%** | [подробнее →](CASES.md#case-5) |
| Локальная RAG-система по базе знаний компании: Confluence → эмбеддинги → LLM с ссылками на источники | Прототип, пилот на ~50 коллег: быстрее онбординг и поиск информации | [подробнее →](CASES.md#case-6) |
| Карта поставщиков по регионам + ML-прогноз потенциала подключений | 10 регионов с высоким потенциалом: по предварительной оценке до **15–20%** прироста валовой прибыли | [подробнее →](CASES.md#case-7) |

Опыт: банковская аналитика (Power BI/DAX, KPI в реальном времени), продуктовая аналитика B2B-платформы (A/B-тесты, RFM, когорты, финмодели тарифов), финтех (юнит-экономика, geo-аналитика, ML-прогноз потенциала).

</details>

<details>
<summary><b>Все проекты подробнее</b> — что делает, как устроено, на чём</summary>
<br>

Ставлю задачу ИИ-агентам (Claude Code, Codex), задаю критерии готовности и проверяю результат тестами и метриками.

| Проект | Описание | Стек |
| --- | --- | --- |
| [Vacancy Digest](https://github.com/konicaRu/vacancy-digest) | Ежедневный пайплайн данных: 25+ источников (Telegram-каналы, карьерные сайты, агрегаторы, LinkedIn) → нормализация → дедупликация → отбор по правилам и локальной LLM → письмо утром и вечером. История в SQLite, 295 автотестов | Python · SQLite · Playwright · LM Studio |
| [Local RAG Pipeline](https://github.com/konicaRu/a3_product_759_RAG_public) | Поиск по внутренней технической документации: двухэтапный скоринг (embeddings + LLM-оценка), реранкер, память диалога, ни одного внешнего API-вызова. ~1300 документов, ответ за 5–20 сек. Анонимизированная демо-версия рабочего проекта | Python · FastAPI · bge-m3 · Qwen2.5 · llama-cpp-python |
| [RAG Testing](https://github.com/konicaRu/rag_testing) | Независимая оценка качества того же RAG: Golden Dataset через граф знаний и синтезаторы Ragas, адаптация промптов на русский, ручное утверждение вопросов | Python · Ragas · Jupyter · LM Studio |
| [Interview Trainer](https://github.com/konicaRu/sobes_voice) | Вопрос звучит вслух, ответ распознаётся, локальная LLM разбирает его по шкале 1–5. Оценку и итоговые цифры считает код, а не модель — защита от галлюцинаций. Работает офлайн на RTX 3060 | Python · GigaAM · Silero · Qwen2.5 · LM Studio |
| [AI Agent Router](https://github.com/konicaRu/ai_agent_router) | Правила + классификатор на локальной Qwen решают, кому отдать задачу — локальной модели, подписочному Codex или на диагностику; JSON с причиной решения, эскалации, бенчмарк точности | Python · uv · LM Studio · MCP · Kilo |
| [F1 Predict](https://github.com/konicaRu/f1-predict) | Закрытая лига прогнозов на гонки Формулы-1: расчёт очков, CI/CD, уведомления в Telegram | React · Supabase (Postgres, Auth, RLS) · GitHub Actions |
| [Biathlon TV](https://github.com/konicaRu/tv_program_match) · [демо](https://konicaru.github.io/tv_program_match/) | Расписание трансляций биатлона: сбор телепрограмм, автообновление дважды в день, мобильное приложение | Python · GitHub Actions · GitHub Pages · Playwright |
| [Telegram-бот напоминаний](https://github.com/konicaRu/tg_reminder_bot) | «Завтра в 11 встреча» текстом или голосом → напоминание в нужное время; правила + LLM-fallback | Deno/TypeScript · Supabase · Groq Whisper |
| [A3 PDF Markdown](https://github.com/konicaRu/a3_pdf_markdown) | Batch-конвертация PDF/DOCX/PPTX/XLSX в Markdown с OCR и vision-fallback для схем | Python · PySide6 · PyMuPDF · EasyOCR |
| [Cover Letter Prompt](https://github.com/konicaRu/cover-letter-prompt) | Итеративная доработка промпта: каждое замечание превращается в атомарное правило | Prompt engineering · Claude Code |
| [Поровну](https://github.com/konicaRu/porovnu_app) · [демо](https://konicaru.github.io/porovnu_app/) | Разделить счёт и посчитать, кто кому должен после поездки | TypeScript · PWA |
| [Напоминалка о перерывах](https://github.com/konicaRu/webcam_sit_timer) | Через 30 минут сидения напоминает размяться, молчит во время созвонов | Python · tkinter · pystray |

</details>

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

