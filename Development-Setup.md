# Настройка окружения

Пошаговая инструкция для локального запуска Kelseir. Предполагается, что у тебя есть Docker и Python 3.11+.

---

## Схема запуска

```mermaid
flowchart LR
    Dev[Разработчик] -->|docker-compose up| Infra[Инфраструктура]
    Dev -->|uv sync| Deps[Зависимости]
    Dev -->|alembic upgrade| DB[(PostgreSQL)]
    Dev -->|python main.py| Bot[Bot Gateway]
    Dev -->|taskiq worker| Worker[Worker Service]

    Infra --> Redis[(Redis)]
    Infra --> PG[(PostgreSQL)]
    Infra --> MinIO[(MinIO S3)]

    Bot --> Redis
    Bot --> PG
    Worker --> Redis
    Worker --> PG
    Worker --> MinIO
```

---

## Требования

| Инструмент | Версия | Зачем |
|------------|--------|-------|
| Python | 3.11+ | Язык проекта |
| uv | latest | Менеджер пакетов |
| Docker | 20+ | Контейнеры |
| Docker Compose | v2 | Оркестрация контейнеров |
| Git | 2.30+ | Версионирование |

### Проверка версий

```bash
python --version   # Python 3.11.x
uv --version       # uv 0.x.x
docker --version   # Docker 20.x
docker compose version  # Docker Compose v2.x
```

---

## Шаг 1: Клонировать репозиторий

```bash
git clone https://github.com/IgorMogilin/kelseir.git
cd kelseir
```

---

## Шаг 2: Поднять инфраструктуру

```bash
docker-compose up -d
```

Проверь, что три контейнера запущены:

```bash
docker-compose ps
```

Ожидаемый вывод:

```
NAME                STATUS          PORTS
kelseir-postgres    Up (healthy)    0.0.0.0:5432->5432/tcp
kelseir-redis       Up (healthy)    0.0.0.0:6379->6379/tcp
kelseir-minio       Up              0.0.0.0:9000->9000/tcp, 0.0.0.0:9001->9001/tcp
```

### Проверка сервисов

```mermaid
flowchart LR
    Dev[Разработчик] -->|ping| Redis[(Redis :6379)]
    Dev -->|psql| PG[(PostgreSQL :5432)]
    Dev -->|browser| MinIO[MinIO Console :9001]
```

| Сервис | Порт | Как проверить |
|--------|------|---------------|
| Redis | 6379 | `redis-cli ping` → `PONG` |
| PostgreSQL | 5432 | `psql -h localhost -U kelseir -d kelseir` |
| MinIO API | 9000 | `curl http://localhost:9000` |
| MinIO Console | 9001 | Открыть в браузере |

**MinIO Console:** `http://localhost:9001` (логин/пароль — `minioadmin` / `minioadmin`)

---

## Шаг 3: Настроить `.env`

```bash
cp .env.example .env
```

Открой `.env` и заполни переменные. Подробное описание — в разделе [Конфигурация](Configuration).

**Минимально нужно:**
- `BOT_TOKEN` — получи у [@BotFather](https://t.me/BotFather)
- Остальное можно оставить как в примере для локальной разработки

---

## Шаг 4: Установить зависимости

```bash
uv sync
```

`uv` создаст виртуальное окружение и установит все зависимости из `pyproject.toml`.

### Активировать окружение (опционально)

```bash
source .venv/bin/activate    # Linux / macOS
.venv\Scripts\activate       # Windows
```

---

## Шаг 5: Применить миграции

```bash
alembic upgrade head
```

Проверь, что таблицы созданы:

```bash
psql -h localhost -U kelseir -d kelseir -c "\dt"
```

Ожидаемый вывод:

```
              List of relations
 Schema |       Name        | Type  |  Owner
--------+-------------------+-------+---------
 public | alembic_version   | table | kelseir
 public | download_history  | table | kelseir
 public | users             | table | kelseir
```

---

## Шаг 6: Создать бакет в MinIO

Зайди в MinIO Console (`http://localhost:9001`), логин `minioadmin` / `minioadmin`.

1. Создай бакет с именем `kelseir-audio`.
2. Сделай его публичным (или настрой access policy).

Альтернатива — через `mc` (MinIO Client):

```bash
mc alias set local http://localhost:9000 minioadmin minioadmin
mc mb local/kelseir-audio
mc anonymous set download local/kelseir-audio
```

---

## Шаг 7: Запустить бота

В отдельном терминале:

```bash
python main.py
```

Ожидаемый вывод:

```
2026-09-15 12:00:00 | INFO | [BOT] | Бот запущен
2026-09-15 12:00:00 | INFO | [BOT] | Polling started
```

---

## Шаг 8: Запустить воркер

В **другом** терминале:

```bash
taskiq worker worker.main:broker
```

Ожидаемый вывод:

```
2026-09-15 12:00:00 | INFO | [WORKER] | Worker started
2026-09-15 12:00:00 | INFO | [WORKER] | Listening on queue: default
```

---

## Проверка end-to-end

```mermaid
sequenceDiagram
    participant U as Ты
    participant B as Bot
    participant W as Worker

    U->>B: /start
    B-->>U: Привет!
    U->>B: Ссылка на YouTube
    B-->>U: «Скачиваю...»
    B->>W: Задача
    W-->>B: Готово
    B-->>U: sendAudio
```

1. Открой Telegram, найди своего бота.
2. Отправь `/start` — должен ответить.
3. Отправь ссылку на YouTube — должен ответить «Скачиваю...».
4. Через 10–30 секунд — получишь аудиофайл.

Если что-то не работает — смотри логи бота и воркера.

---

## Остановка

```bash
# Остановить бота и воркер
Ctrl+C в каждом терминале

# Остановить инфраструктуру
docker-compose down

# Остановить и удалить данные (volumes)
docker-compose down -v
```

---

## Частые проблемы

| Проблема | Решение |
|----------|---------|
| `docker-compose up` падает | Проверь, что порты 5432, 6379, 9000, 9001 свободны |
| `alembic upgrade head` не работает | Проверь `PG_URL` в `.env`, убедись, что PostgreSQL запущен |
| Бот не отвечает | Проверь `BOT_TOKEN`, посмотри логи |
| Воркер не забирает задачи | Проверь, что `REDIS_URL` совпадает у бота и воркера |
| MinIO: `Access Denied` | Проверь `S3_ACCESS_KEY` и `S3_SECRET_KEY`, права на бакет |

---

## Что дальше

- [Конфигурация](Configuration) — все переменные окружения
- [Bot Gateway](Bot-Gateway) — как устроен бот
- [Worker Service](Worker-Service) — как устроен воркер