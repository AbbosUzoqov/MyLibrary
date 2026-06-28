#  MyLibrary - Book Management API

RESTful API для управления библиотекой книг, построенный на FastAPI с использованием SQLite и Docker.

##  Возможности

- CRUD операции с книгами (Create, Read, Update, Delete)
- Поиск и фильтрация книг
- Валидация данных с помощью Pydantic
- Docker контейнеризация
- Автоматическая документация API (Swagger/ReDoc)
- Асинхронная работа с базой данных

## Технологии

- **FastAPI** - современный веб-фреймворк
- **SQLAlchemy** - ORM для работы с базой данных
- **SQLite** - легковесная реляционная БД
- **Pydantic** - валидация данных
- **Docker** - контейнеризация приложения
- **Uvicorn** - ASGI сервер

## Требования

- Docker и Docker Compose
- Или Python 3.11+ (для локального запуска)

## 🚀 Запуск с Docker

### 1. Клонирование репозитория

```bash
git clone https://github.com/AbbosUzoqov/MyLibrary.git
cd MyLibrary
