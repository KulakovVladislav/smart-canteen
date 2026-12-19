<div align="center">

# Умная столовая · Smart Canteen

**ИИ-система для школьной столовой: меню по жалобам учеников, предзаказ в Telegram и расчёт экономии на отходах**

**AI system for a school canteen: menu built from student complaints, Telegram pre-orders and a food-waste savings model**

[![CI](https://github.com/KulakovVladislav/smart-canteen/actions/workflows/ci.yml/badge.svg)](https://github.com/KulakovVladislav/smart-canteen/actions/workflows/ci.yml)
![Python](https://img.shields.io/badge/Python-3.11+-3776AB?logo=python&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-UI-FF4B4B?logo=streamlit&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-storage-003B57?logo=sqlite&logoColor=white)
![Telegram Bot API](https://img.shields.io/badge/Telegram-Bot_API-26A5E4?logo=telegram&logoColor=white)
![License: MIT](https://img.shields.io/badge/License-MIT-green)

🥈 **2 место из 89 команд** · хакатон «AI-Стартап: Школьный бюджет под контролем», КГИПИ (INAI.KG), Бишкек, ноябрь 2026

🥈 **2nd place of 89 teams** · “AI Startup: School Budget Under Control” hackathon, KGIPI (INAI.KG), Bishkek, November 2026

[Русский](#русский) · [English](#english)

</div>

<!--
Скриншоты: положите файлы в docs/screenshots/ и уберите этот комментарий.
![Кабинет кухни](docs/screenshots/dashboard.png)
![Telegram-бот](docs/screenshots/bot.png)
-->

---

## Русский

### Задача

По данным кейса школа выбрасывает в среднем **26,6% закупленной еды**: от 8% в пятницу до 55% в среду. При бюджете
закупки 70 000 сом в день это около **93 100 сом в неделю**. Из 300 комментариев учеников 45% жалоб приходится на рыбу и
рис, 25% на кашу, 15% на макароны, 10% на отсутствие вегетарианских блюд и 5% на очереди.

Потолок себестоимости 140 сом × 500 обедающих равен всему дневному бюджету. Поэтому экономить можно не на удешевлении
блюд, а на том, чтобы не готовить порции, которые выбросят.

### Решение

Замкнутый цикл: жалобы → новое меню → предзаказ → сводка повару → фактические остатки → поправка меню.

```mermaid
flowchart LR
    A[Жалобы учеников<br/>и отходы по дням] --> B[ИИ-генерация меню<br/>с проверкой ограничений]
    B --> C[Telegram-бот:<br/>ученик выбирает A или B]
    C --> D[Сводка для повара<br/>к 09:00 + резерв 5%]
    D --> E[Ввод фактических<br/>остатков]
    E --> A
```

### Возможности

- **Telegram-бот с ролями.** Ученик видит меню, заказывает, меняет и отменяет блюдо. Сотрудник кухни получает сводку и
  вносит остатки. Роль определяется по Telegram ID, чужое действие бот вежливо отклоняет.
- **Утренняя рассылка по расписанию.** Ученикам приходит меню с кнопками, кухне сводка на день. Повторный запуск процесса
  не дублирует рассылку: факт отправки хранится в SQLite.
- **Кабинет кухни на Streamlit.** Обзор, меню на неделю, сводка для повара, фактические остатки, экономика, проверка
  себестоимости и генерация меню. Вход по коду доступа, если он задан.
- **Генерация меню через LLM.** Системный промпт из шести блоков: роль, контекст школы, данные, жёсткие ограничения,
  порядок работы, правила честности. Ответ модели разбирается, нормализуется и проверяется по потолку 140 сом. Работает с
  Gemini и OpenAI-совместимыми API. Без ключа приложение использует сохранённое меню и прямо пишет, что ИИ недоступен.
- **Проверка себестоимости.** Неизвестная цена получает статус «недостаточно данных» вместо выдуманного числа.
- **Экономическая модель.** Потери по дням, утилизация, три сценария снижения отходов.

### Экономика (модельный расчёт по условиям кейса)

| Сценарий | Отходы | Экономия в неделю | Экономия за год (35 недель) |
|---|---:|---:|---:|
| Осторожный | 15% | 40 600 сом | 1 421 000 сом |
| Средний | 10% | 58 100 сом | 2 033 500 сом |
| Цель кейса | 5% | 75 600 сом | 2 646 000 сом |

Это сценарии, а не измеренный результат. Допущения и ограничения расчёта описаны в
[docs/economics_review.md](docs/economics_review.md).

### Стек

Python 3.11+, Streamlit, SQLite (`sqlite3`), Telegram Bot API через `urllib` без сторонних библиотек, Gemini или
OpenAI-совместимый LLM API, `unittest`, GitHub Actions. Единственная внешняя зависимость — Streamlit.

### Архитектура

```
domain/          предметная логика: меню, предзаказ, экономика, отходы
repositories/    SQLite: заказы, себестоимость, остатки, меню, подписчики, задания планировщика
services/        генерация меню через LLM, Telegram-бот
ui/streamlit/    веб-кабинет кухни
prompts/         системный промпт
data/            данные кейса: отходы по дням, жалобы учеников
docs/            концепция, экономика, сценарии бота, ADR
tests/           170 тестов
app.py           CLI · web_app.py — веб · bot.py — бот
```

### Быстрый старт

```bash
git clone https://github.com/KulakovVladislav/smart-canteen.git
cd smart-canteen
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env

streamlit run web_app.py   # веб-кабинет: http://localhost:8501
python app.py all          # меню, сводка, проверка бюджета и экономика в терминале
python -m unittest         # тесты
```

Telegram-бот (нужен токен от @BotFather в `.env`):

```bash
python bot.py              # запуск бота
python bot.py schedule     # утренняя рассылка по расписанию (по умолчанию 09:00)
python bot.py check        # проверить подключение к Telegram
```

Все команды бота, роли и тексты: [docs/bot_dialog.md](docs/bot_dialog.md). Переменные окружения:
[.env.example](.env.example).

### Ограничения

Это прототип для хакатона, а не готовый продукт. Нет полноценных учётных записей, HTTPS и резервного копирования базы.
Бот не собирает персональные данные учеников: хранится только технический ID чата. Цены блюд в меню — допущения для
проверки.

### Команда

**IndiBros** · Владислав Кулаков ([@KulakovVladislav](https://github.com/KulakovVladislav)) — код, промпты,
Telegram-бот и веб-кабинет · Рамис.

Разработка шла с ИИ-агентами (Kilo Code): их роли и правила лежат в `.kilo/agents/` и [AGENTS.md](AGENTS.md).

---

## English

### Problem

According to the case data, the school throws away **26.6% of purchased food** on average, from 8% on Friday to 55% on
Wednesday. With a daily food budget of 70,000 KGS, that is about **93,100 KGS a week**. Of 300 student comments, 45% are
about fish and rice, 25% about porridge, 15% about pasta, 10% about the lack of vegetarian options and 5% about queues.

The cost ceiling of 140 KGS × 500 diners equals the whole daily budget. So the money is saved not by making dishes
cheaper, but by not cooking portions that end up in the bin.

### Solution

A closed loop: complaints → new menu → pre-order → kitchen summary → actual leftovers → menu correction.

```mermaid
flowchart LR
    A[Student complaints<br/>and daily waste] --> B[LLM menu generation<br/>with constraint checks]
    B --> C[Telegram bot:<br/>student picks A or B]
    C --> D[Kitchen summary<br/>by 09:00 + 5% buffer]
    D --> E[Actual leftovers<br/>logged]
    E --> A
```

### Features

- **Role-based Telegram bot.** Students view the menu and place, change or cancel an order. Kitchen staff get the
  summary and log leftovers. Roles come from Telegram IDs; actions of the other role are politely refused.
- **Scheduled morning broadcast.** Students get the menu with buttons, the kitchen gets the day's summary. Restarting the
  process does not resend it: completed runs are stored in SQLite.
- **Streamlit kitchen dashboard.** Overview, weekly menu, cook's summary, leftovers, economics, cost check and menu
  generation, behind an optional access code.
- **LLM menu generation.** A six-part system prompt: role, school context, data, hard constraints, workflow and honesty
  rules. The model's answer is parsed, normalised and checked against the 140 KGS ceiling. Works with Gemini and
  OpenAI-compatible APIs. Without a key, the app falls back to the saved menu and says that AI is unavailable.
- **Cost check.** An unknown price gets an explicit “not enough data” status instead of an invented number.
- **Economics model.** Losses by day, disposal costs and three waste-reduction scenarios.

### Economics (model based on the case data)

| Scenario | Waste | Savings per week | Savings per year (35 weeks) |
|---|---:|---:|---:|
| Cautious | 15% | 40,600 KGS | 1,421,000 KGS |
| Medium | 10% | 58,100 KGS | 2,033,500 KGS |
| Case target | 5% | 75,600 KGS | 2,646,000 KGS |

These are scenarios, not measured results. Assumptions and limits are in
[docs/economics_review.md](docs/economics_review.md) (in Russian).

### Tech stack

Python 3.11+, Streamlit, SQLite (`sqlite3`), Telegram Bot API over `urllib` with no bot library, Gemini or an
OpenAI-compatible LLM API, `unittest`, GitHub Actions. Streamlit is the only external dependency.

### Architecture

```
domain/          business logic: menu, pre-orders, economics, waste
repositories/    SQLite: orders, dish costs, leftovers, menu, subscribers, scheduler jobs
services/        LLM menu generation, Telegram bot
ui/streamlit/    kitchen web dashboard
prompts/         system prompt
data/            case data: waste by day, student complaints
docs/            concept, economics, bot flows, ADRs
tests/           170 tests
app.py           CLI · web_app.py — web · bot.py — bot
```

### Quick start

```bash
git clone https://github.com/KulakovVladislav/smart-canteen.git
cd smart-canteen
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env

streamlit run web_app.py   # dashboard: http://localhost:8501
python app.py all          # menu, summary, budget check and economics in the terminal
python -m unittest         # tests
```

Telegram bot (needs a token from @BotFather in `.env`):

```bash
python bot.py              # run the bot
python bot.py schedule     # scheduled morning broadcast (09:00 by default)
python bot.py check        # check the Telegram connection
```

Bot commands, roles and texts: [docs/bot_dialog.md](docs/bot_dialog.md) (in Russian). Environment variables:
[.env.example](.env.example).

### Limitations

This is a hackathon prototype, not a finished product. There are no full user accounts, HTTPS or database backups. The
bot collects no personal data from students, only a technical chat ID. Dish prices in the menu are assumptions to be
checked.

### Team

**IndiBros** · Vladislav Kulakov ([@KulakovVladislav](https://github.com/KulakovVladislav)): code, prompts, Telegram bot
and dashboard · Ramis.

Built with AI coding agents (Kilo Code); their roles and rules are in `.kilo/agents/` and [AGENTS.md](AGENTS.md).

---

Licensed under the [MIT License](LICENSE).
