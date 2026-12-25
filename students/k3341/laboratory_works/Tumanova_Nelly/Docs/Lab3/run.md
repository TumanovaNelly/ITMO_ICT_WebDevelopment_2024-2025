# Запуск и проверка

## Установка

```bash
python -m venv .venv
source .venv/bin/activate  # Windows: .venv\Scripts\activate
pip install -r requirements.txt
python manage.py migrate
python manage.py createsuperuser
```

## Запуск

```bash
python manage.py runserver
```

Сервер: `http://127.0.0.1:8000/`.

## Проверка через Swagger

1. Открыть `http://127.0.0.1:8000/api/docs/`.
2. Выполнить `POST /api/auth/register/` или `POST /api/auth/login/`.
3. Скопировать `access`.
4. Нажать **Authorize**, ввести `Bearer <access>`.
5. Выполнять запросы к защищённым ручкам.

## Проверка через curl

```bash
curl -X POST http://127.0.0.1:8000/api/auth/login/ \
  -H "Content-Type: application/json" \
  -d '{"username":"dispatcher","password":"secret123"}'
```

С токеном:

```bash
curl http://127.0.0.1:8000/api/people/drivers/ \
  -H "Authorization: Bearer <access>"
```

## Админка

`http://127.0.0.1:8000/admin/` — корректировка БД: новые водители, списание автобусов, маршруты, интервалы, рейсы.