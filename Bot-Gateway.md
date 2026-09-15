# Bot Gateway

Сервис, который принимает апдейты от Telegram, валидирует ссылки, проверяет лимиты и ставит задачи в очередь. Отдельный процесс, работает постоянно.

---

## Схема обработки апдейта

```mermaid
flowchart TD
    Update[Telegram Update] --> MW[Middlewares]
    MW --> RL[Rate Limiter]
    RL -->|превышен| Reject[Отклонить]
    RL -->|ok| Reg[Регистрация юзера]
    Reg --> Router[Роутеры]
    Router --> Validate[Валидация ссылки]
    Validate -->|невалид| Error[Сообщение об ошибке]
    Validate -->|ok| FSM[Сохранить FSM]
    FSM --> Queue[Задача в Redis DB 2]
    Queue --> Reply[Ответ: «Скачиваю...»]
    Reply --> Update
```

---

## Структура

```
bot/
├── main.py              # точка входа, Bot + Dispatcher
├── handlers/
│   ├── start.py         # /start, /help
│   └── download.py      # обработка ссылок
├── middlewares/
│   ├── rate_limit.py    # Rate Limiter (Redis DB 1)
│   └── register.py      # Регистрация в БД
├── keyboards/
│   └── main.py          # клавиатуры
└── states.py            # FSM состояния
```

---

## FSM

```mermaid
stateDiagram-v2
    [*] --> Idle
    Idle --> WaitingForLink: /start
    WaitingForLink --> Processing: ссылка валидна
    WaitingForLink --> WaitingForLink: невалидная ссылка
    Processing --> Idle: файл отправлен
    Processing --> Idle: ошибка
```

| Состояние | Описание |
|-----------|----------|
| `Idle` | Пользователь ничего не делает |
| `waiting_for_link` | Бот ждёт ссылку |
| `processing` | Задача в обработке |

**Хранение:** Redis DB 0 (через `RedisStorage` в Aiogram).

---

## Rate Limiter

Защита от флуда через Redis DB 1.

```mermaid
flowchart LR
    User[Запрос] --> Check{INCR < limit?}
    Check -->|да| Allow[Пропустить]
    Check -->|нет| Block[Заблокировать]
    Allow --> Expire[EXPIRE ключа]
```

- **Лимит:** 5 запросов в минуту (настраивается через `RATE_LIMIT`).
- **Механизм:** `INCR` + `EXPIRE` на ключ `rate:{user_id}`.
- **Ответ при превышении:** «Слишком много запросов. Подожди минуту.»

---

## Валидация ссылок

Поддерживаемые форматы:

| Формат | Пример |
|--------|--------|
| `youtube.com/watch` | `https://youtube.com/watch?v=abc123` |
| `youtu.be` | `https://youtu.be/abc123` |
| `music.youtube.com` | `https://music.youtube.com/watch?v=abc123` |

**Shorts:** решается отдельно (поддерживать или отклонять).

При невалидной ссылке — сообщение:
> «Это не похоже на ссылку YouTube. Пришли ссылку вида youtube.com/watch?v=...»

---

## Команды

| Команда | Описание | Ответ |
|---------|----------|-------|
| `/start` | Приветствие | Инструкция + пример ссылки |
| `/help` | Справка | Как пользоваться ботом |

---

## Жизненный цикл запроса

```mermaid
sequenceDiagram
    participant U as Пользователь
    participant B as Bot
    participant R as Redis
    participant W as Worker

    U->>B: /start
    B->>R: Сохранить состояние (DB 0)
    B-->>U: Инструкция

    U->>B: Ссылка
    B->>R: Проверка лимита (DB 1)
    B->>B: Валидация ссылки
    B->>R: Сохранить FSM (DB 0)
    B->>R: Задача в очередь (DB 2)
    B-->>U: «Скачиваю...»

    W->>R: Забрать задачу (DB 2)
    W-->>B: Уведомление о готовности
    B-->>U: sendAudio
```

---

## Что дальше

- [Worker Service](Worker-Service) — как устроен воркер
- [Конфигурация](Configuration) — переменные окружения бота