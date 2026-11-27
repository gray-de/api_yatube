# Yatube API

REST API для социальной платформы Yatube. API позволяет получать и публиковать посты, добавлять к ним комментарии и просматривать сообщества (группы). Доступ к API защищён токен-аутентификацией.

## Возможности

- просмотр, создание, изменение и удаление публикаций;
- просмотр списка сообществ и информации о сообществе;
- просмотр, создание, изменение и удаление комментариев к публикации;
- загрузка изображения для публикации;
- проверка прав автора при изменении и удалении собственных постов и комментариев.

Все маршруты API находятся под префиксом `/api/v1/`. Запросы к API требуют аутентификации.

## Технологии

- Python
- Django 3.2
- Django REST Framework 3.12
- SQLite
- pytest и pytest-django

Точные версии зависимостей перечислены в [requirements.txt](requirements.txt).

## Установка и запуск

Клонируйте репозиторий и перейдите в него:

```bash
git clone https://github.com/gray-de/api_yatube.git
cd api_yatube
```

Создайте и активируйте виртуальное окружение, затем установите зависимости:

```bash
python -m venv venv
```

Linux/macOS:

```bash
source venv/bin/activate
```

Windows PowerShell:

```powershell
.\venv\Scripts\Activate.ps1
```

Установка пакетов и запуск Django:

```bash
python -m pip install --upgrade pip
pip install -r requirements.txt
cd yatube_api
python manage.py migrate
python manage.py runserver
```

После запуска сервер будет доступен по адресу http://127.0.0.1:8000/. Для доступа к административной панели создайте администратора командой `python manage.py createsuperuser` из каталога `yatube_api`; панель находится по адресу `/admin/`.

## Аутентификация

Получите токен, отправив имя пользователя и пароль:

```http
POST /api/v1/api-token-auth/
Content-Type: application/json

{
  "username": "имя_пользователя",
  "password": "пароль"
}
```

В ответ API вернёт токен:

```json
{"token": "ваш_токен"}
```

Передавайте его в заголовке каждого запроса:

```http
Authorization: Token ваш_токен
```

Например, получить список публикаций можно так:

```bash
curl -H "Authorization: Token ваш_токен" http://127.0.0.1:8000/api/v1/posts/
```

## Эндпоинты

Укажите завершающий слеш в URL.

| Метод | URL | Назначение |
|---|---|---|
| `GET` | `/api/v1/posts/` | Список публикаций |
| `POST` | `/api/v1/posts/` | Создать публикацию |
| `GET` | `/api/v1/posts/{post_id}/` | Получить публикацию |
| `PUT`, `PATCH` | `/api/v1/posts/{post_id}/` | Изменить публикацию |
| `DELETE` | `/api/v1/posts/{post_id}/` | Удалить публикацию |
| `GET` | `/api/v1/groups/` | Список сообществ |
| `GET` | `/api/v1/groups/{group_id}/` | Информация о сообществе |
| `GET` | `/api/v1/posts/{post_id}/comments/` | Комментарии к публикации |
| `POST` | `/api/v1/posts/{post_id}/comments/` | Добавить комментарий |
| `GET` | `/api/v1/posts/{post_id}/comments/{comment_id}/` | Получить комментарий |
| `PUT`, `PATCH` | `/api/v1/posts/{post_id}/comments/{comment_id}/` | Изменить комментарий |
| `DELETE` | `/api/v1/posts/{post_id}/comments/{comment_id}/` | Удалить комментарий |

Создавая публикацию, передайте обязательное поле `text`; поля `author` и `pub_date` назначаются сервером. Для комментария требуется `text`; автор и публикация также назначаются сервером. У публикации можно указать `group` и `image`.

Пример создания публикации:

```bash
curl -X POST http://127.0.0.1:8000/api/v1/posts/ \
  -H "Authorization: Token ваш_токен" \
  -H "Content-Type: application/json" \
  -d '{"text": "Моя первая публикация"}'
```

Создавать сообщества через API нельзя; они добавляются через Django Admin. Для своих публикаций и комментариев доступны изменение и удаление.

## Тесты

Запустите тесты из корня репозитория:

```bash
pytest
```

## Postman

В каталоге [postman_collection](postman_collection/) находится коллекция запросов и инструкция по её запуску. Скрипт `set_up_data.sh` подготавливает тестовые данные и очищает существующую базу данных, поэтому запускайте его только если готовы сбросить локальные данные.
