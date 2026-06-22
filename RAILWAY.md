# Деплой на Railway

Проект деплоится **одним сервисом**: корневой `Dockerfile` сам собирает
фронтенд (Vite) и бэкенд (FastAPI + aiogram) в один образ. На выходе —
один домен, который отдаёт и Mini App, и API, и медиа.

> Railway обычно подключается к GitHub-репозиторию: New Project →
> Deploy from GitHub repo. Можно и загрузить архив, но через GitHub удобнее
> (авто-деплой при пуше).

## Шаги

1. Загрузи проект на GitHub.
2. На [railway.app](https://railway.app): **New Project → Deploy from GitHub repo**.
3. Выбери репозиторий. Railway сам найдёт корневой `Dockerfile` и `railway.toml`.
4. Во вкладке **Variables** добавь переменные (см. ниже).
5. Дождись сборки. Railway выдаст домен вида `https://gpt-sami.up.railway.app`
   (Settings → Networking → Generate Domain).
6. Этот домен пропиши в `WEBAPP_URL` и в **BotFather** как Web App URL.

## Переменные Railway

```env
BOT_TOKEN=123456:telegram_bot_token
WEBAPP_URL=https://gpt-sami.up.railway.app
MEDIA_BASE_URL=
CORS_ORIGINS=
ALLOW_DEV_AUTH=false
USD_TO_RUB=92.0
```

Пояснения:

| Переменная | Значение |
|---|---|
| `BOT_TOKEN` | токен бота от @BotFather |
| `WEBAPP_URL` | публичный домен Railway (после первого деплоя) |
| `MEDIA_BASE_URL` | **оставь пустым** — медиа и фронт на одном домене |
| `CORS_ORIGINS` | **оставь пустым** — запросы идут внутри одного домена |
| `ALLOW_DEV_AUTH` | `false` на проде (обязательно) |
| `USD_TO_RUB` | курс для отображения цен в рублях |

Переменные `PROVIDER_API_BASE` и `IMAGE_MODEL` уже имеют дефолты в коде
(`https://api.aigate.shop/v1`, `openai/gpt-image-2`) — указывать не обязательно.

## После первого деплоя

1. Возьми домен Railway (например `https://gpt-sami.up.railway.app`).
2. В Railway → Variables обнови `WEBAPP_URL` этим доменом → ждим редеплой.
3. В @BotFather: `/newbot` (или существующий) → **Bot Settings → Menu Button →
   Configure menu button** → вставь домен Railway.
4. Открой бота в Telegram → «Генератор» — Mini App загрузится.

## Примечания

- Картинки хранятся в `media/` внутри контейнера. Railway может терять файлы
  после редеплоя/restart (эфемерное хранилище). Для постоянного хранения позже
  подключи Volume (Settings → Volumes) на путь `media`, либо S3/R2.
- SQLite (`data/bot.db`) тоже в контейнере — для прод-нагрузки лучше Volume
  на `data`, иначе история сбрасывается при редеплоях.
- Генерация идёт до 200–300с: healthcheck уже стоит `300s`, тариф Railway
  должен позволять долгие запросы (на старте хватит).
