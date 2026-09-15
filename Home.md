# Kelseir

Асинхронный Telegram-бот для скачивания аудио с YouTube. Принимает ссылку, скачивает в фоне через worker, загружает в S3 и отдаёт готовый файл.

---

## 🚀 Быстрый старт

```bash
git clone https://github.com/IgorMogilin/kelseir.git
cd kelseir
docker-compose up -d
cp .env.example .env   # заполнить BOT_TOKEN, REDIS_URL, PG_URL, S3_*
uv sync
alembic upgrade head
python main.py                    # бот
taskiq worker worker:broker       # воркер (в отдельном терминале)