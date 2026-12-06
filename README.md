# Kittygram: контейнеры и CI/CD

Приложение для публикации фотографий котов и их достижений. Подготовлены
контейнеры Django/Gunicorn, React, Nginx и PostgreSQL 13, общие volumes
и GitHub Actions для проверок, публикации образов и уведомления в Telegram.
Исходник: https://github.com/yandex-praktikum/kittygram_final

## Локальный запуск в Docker

Требуются Docker Engine с работающим daemon и Docker Compose.
Из корня `kittygram_final`:

```bash
cp .env.example .env  # в этой рабочей копии .env уже создан
# Отредактируйте .env перед размещением в интернете.
docker compose config --quiet
docker compose up -d --build
docker compose ps
docker compose logs --tail=100 backend gateway
docker compose exec backend python manage.py createsuperuser
```

Откройте http://127.0.0.1:9000/kittygram/.
Админка: http://127.0.0.1:9000/kittygram/admin/.
API: http://127.0.0.1:9000/kittygram/api/.
Миграции и collectstatic выполняются автоматически перед запуском Gunicorn.
Контейнер frontend копирует сборку в static и штатно завершается с кодом 0;
gateway запускается после успешного копирования.

```bash
docker compose down
```

Команда сохраняет данные. Флаг `down -v` удаляет volumes и пользовательские
данные — для обычной остановки он не нужен.

## Архитектура

| Сервис | Образ | Назначение |
| --- | --- | --- |
| db | postgres:13 | База PostgreSQL, volume pg_data |
| backend | kittygram_backend | Django/Gunicorn:8000, volumes static и media |
| frontend | kittygram_frontend | Сборка React, копирование в volume static |
| gateway | kittygram_gateway | Nginx:80, static и media только для чтения |

Снаружи опубликован только gateway на `127.0.0.1:9000`. База и Gunicorn
доступны внутри Compose-сети. Nginx раздаёт React и изображения, передаёт
`/kittygram/api/` и `/kittygram/admin/` в Django. Префикс учтён в роутере React,
путях JS/CSS, API, изображениях, пагинации и ссылках админки.

## Переменные окружения и учётные данные

Полный пример — `.env.example`. Файл `.env` исключён из Git и архива.

| Параметр | Для чего нужен |
| --- | --- |
| POSTGRES_DB, POSTGRES_USER, POSTGRES_PASSWORD | Создание БД и подключение Django |
| DB_ENGINE=postgresql, DB_HOST=db, DB_PORT=5432 | Подключение внутри Docker |
| DJANGO_SECRET_KEY | Ключ Django; замените при публикации |
| DJANGO_DEBUG=False | Рабочий режим без отладочных страниц |
| DJANGO_ALLOWED_HOSTS | Домены/IP через запятую |
| DJANGO_CSRF_TRUSTED_ORIGINS | Полные доверенные адреса с http/https |
| DJANGO_SCRIPT_NAME=/kittygram | Внешний префикс приложения |
| DOCKERHUB_USERNAME, IMAGE_TAG | Аккаунт и тег опубликованных образов |

В локальном примере пользователь БД: `kittygram`, пароль:
`kittygram-local-db-password`. В CI для тестовой БД используется пользователь
`kittygram`, пароль `kittygram-ci-password`. Это параметры PostgreSQL, ими
нельзя войти на сайт. Пользователя сайта создайте через регистрацию или
`createsuperuser`. Тест `cats/tests.py` создаёт временного `auth_user` без
пригодного для входа пароля и использует принудительную аутентификацию.

## GitHub Actions и Docker Hub

Workflow: `.github/workflows/main.yml`. Копия для проверки задания:
`kittygram_workflow.yml` (содержимое должно совпадать).

На pull request в main выполняются тесты. При push в main или ручном
запуске из main после успешных проверок собираются и публикуются три образа:

```text
DOCKERHUB_USERNAME/kittygram_backend:latest
DOCKERHUB_USERNAME/kittygram_frontend:latest
DOCKERHUB_USERNAME/kittygram_gateway:latest
```

Каждый образ также получает тег с SHA коммита. Бэкенд проверяется Ruff,
Django-тест запускается с PostgreSQL; фронтенд проходит Jest и production build.

Добавьте в GitHub → Settings → Secrets and variables → Actions → Secrets:

| Secret | Значение |
| --- | --- |
| DOCKERHUB_USERNAME | Ваш логин Docker Hub |
| DOCKERHUB_TOKEN | Access token Docker Hub с правом записи |
| TELEGRAM_BOT_TOKEN | Токен вашего Telegram-бота |
| TELEGRAM_CHAT_ID | ID чата для уведомления |

При отсутствии Telegram secrets уведомление пропускается с сообщением в логах.
Их нужно заполнить для выполнения требования задания об уведомлении.
Никаких токенов или внешних учётных данных в коде нет.

## Размещение рядом с Taski

На сервере установите Docker и Compose, подготовьте `~/kittygram/.env`
с рабочими секретами, доменом в ALLOWED_HOSTS и HTTPS-адресом в
CSRF_TRUSTED_ORIGINS. Скопируйте `docker-compose.production.yml`.

```bash
cd ~/kittygram
docker compose -f docker-compose.production.yml pull
docker compose -f docker-compose.production.yml up -d
```

Для production используется конфигурация без build — образы из Docker Hub.
В существующий server-блок системного Nginx включите содержимое
`nginx/host-location.conf`. Существующие маршруты Taski сохраняются.
Проверьте `sudo nginx -t`, затем перезагрузите Nginx. `/kittygram/`
будет направляться в контейнеры, остальные пути продолжит обслуживать Taski.
Публичный адрес: `http://IP_СЕРВЕРА/kittygram/` или HTTPS с настроенным доменом.
Проверки из исходного репозитория ожидают именно HTTPS.

Автодеплой можно включить после подготовки сервера: переменная Actions
`DEPLOY_ENABLED=true`, environment `production` и secrets:
`SSH_HOST`, `SSH_USER`, `SSH_PORT` (обычно 22), `SSH_PRIVATE_KEY`,
`SSH_KNOWN_HOSTS` (проверенный host key сервера). SSH-пользователю нужен доступ
к Docker. Workflow копирует production Compose и запускает образы с SHA
текущего коммита. `.env` хранится на сервере и не перезаписывается из CI.

## Проверки и сдача

Для локальной проверки Python-кода без Docker, из корня проекта:

```bash
python3.12 -m venv .venv
source .venv/bin/activate
python -m pip install -r backend/requirements.txt
ruff check backend
python backend/manage.py check
python backend/manage.py makemigrations --check --dry-run
python backend/manage.py test cats --verbosity 2
python -m pytest tests/test_files.py
```

Без DB_ENGINE используется SQLite. В Docker и CI явно задан PostgreSQL.
В этой рабочей копии `.venv` уже подготовлено для локальных проверок.

Проверка фронтенда:

```bash
cd frontend
npm ci
CI=true npm test -- --watchAll=false --runInBand
PUBLIC_URL=/kittygram REACT_APP_API_URL=/kittygram npm run build
```

Файл `tests.yml` пока содержит пустые поля. После публикации заполните его
по `tests.yml.example`: repo_owner, taski_domain, kittygram_domain,
dockerhub_username. После этого `python -m pytest` проверяет не только файлы,
но и реальные внешние сайты и образы Docker Hub. Подставлять выдуманные
адреса для прохождения этих тестов не нужно.

Точный статус выполненных проверок и оставшихся действий — в `ПРОВЕРКА.md`.
