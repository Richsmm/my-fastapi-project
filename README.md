# my-fastapi-project
# FastAPI микросервисы: ToDo и Short URL

Два независимых FastAPI-приложения с хранением данных в SQLite.
Документация каждого сервиса: http://localhost:8000/docs и http://localhost:8001/docs

## Запуск через Docker (основной способ)

Образы опубликованы на Docker Hub, поэтому достаточно выполнить:

```bash
docker run -d -p 8000:80 -v todo_data:/app/data richsmm2407/todo-service:latest
docker run -d -p 8001:80 -v shorturl_data:/app/data richsmm2407/shorturl-service:latest

## Запуск локально

# ToDo-сервис
cd todo_app
pip install -r requirements.txt
uvicorn main:app --host 0.0.0.0 --port 8000

# Short URL
cd shorturl_app
pip install -r requirements.txt
uvicorn main:app --host 0.0.0.0 --port 8001