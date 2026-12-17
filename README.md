<p align="center">
  <img src="./assets/readme/hero.svg" width="100%"
       alt="Дмитрий Кочетов — продуктовый аналитик и аналитик данных. От гипотезы до продакшена: A/B-тесты, продуктовые метрики, BI, RAG/LLM. В активном поиске работы. +10% конверсии в оплату, −18% негативных обращений, +8% выручки за квартал.">
</p>

## Ключевые кейсы

Развёрнутые версии — с контекстом, гипотезой и ходом решения — в [CASES.md](CASES.md).

| Задача | Результат |     |
| --- | --- | --- |
| A/B-тест напоминаний о долге: сегментировал должников по глубине просрочки и поведению, гипотеза — часть просто забывчивы | Конверсия в оплату **+10%**, легло в основу запуска продукта | [подробнее →](CASES.md#case-1) |
| ABCD-тест новых страниц каталога поставщика | Конверсия в оплату **+6%**, путь до оплаты короче на 2 дня — раскатили на всю аудиторию | [подробнее →](CASES.md#case-2) |
| RFM-сегментация базы + точечные коммуникации по сегменту «на грани оттока» | Отток **−4,5%** | [подробнее →](CASES.md#case-3) |
| LLM-разметка тональности и тем обращений клиентов, топ-3 проблемы вынесены в разработку | Доля негативных обращений **−18%** | [подробнее →](CASES.md#case-4) |
| Финмодель нового тарифа на статистике оплат за 2 года | Прогноз **+10%** выручки за квартал, факт — **+8%** | [подробнее →](CASES.md#case-5) |
| Локальная RAG-система по базе знаний компании: Confluence → эмбеддинги → LLM с ссылками на источники | Быстрее онбординг и поиск информации внутри команды | [подробнее →](CASES.md#case-6) |
| Карта поставщиков по регионам + ML-прогноз потенциала подключений | Выявлены регионы с потенциалом прироста прибыли на **15–20%** | [подробнее →](CASES.md#case-7) |

---

## Обо мне

Прохожу путь от гипотезы до продакшена: A/B-тесты, сегментация, юнит-экономика, дерево продуктовых метрик, BI-дашборды. В последний год добавил к этому прикладной AI — собираю RAG-системы и LLM-инструменты, которые автоматизируют рутину аналитика и продуктовой команды.

Работал на стыке банковской аналитики (Power BI/DAX, KPI в реальном времени), продуктовой аналитики B2B-платформы (A/B-тесты, RFM, когорты, финмодели тарифов) и финтеха (юнит-экономика, geo-аналитика, ML-прогноз потенциала).

---

## Стек

**[Данные](#проекты):** Python (pandas, numpy, scikit-learn, statsmodels) · SQL

**[BI / визуализация](#проекты):** Power BI (DAX, Power Query) · Grafana · Redash · DataLens · matplotlib · plotly

**[Методы](#проекты):** A/B-тесты · RFM-сегментация · когортный анализ · кластеризация (k-means) · юнит-экономика · финмоделирование

**AI / LLM:** [RAG-системы](https://github.com/konicaRu/a3_product_759_RAG_public) · [оценка качества RAG (Ragas)](https://github.com/konicaRu/rag_testing) · промпт-инжиниринг · применение LLM в NLP-задачах (тональность, детект паттернов в тексте) · локальные LLM (LM Studio, Qwen)

**ИИ-агенты в работе:** Claude Code · Codex · MCP · [маршрутизация задач между агентами](https://github.com/konicaRu/ai_agent_router)

---

## Проекты

Рабочие инструменты, которые я проектирую и довожу до продакшена вместе с ИИ-агентами (Claude Code, Codex): ставлю задачу, задаю критерии готовности, проверяю результат тестами и метриками.

| Проект | Описание | Стек | Ссылка |
| --- | --- | --- | --- |
| **Vacancy Digest** | Ежедневный пайплайн данных: 25+ источников (Telegram-каналы, карьерные сайты, агрегаторы, LinkedIn) → нормализация → дедупликация → отбор по правилам и локальной LLM → письмо утром и вечером. История в SQLite, отметка «откликнулся» прямо из письма, 295 автотестов | Python · SQLite · Playwright · LM Studio | [репозиторий](https://github.com/konicaRu/vacancy-digest) |
| **Local RAG Pipeline** | RAG-система для поиска по внутренней технической документации: двухэтапный скоринг (embeddings + LLM-оценка), реранкер, память диалога — полностью локально, ни одного внешнего API-вызова. В проде на реальной базе — ~1300 документов, ответ за 5–20 сек. Анонимизированная демо-версия рабочего проекта | Python · FastAPI · bge-m3 · Qwen2.5 · llama-cpp-python | [репозиторий](https://github.com/konicaRu/a3_product_759_RAG_public) |
| **RAG Testing** | Независимая оценка качества того же RAG: Golden Dataset через граф знаний и синтезаторы Ragas, адаптация промптов на русский, ручное утверждение вопросов — чтобы качество ответов измерялось, а не оценивалось «на глаз» | Python · Ragas · Jupyter · LM Studio | [репозиторий](https://github.com/konicaRu/rag_testing) |
| **Interview Trainer** | Голосовой тренажёр собеседований: вопрос звучит вслух, ответ распознаётся, локальная LLM разбирает его по шкале 1–5. Оценку и итоговые цифры считает код, а не модель — защита от галлюцинаций и завышенных оценок. Всё работает офлайн на RTX 3060 | Python · GigaAM · Silero · Qwen2.5 · LM Studio | [репозиторий](https://github.com/konicaRu/sobes_voice) |
| **AI Agent Router** | Маршрутизатор задач между ИИ-агентами: правила + классификатор на локальной Qwen решают, кому отдать задачу — локальной модели, подписочному Codex или на диагностику; JSON с причиной решения, эскалации, бенчмарк точности маршрутизации | Python · uv · LM Studio · MCP · Kilo | [репозиторий](https://github.com/konicaRu/ai_agent_router) |
| **F1 Predict** | Закрытая лига прогнозов на гонки Формулы-1: расчёт очков, автоматизация через CI/CD, уведомления в Telegram | React · Supabase (Postgres, Auth, RLS) · GitHub Actions | [репозиторий](https://github.com/konicaRu/f1-predict) |

<details>
<summary><b>Ещё сделано с ИИ-агентами</b> — небольшие инструменты, доведённые до ежедневного использования</summary>
<br>

| Проект | Что делает | Стек |
| --- | --- | --- |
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

---

## Контакты

📧 [dimkochetow@gmail.com](mailto:dimkochetow@gmail.com) · 💬 [Telegram](https://t.me/konica_f1) · 💼 [LinkedIn](https://www.linkedin.com/in/dimkochetov/)
