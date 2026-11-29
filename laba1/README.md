## Ход работы

Создала проект, настроила виртуальное окружение и установила Flask (из-за ошибки с SSL-сертификатом пришлось добавить флаги `--trusted-host`):

```bash
python -m venv .venv
.venv\Scripts\Activate.ps1
pip install flask
pip freeze > requirements.txt
```

Написала сервер на Flask (`app.py`) с тремя маршрутами (`/`, `/info`, `/echo`):

```python
import os
from flask import Flask, request, jsonify

app = Flask(__name__)
APP_NAME = os.getenv("APP_NAME", "local")

@app.route("/")
def index():
    return f"Hello from {APP_NAME}!"

@app.route("/info")
def info():
    return jsonify({
        "method": request.method,
        "path": request.path,
        "headers": dict(request.headers),
    })

@app.route("/echo", methods=["POST"])
def echo():
    return jsonify({"you_sent": request.get_json(silent=True)}), 201

if __name__ == "__main__":
    app.run(host="0.0.0.0", port=5000)
```
*Примечание: хост `0.0.0.0` указан, чтобы сервер был доступен снаружи Docker-контейнера.*

**Тестирование маршрутов:**

Запрос `GET /info` в браузере (вкладка Network). Статус `200 OK`, в заголовках видны параметры запроса и ответа, в Response пришел JSON:

Запрос к несуществующему адресу `/nothing` (вернул `404 NOT FOUND`):

POST-запрос на `/echo` с передачей JSON в теле (вернул статус `201`):

**Запуск через Docker:**

Написала `Dockerfile` (зависимости устанавливаются до копирования основного кода для кэширования слоев):

```dockerfile
FROM python:3.11-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY . .
EXPOSE 5000
CMD ["python", "app.py"]
```

Сборка образа командой `docker build -t web-lab1 .`:

Настроила `docker-compose.yml` (пробросила порт 5000, задала переменную окружения и примонтировала папку `data`):

```yaml
services:
  web:
    build: .
    container_name: web-lab1
    ports:
      - "5000:5000"
    environment:
      - APP_NAME=web-lab1
    volumes:
      - ./data:/app/data
    restart: unless-stopped
```

Запуск контейнера командой `docker compose up -d --build`. Сервер успешно открылся на `http://localhost:5000`:

Проверка состояния контейнера (`docker compose ps`), статус `Up`:

Логи контейнера (`docker compose logs`):

Логи в реальном времени (`docker compose logs -f web`) — виден GET-запрос со статусом 200 после обновления страницы:

Использование ресурсов (`docker stats`):