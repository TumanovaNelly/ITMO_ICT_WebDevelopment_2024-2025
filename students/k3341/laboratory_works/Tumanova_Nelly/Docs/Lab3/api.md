# API

Базовый префикс — `/api/`. Аутентификация — JWT: заголовок `Authorization: Bearer <access>`.

## Пользователи и авторизация

| Метод | URL | Описание |
|---|---|---|
| POST | `/api/auth/login/` | Вход, возвращает `access`, `refresh` |
| POST | `/api/auth/refresh/` | Обновить `access` |
| POST | `/api/auth/register/` | Регистрация |
| GET | `/api/auth/me/` | Текущий пользователь |
| PATCH | `/api/auth/me/` | Изменить `email`, `first_name`, `last_name` |

## Водители

| Метод | URL | Описание |
|---|---|---|
| GET/POST | `/api/people/drivers/` | Список / создание |
| GET/PUT/PATCH/DELETE | `/api/people/drivers/<id>/` | Водитель по id |
| GET | `/api/people/drivers/by-class/` | Количество по классам |
| GET | `/api/people/drivers/active/` | Активные водители |
| GET/POST | `/api/people/driver-classes/` | Классы водителей |
| GET/POST | `/api/people/driver-downtimes/` | Простои |
| GET | `/api/people/driver-downtimes/by-date/?date=` | Простои на дату |

Фильтры `GET /api/people/drivers/`:

- `on_date=YYYY-MM-DD` — статус, стаж, возраст, оклад на дату;
- `status=active|fired|all` — работающие, уволенные, все;
- `driver_class=<id>` — класс;
- `experience_min`, `experience_max` — стаж;
- `age_min`, `age_max` — возраст.

## Автобусы

| Метод | URL | Описание |
|---|---|---|
| GET/POST | `/api/fleet/buses/` | Список / создание |
| GET/PUT/PATCH/DELETE | `/api/fleet/buses/<id>/` | Автобус по id |
| POST | `/api/fleet/buses/<id>/decommission/` | Списать |
| GET/POST | `/api/fleet/bus-types/` | Типы |
| GET/POST | `/api/fleet/downtimes/` | Простои |

Фильтры: `on_date`, `status`, `bus_type`, `driver`, `age_min`, `age_max`.

## Маршруты

| Метод | URL | Описание |
|---|---|---|
| GET/POST | `/api/routes/routes/` | Список / создание |
| GET/PUT/PATCH/DELETE | `/api/routes/routes/<id>/` | Маршрут по id |
| GET | `/api/routes/routes/<id>/day/?on_date=` | Расписание на день: направления, слоты, рейсы, автобусы |
| GET/POST | `/api/routes/directions/` | Направления |
| GET/POST | `/api/routes/intervals/` | Интервалы |
| GET/POST | `/api/routes/stops/` | Остановки |
| GET/POST | `/api/routes/direction-stops/` | Остановки направлений |

Фильтры: `direction=<id>` для интервалов и остановок, `route=<id>` для остановок.

## Эксплуатация

| Метод | URL | Описание |
|---|---|---|
| GET/POST | `/api/operations/bus-routes/` | Закрепления автобусов за маршрутами |
| GET/POST | `/api/operations/driver-bus/` | Закрепления водителей за автобусами |
| POST | `/api/operations/driver-bus/reassign/` | Пересадить водителя |
| GET/POST | `/api/operations/flights/` | Рейсы |
| POST | `/api/operations/flights/<id>/set-status/` | Сменить статус |

Фильтры: `bus`, `driver`, `on_date`, `date_from`, `date_to`.

## Документация Swagger

- `/api/schema/` — OpenAPI-схема;
- `/api/docs/` — Swagger UI.

Кнопка **Authorize** позволяет ввести `Bearer <access>` и выполнять запросы из интерфейса.
