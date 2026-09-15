# Архитектура

> 🚧 В разработке. Будет дополнено.

## Общая схема

Схема разделена на три контура.

### External World
Внешние системы, с которыми взаимодействует сервис.

| Компонент | Роль |
|-----------|------|
| Telegram User | Пользователь, инициирующий запрос |
| Telegram Bot API | Приём апдейтов и отправка ответов |
| YouTube | Источник медиа (yt-dlp) |
| S3 / File Hosting | Внешнее хранилище готовых файлов |

### Control Plane
Логика сервиса. Состоит из двух независимых процессов.

**Bot Gateway Service** — постоянно работает, обрабатывает апдейты:

| Компонент | Роль |
|-----------|------|
| Aiogram 3 Bot App | Принимает апдейты, валидирует ссылки, сохраняет FSM, ставит задачи в очередь, отправляет результат |
| Rate Limiter / Anti-Spam | Проверяет лимиты через Redis DB 1, блокирует флуд |

**Worker Service** — отдельный процесс, слушает очередь:

| Компонент | Роль |
|-----------|------|
| Taskiq Worker | Consumer очереди Redis DB 2 |
| Downloader Engine | yt-dlp + ffmpeg — извлечение метаданных, скачивание, конвертация |
| Storage Uploader | Загрузка результата в S3, запись истории в PostgreSQL |

### Data Plane
Хранилища данных.

**Redis** — один инстанс, 4 логические БД:

| База | Назначение | Кто использует |
|------|-----------|----------------|
| DB 0 | FSM Storage | Aiogram (rw) |
| DB 1 | Rate Limit Counter | Rate Limiter MW (rw) |
| DB 2 | Task Queue Broker | Aiogram (w) → Taskiq Worker (r) |
| DB 3 | Download Cache | Taskiq Worker (rw) |

**PostgreSQL** — постоянное хранилище метаданных:

| Таблица | Что хранит |
|---------|------------|
| users | Telegram ID, username, дата регистрации, настройки |
| download_history | Ссылка на YouTube, ссылка на S3, кто запросил, когда, размер |

---

## Жизненный цикл одной задачи
```mermaid
flowchart TD
    User[Telegram User] -->|message| API[Telegram Bot API]
    API --> Bot[Aiogram 3 Bot App]
    Bot --> RL[Rate Limiter MW]
    RL -->|INCR| Redis1[(Redis DB 1)]
    Bot -->|save state| Redis0[(Redis DB 0)]
    Bot -->|LPUSH task| Redis2[(Redis DB 2)]
    Redis2 -->|BRPOP| Worker[Taskiq Worker]
    Worker --> Downloader[Downloader Engine]
    Downloader -->|audio| YouTube[YouTube]
    Worker --> Uploader[Storage Uploader]
    Uploader -->|upload| S3[S3 Storage]
    Worker -->|INSERT history| PG[(PostgreSQL)]
    Worker -->|cache| Redis3[(Redis DB 3)]
    Worker -->|notify| Bot
    Bot -->|sendAudio| API
    API -->|file| User
```


---

## Ключевые решения

### Асинхронность через очередь
Bot Gateway и Worker не знают друг о друге напрямую. Единственная точка соприкосновения — Redis DB 2. Позволяет масштабировать воркеры горизонтально и не блокировать бота.

### Разделение control plane и data plane
Логика отделена от данных — проще менять хранилища и находить узкие места.

### Redis как мультиролевой компонент
FSM, лимиты, очередь и кэш — четыре разные по природе вещи в одном инстансе, но в разных БД. Экономит инфраструктуру.

### Кэш с TTL
Повторный запрос на ту же ссылку отдаётся мгновенно из DB 3, минуя пайплайн.

### Внешнее хранилище
Файлы не оседают на диске сервера — сразу загружаются в S3.