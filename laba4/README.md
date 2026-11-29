## Архитектура проекта

Разделила приложение на три слоя (`HTTP-запрос → Handler → Service → Repository → SQLite`) и настроила сборку зависимостей (Dependency Injection) в функции `create_app()`.

| Слой | Файл | За что отвечает |
|---|---|---|
| Handler | `app/handlers/user_handler.py` | приём HTTP-запроса, валидация формата, вызов сервиса, возврат ответа и статуса |
| Service | `app/services/user_service.py` | бизнес-правила, хэширование пароля, вызов `EmailService` |
| Repository | `app/repositories/user_repository.py` | параметризованные SQL-запросы к базе данных (`?`) |

**Структура проекта:**
```text
laba4/
├── run.py                    # точка входа
├── Dockerfile
├── docker-compose.yml
├── requirements.txt
└── app/
    ├── __init__.py           # create_app(): сборка зависимостей
    ├── config.py             # настройки из переменных окружения
    ├── logging_config.py
    ├── errors.py             # доменные ошибки
    ├── models.py             # модель User
    ├── db.py                 # подключение к SQLite
    ├── validators.py         # валидация входных данных
    ├── handlers/
    ├── services/
    └── repositories/
```

## Конфигурация через переменные окружения

Настройки читаются при старте приложения в `app/config.py`:

| Переменная | По умолчанию | Назначение |
|---|---|---|
| `APP_HOST` | `0.0.0.0` | адрес сервера |
| `APP_PORT` | `5000` | порт |
| `DB_PATH` | `data/app.db` | путь к файлу БД |
| `LOG_LEVEL` | `INFO` | уровень логирования |
| `LOG_FILE` | `logs/app.log` | файл логов |
| `BLOCKED_EMAIL_DOMAINS` | `tempmail.com,mailinator.com` | запрещённые почтовые домены |
| `ENABLE_DEBUG_ROUTES` | `0` | маршрут `/debug/crash` (для теста 500 ошибки) |

Запуск сервера со стандартными настройками:

**Проверка смены конфигурации без изменения кода:**
Запустила сервер с другими параметрами:
```bash
APP_PORT=5001 DB_PATH=data/demo.db BLOCKED_EMAIL_DOMAINS=spam.org python run.py
```

Домен `spam.org` теперь блокируется (`409`, `BUSINESS_RULE_VIOLATION`):

Домен `mailinator.com` больше не блокируется и проходит успешно (`201`):

## База данных

Подключила SQLite (таблица `users` создаётся автоматически при старте). Файл базы данных в папке `data`:

Содержимое таблицы `users` после операций создания, обновления и удаления (пароли хранятся в виде хэша):

## Проверка работы API

Проверка маршрутов и обработки ошибок после рефакторинга:

| Операция | Результат | Скриншот |
|---|---|---|

## Docker

В `docker-compose.yml` переменные передаются через `environment`, база данных вынесена в том `db_data` (чтобы не удалялась при перезапуске), а логи — в папку `./logs`:

```yaml
services:
  api:
    build: .
    container_name: web-lab4
    ports:
      - "5000:5000"
    environment:
      - DB_PATH=/app/data/app.db
      - BLOCKED_EMAIL_DOMAINS=tempmail.com,mailinator.com
    volumes:
      - db_data:/app/data
      - ./logs:/app/logs
volumes:
  db_data:
```

Сборка и запуск контейнера (`docker compose up -d --build`):

Состояние контейнера (`docker compose ps`):

Проверка API в контейнере (создание пользователя `201` и получение списка `200`):

Проверка сохранения данных после перезапуска (`docker compose restart`) — созданный пользователь остался в списке:

Логи контейнера (видны запросы, имитация отправки письма `Welcome email sent` и перезапуск сервера):