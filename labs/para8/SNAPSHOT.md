```markdown
# SNAPSHOT.md — Снимок района «Банк» (snapshot-v1.0)

## 1. Что вошло

- **Сервисы:** `web` (Flask + Gunicorn), `redis` (база).
- **Версии:** Python 3.12-slim, Flask 3.1.3, Redis 5.0.1.
- **Функции:** открыть счёт, перевод, касса, контроль крупных переводов, история.
- **События:** `city.bank.account.opened.v1`, `city.bank.transfer.completed.v1`.
- **Подписка:** `city.cityhall.request.created.v1` (Мэрия).

## 2. Как поднять (одна команда)

```bash
docker compose up --build -d
```

Перед запуском: `cp .env.example .env` и заменить `SECRET_KEY` на свой.

## 3. Известные ограничения

- **Порт 8000** не опубликован наружу (доступ только через Шлюз).
- **Секреты** в `.env.example` — заглушки (`замените-меня`), реальные значения не в репозитории.
- **Тестовые пользователи** — `ivanov`, `cashier`, `controller` (пароль `Gorod-2026`).
- **Redis** работает без пароля (внутри сети `city`).

## 4. Ссылка на тег

https://github.com/MaxiMM6/IB-24-1/releases/tag/snapshot-v1.0
```
