# Worker Service

Отдельный процесс, который слушает очередь Redis DB 2 и выполняет тяжёлые операции: скачивание, конвертация, загрузка в S3.

---

## Схема пайплайна

```mermaid
flowchart TD
    Queue[Redis DB 2] -->|BRPOP| Task[Задача download_audio]
    Task --> Cache{Кэш есть?}
    Cache -->|да| Return[Вернуть из кэша]
    Cache -->|нет| Meta[Извлечь метаданные]
    Meta --> Download[Скачать аудио]
    Download --> Convert[Конвертировать в mp3]
    Convert --> Upload[Загрузить в S3]
    Upload --> DB[Записать в PostgreSQL]
    DB --> CacheSave[Кэшировать в Redis DB 3]
    CacheSave --> Notify[Уведомить бота]
    Return --> Notify
```

---

## Структура

```
worker/
├── main.py              # точка входа Taskiq
├── tasks/
│   └── download.py      # задача download_audio
├── downloader/
│   ├── metadata.py      # извлечение метаданных
│   └── download.py      # yt-dlp + ffmpeg
├── storage/
│   └── s3.py            # загрузка в S3
└── cache/
    └── redis.py         # кэш Redis DB 3
```

---

## Задача `download_audio`

**Вход:**
```python
{
    "user_id": int,
    "youtube_url": str,
    "chat_id": int,
}
```

**Что делает:**
1. Проверяет кэш в Redis DB 3.
2. Если в кэше — возвращает ссылку мгновенно.
3. Если нет — извлекает метаданные через yt-dlp.
4. Проверяет длительность (не больше `MAX_DURATION`).
5. Скачивает аудио.
6. Конвертирует в mp3 через ffmpeg.
7. Загружает в S3.
8. Записывает в PostgreSQL.
9. Кэширует в Redis DB 3.
10. Уведомляет бота.

**Выход:**
```python
{
    "s3_url": str,
    "file_size": int,
    "duration": int,
    "title": str,
}
```

---

## Downloader Engine

```mermaid
flowchart LR
    URL[YouTube URL] --> Meta[yt-dlp<br/>extract_info]
    Meta --> Check{Длительность ok?}
    Check -->|нет| Error[Ошибка]
    Check -->|да| Download[yt-dlp<br/>download bestaudio]
    Download --> FFmpeg[ffmpeg<br/>convert to mp3]
    FFmpeg --> File[mp3-файл]
```

**Обработка ошибок:**

| Ошибка | Действие |
|--------|----------|
| Приватное видео | Уведомить: «Видео приватное» |
| Удалённое видео | Уведомить: «Видео недоступно» |
| Возрастное ограничение | Уведомить: «Возрастное ограничение» |
| Гео-блокировка | Уведомить: «Недоступно в вашем регионе» |
| Превышена длительность | Уведомить: «Слишком длинное видео» |

---

## Storage Uploader

```mermaid
flowchart LR
    File[mp3-файл] --> S3Client[boto3 / aioboto3]
    S3Client --> Bucket[S3 Bucket]
    Bucket --> URL[S3 URL]
    URL --> Cleanup[Удалить временный файл]
```

- **Ключ объекта:** `audio/{user_id}/{uuid}.mp3`
- **Публичный доступ:** через bucket policy или presigned URL
- **Временные файлы:** удаляются после загрузки

---

## Кэш (Redis DB 3)

```mermaid
flowchart LR
    URL[YouTube URL] --> Key["cache:{video_id}"]
    Key --> Value[S3 URL]
    Value --> TTL[TTL: 1 час]
```

- **Ключ:** `cache:{video_id}` (video_id из метаданных).
- **Значение:** S3-ссылка.
- **TTL:** `CACHE_TTL` (по умолчанию 1 час).

**Логика:**
1. Перед скачиванием — проверить кэш.
2. Если есть — вернуть ссылку, пропустить пайплайн.
3. Если нет — выполнить пайплайн, сохранить в кэш.

---

## Обработка ошибок

```mermaid
flowchart TD
    Task[Задача] --> Try{Успех?}
    Try -->|да| Success[Записать результат]
    Try -->|нет| Catch[Поймать ошибку]
    Catch --> Log[Залогировать]
    Log --> Notify[Уведомить бота]
    Notify --> Retry{Повторить?}
    Retry -->|да| Task
    Retry -->|нет| Fail[Пометить как failed]
```

- Ошибки логируются с контекстом (user_id, url).
- Бот получает уведомление и сообщает пользователю.
- Taskiq может перезапустить задачу при временных ошибках.

---

## Что дальше

- [Bot Gateway](Bot-Gateway) — как устроен бот
- [Деплой](Deployment) — развёртывание на сервере