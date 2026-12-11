# my-fastapi-project
# FastAPI микросервисы: ToDo и Short URL

Два независимых FastAPI-приложения с хранением данных в SQLite.
Документация каждого сервиса: http://localhost:8000/docs и http://localhost:8001/docs

## Запуск через Docker

```bash
docker volume create todo_data
docker volume create shorturl_data

docker build -t <ваш_логин>/todo-service:latest todo_app/
docker build -t <ваш_логин>/shorturl-service:latest shorturl_app/

docker run -d --name todo -p 8000:80 -v todo_data:/app/data <ваш_логин>/todo-service:latest
docker run -d --name shorturl -p 8001:80 -v shorturl_data:/app/data <ваш_логин>/shorturl-service:latest