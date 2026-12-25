# Отчёты диспетчера

Все отчёты находятся в `operations/reports/` и доступны по `/api/operations/reports/...`.

## Водители на маршруте

`GET /api/operations/reports/drivers-on-route/<route_id>/`

Возвращает водителей, закреплённых за автобусами, которые привязаны к маршруту, с датами закрепления и рейсами на направлении маршрута.

## Время движения по маршрутам

`GET /api/operations/reports/route-times/`

Для каждого направления: минимальное `start_time` и максимальное `end_time` по интервалам движения. Если интервалов нет — направление пропускается.

## Общая протяжённость

`GET /api/operations/reports/total-length/`

Сумма `distance_from_prev` по всем `DirectionStop`. Возвращает `{total_duration_min: <число>}`.

## Не вышли на линию

`GET /api/operations/reports/not-on-line/?date=YYYY-MM-DD`

Для активных автобусов без рейса на дату проверяется:

- есть ли `BusDowntime` на дату → причина «неисправность»;
- есть ли активное `DriverBus` → если нет, причина «отсутствие водителя»;
- иначе — «не назначен».

## Водители по классам

`GET /api/operations/reports/drivers-by-class/`

Количество активных водителей (`termination_date is null`) по классам. Уникальные персоны (`distinct=True`).

## Сводный отчёт по типам автобусов

`GET /api/operations/reports/summary-report/`

Для каждого `BusType`:

- `bus_type`, `capacity`, `buses_count`;
- `routes` — маршруты, обслуживаемые автобусами типа, с списками автобусов и водителей;
- `total_route_length` — суммарная протяжённость маршрутов;
- `drivers_count`, `avg_experience`, `avg_age`.

Средние значения считаются в Python, потому что `experience_years` и `age` — свойства модели, а не поля БД.

