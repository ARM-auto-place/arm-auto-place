# Запуск инфраструктуры ARM-auto-place

Вся инфраструктура поднимается из этой директории из опубликованных в GHCR
образов (`ghcr.io/arm-auto-place/<сервис>:<git-тег>`).

## Первый запуск

```bash
cd deploy
cp .env.example .env                 # заполните пароли (CHANGE_ME) и версии
cp photo-advisor.env.example photo-advisor.env   # секреты photo-advisor (см. ниже)
cp cv-number-blur.env.example cv-number-blur.env # Kafka/S3 для cv-number-blur
echo "$GHCR_TOKEN" | docker login ghcr.io -u <github-user> --password-stdin  # если образы приватные (read:packages)
docker compose config -q             # проверка конфигурации
docker compose pull
docker compose up -d
docker compose ps                    # все healthcheck должны стать healthy
```

Порядок старта обеспечивается `depends_on`: БД (healthy) → миграции
(`service_completed_successfully`) → `access` (healthy) → `auth`, `chats`,
`users` и `auto`.

## Последующий запуск
```bash
set -a && source .env && set +a  
docker compose up -d   или docker-compose up -d  
```
## Версии сервисов

Версия каждого сервиса — переменная `<SERVICE>_VERSION` в `.env`, равная Git-тегу
репозитория сервиса (например `AUTH_VERSION=v1.2.0` → `ghcr.io/arm-auto-place/auth:v1.2.0`).

## Обновление одного сервиса (остальные не трогаются)

```bash
# 1. разработчик ставит тег в репозитории сервиса: git tag v1.3.0 && git push origin v1.3.0
# 2. CI собирает и публикует образ в GHCR
# 3. на сервере:
sed -i 's/^AUTH_VERSION=.*/AUTH_VERSION=v1.3.0/' .env
docker compose pull auth
docker compose up -d auth
```

Перезапуск без обновления: `docker compose restart <service>`. Откат — вернуть
прежнее значение версии и повторить `pull` + `up -d <service>`.

## Секреты

- `.env`, `photo-advisor.env` и `cv-number-blur.env` в Git не попадают (`.gitignore`).
- Для production храните значения в секрет-хранилище CI/сервера и генерируйте `.env` при деплое.
- `photo-advisor.env` — на основе `.env.example` репозитория PhotoAdvisor (S3, SERVICE_TOKEN, Kafka).
  Модели для photo-advisor кладутся в volume `photo_advisor_models`.

## Данные

Данные БД хранятся в именованных volumes (`postgres_*_data`) и переживают
`docker compose down`. Удаление данных — только `docker compose down -v`.

## Состав

| Сервис | Образ | Порт (127.0.0.1) |
|---|---|---|
| postgres-users / chats / cars / payments / assistant | postgres, pgvector | — |
| redis | redis | — |
| migrate-* | migrations-<users\|chats\|cars\|payments> | — |
| access | access | — (внутренний) |
| auth | auth | 9000 |
| chats | chats | 8086 |
| users | users | 8083 |
| auto | auto | 8084 |
| assistant-bot | assistant_bot | 8000 |
| photo-advisor | photoadvisor | 8001 |
| cv-number-blur | cv-number-blur (worker, без HTTP) | — |
| web-maintenance (profile `maintenance`) | web_maintenance | 8080 |

`admin`, `web_customer`, `web_dealer`, `web_admin`, `web_landing`, `web_packages` —
репозитории-заготовки; добавим их после появления исходников и команд запуска.

## CI/CD

Reusable workflows лежат в `.github/workflows/` этого репозитория
(`go-ci.yml`, `node-ci.yml`, `python-ci.yml`, `docker-build.yml`).
Пример подключения в сервисе — см. корневой README.
