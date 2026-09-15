# Конфигурация

Все настройки сервиса читаются из переменных окружения через `pydantic-settings`. Файл `.env` в корне проекта. Шаблон — `.env.example`.

---

## Переменные окружения

```mermaid
flowchart LR
    ENV[.env file] --> Settings[Settings class<br/>pydantic-settings]
    Settings --> Bot[Bot Gateway]
    Settings --> Worker[Worker Service]
    Settings --> DB[(PostgreSQL)]
    Settings --> Redis[(Redis)]
    Settings --> S3[(S3 Storage)]
```

| Переменная | Тип | Описание | Пример |
|------------|-----|----------|--------|
| `BOT_TOKEN` | str | Токен Telegram-бота от @BotFather | `123456:ABC-DEF...` |
| `REDIS_URL` | str | URL подключения к Redis | `redis://localhost:6379` |
| `PG_URL` | str | DSN для PostgreSQL (asyncpg) | `postgresql+asyncpg://kelseir:kelseir@localhost:5432/kelseir` |
| `S3_ENDPOINT` | str | Адрес S3-совместимого хранилища | `http://localhost:9000` |
| `S3_ACCESS_KEY` | str | Access key | `minioadmin` |
| `S3_SECRET_KEY` | str | Secret key | `minioadmin` |
| `S3_BUCKET_NAME` | str | Имя бакета для аудио | `kelseir-audio` |
| `S3_REGION` | str | Регион S3 (опционально) | `us-east-1` |
| `LOG_LEVEL` | str | Уровень логирования | `INFO` |
| `MAX_DURATION` | int | Максимальная длительность видео в секундах | `1800` |
| `RATE_LIMIT` | int | Лимит запросов в минуту | `5` |
| `CACHE_TTL` | int | TTL кэша ссылок в секундах | `3600` |

---

## Redis DB

Один инстанс Redis, 4 логические базы. Каждая — под свою задачу.

```mermaid
flowchart TB
    Redis[(Redis Instance)]
    Redis --> DB0[DB 0<br/>FSM Storage]
    Redis --> DB1[DB 1<br/>Rate Limit]
    Redis --> DB2[DB 2<br/>Task Queue]
    Redis --> DB3[DB 3<br/>Download Cache]
```

| База | Назначение | Кто пишет | Кто читает |
|------|-----------|-----------|-----------|
| DB 0 | FSM Storage | Aiogram | Aiogram |
| DB 1 | Rate Limit Counter | Rate Limiter MW | Rate Limiter MW |
| DB 2 | Task Queue Broker | Bot Gateway | Taskiq Worker |
| DB 3 | Download Cache | Taskiq Worker | Taskiq Worker |

**Почему разные БД, а не разные инстансы:**
- Экономия инфраструктуры: один Redis вместо четырёх.
- Логическое разделение: данные не пересекаются.
- Легко мигрировать: если одна БД станет узким местом, её можно вынести.

---

## Пример `.env`

```env
# Telegram
BOT_TOKEN=123456:ABC-DEF1234ghIkl-zyx57W2v1u123ew11

# Redis
REDIS_URL=redis://localhost:6379

# PostgreSQL
PG_URL=postgresql+asyncpg://kelseir:kelseir@localhost:5432/kelseir

# S3 (MinIO для локальной разработки)
S3_ENDPOINT=http://localhost:9000
S3_ACCESS_KEY=minioadmin
S3_SECRET_KEY=minioadmin
S3_BUCKET_NAME=kelseir-audio
S3_REGION=us-east-1

# Логирование
LOG_LEVEL=INFO

# Бизнес-логика
MAX_DURATION=1800
RATE_LIMIT=5
CACHE_TTL=3600
```

---

## Валидация

Класс `Settings` проверяет обязательные поля при старте. Если чего-то не хватает — выбрасывается `ValidationError` с понятным сообщением.

```python
from pydantic_settings import BaseSettings, SettingsConfigDict

class Settings(BaseSettings):
    model_config = SettingsConfigDict(env_file=".env", env_file_encoding="utf-8")

    BOT_TOKEN: str
    REDIS_URL: str
    PG_URL: str
    S3_ENDPOINT: str
    S3_ACCESS_KEY: str
    S3_SECRET_KEY: str
    S3_BUCKET_NAME: str
    LOG_LEVEL: str = "INFO"
    MAX_DURATION: int = 1800
    RATE_LIMIT: int = 5
    CACHE_TTL: int = 3600
```

---

## Что дальше

- [Настройка окружения](Development-Setup) — как поднять проект локально
- [Архитектура](Architecture) — как компоненты связаны между собой