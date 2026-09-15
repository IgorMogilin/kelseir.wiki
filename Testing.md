# Тестирование

Как запускать тесты, линтеры и проверять качество кода.

---

## Схема тестирования

```mermaid
flowchart LR
    Code[Код] --> Unit[Unit-тесты]
    Code --> Integration[Интеграционные тесты]
    Code --> Lint[Линтеры]
    Code --> Types[Type checking]

    Unit --> Pytest[pytest]
    Integration --> Pytest
    Lint --> Ruff[ruff]
    Types --> Mypy[mypy]
```

---

## Запуск тестов

```bash
# Все тесты
pytest

# С подробным выводом
pytest -v

# Конкретный файл
pytest tests/unit/test_validation.py

# Конкретный тест
pytest tests/unit/test_validation.py::test_valid_youtube_url

# С покрытием
pytest --cov=core --cov=bot --cov=worker --cov-report=html
```

---

## Линтеры

```bash
# Проверка стиля
ruff check .

# Автоисправление
ruff check . --fix

# Форматирование
ruff format .

# Проверка типов
mypy .
```

---

## Pre-commit

```bash
# Установить хуки
pre-commit install

# Запустить на всех файлах
pre-commit run --all-files
```

**Что проверяется:**
- Форматирование (`ruff format`)
- Линтинг (`ruff check`)
- Типы (`mypy`)
- Trailing whitespace
- End of file

---

## Структура тестов

```
tests/
├── conftest.py              # общие фикстуры
├── unit/
│   ├── test_validation.py   # валидация ссылок
│   ├── test_rate_limit.py   # Rate Limiter
│   └── test_cache.py        # кэш
└── integration/
    ├── test_bot_to_queue.py # бот → очередь
    └── test_worker.py       # воркер → S3 → БД
```

---

## Что тестируем

```mermaid
flowchart TD
    Tests[Тесты] --> V[Валидация ссылок]
    Tests --> RL[Rate Limiter]
    Tests --> Cache[Кэш]
    Tests --> Repo[Репозитории БД]
    Tests --> Pipeline[Пайплайн воркера]

    V --> V1[Обычная ссылка]
    V --> V2[Shorts]
    V --> V3[Мусор]
    V --> V4[Пустая строка]

    RL --> RL1[Лимит не превышен]
    RL --> RL2[Лимит превышен]

    Cache --> C1[Cache hit]
    Cache --> C2[Cache miss]
    Cache --> C3[TTL истёк]
```

| Что | Тип | Инструмент |
|-----|-----|-----------|
| Валидация ссылок | unit | pytest |
| Rate Limiter | unit | pytest + fakeredis |
| Кэш | unit | pytest + fakeredis |
| Репозитории БД | unit | pytest + SQLite in-memory |
| Пайплайн воркера | integration | pytest + моки |

---

## CI (GitHub Actions)

> 🚧 В разработке.

Планируется workflow:
1. Запуск на каждый push и PR.
2. Установка зависимостей.
3. `ruff check`, `mypy`, `pytest`.
4. Красный CI блокирует мерж.

---

## Что дальше

- [Настройка окружения](Development-Setup) — локальный запуск
- [Деплой](Deployment) — развёртывание