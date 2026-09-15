# Деплой

Развёртывание Kelseir на продакшн-сервере.

---

## Схема деплоя

```mermaid
flowchart TB
    subgraph Server[Сервер]
        Bot[Bot Container]
        Worker[Worker Container]
        Redis[(Redis)]
        PG[(PostgreSQL)]
    end

    subgraph External[Внешние сервисы]
        TG[Telegram API]
        YT[YouTube]
        S3[S3 Storage]
    end

    Bot <--> TG
    Worker --> YT
    Worker --> S3
    Bot --> Redis
    Worker --> Redis
    Bot --> PG
    Worker --> PG
```

---

## Требования

| Ресурс | Минимум | Рекомендуется |
|--------|---------|---------------|
| CPU | 2 vCPU | 4 vCPU |
| RAM | 2 GB | 4 GB |
| Диск | 20 GB | 50 GB SSD |
| ОС | Ubuntu 22.04 | Ubuntu 22.04 |

---

## Варианты деплоя

### Вариант 1: Docker Compose (простой)

Подходит для одного сервера, небольшой нагрузки.

```mermaid
flowchart LR
    Internet[Интернет] --> Nginx[Nginx]
    Nginx --> Bot[Bot]
    Bot --> Redis[(Redis)]
    Bot --> PG[(PostgreSQL)]
    Bot --> Worker[Worker]
```

### Вариант 2: Отдельные сервисы (масштабируемый)

Бот, воркеры и инфраструктура — раздельно. Позволяет масштабировать воркеры горизонтально.

```mermaid
flowchart TB
    LB[Load Balancer] --> Bot1[Bot 1]
    LB --> Bot2[Bot 2]
    Bot1 --> Redis[(Redis)]
    Bot2 --> Redis
    Redis --> W1[Worker 1]
    Redis --> W2[Worker 2]
    Redis --> W3[Worker 3]
```

---

## Шаги деплоя (Docker Compose)

### 1. Подготовить сервер

```bash
# Обновить систему
sudo apt update && sudo apt upgrade -y

# Установить Docker
curl -fsSL https://get.docker.com | sh
sudo usermod -aG docker $USER

# Установить Docker Compose
sudo apt install docker-compose-plugin -y
```

### 2. Клонировать репозиторий

```bash
git clone https://github.com/IgorMogilin/kelseir.git
cd kelseir
```

### 3. Настроить `.env`

```bash
cp .env.example .env
nano .env
```

Заполнить продакшн-значениями:
- `BOT_TOKEN` — продакшн-токен
- `REDIS_URL` — URL продакшн-Redis
- `PG_URL` — продакшн-PostgreSQL
- `S3_*` — продакшн-S3

### 4. Собрать образы

```bash
docker build -f Dockerfile.bot -t kelseir-bot .
docker build -f Dockerfile.worker -t kelseir-worker .
```

### 5. Запустить

```bash
docker-compose -f docker-compose.prod.yml up -d
```

### 6. Проверить

```bash
docker-compose -f docker-compose.prod.yml ps
docker-compose -f docker-compose.prod.yml logs -f bot
docker-compose -f docker-compose.prod.yml logs -f worker
```

---

## Обновление

```mermaid
flowchart LR
    Git[git pull] --> Build[docker build]
    Build --> Restart[docker-compose up -d]
    Restart --> Check[Проверить логи]
```

```bash
git pull
docker-compose -f docker-compose.prod.yml up -d --build
```

---

## Мониторинг

> 🚧 В разработке.

Планируется:
- Healthcheck endpoints
- Логи в файл с ротацией
- Алерты при падении воркера
- Метрики (Prometheus / Grafana)

---

## Бэкапы

| Что | Как часто | Куда |
|-----|-----------|------|
| PostgreSQL | Ежедневно | S3 / внешний диск |
| `.env` | При изменении | Приватный репозиторий |
| S3-бакет | По необходимости | Другой регион |

---

## Частые проблемы

| Проблема | Решение |
|----------|---------|
| Контейнер падает | `docker logs <container>` |
| Бот не отвечает | Проверить `BOT_TOKEN`, логи |
| Воркер не забирает задачи | Проверить `REDIS_URL` |
| S3: Access Denied | Проверить ключи и права |

---

## Что дальше

- [Настройка окружения](Development-Setup) — локальный запуск
- [Тестирование](Testing) — тесты и линтеры