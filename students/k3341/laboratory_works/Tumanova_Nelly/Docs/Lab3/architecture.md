# Архитектура

Проект разделён на приложения Django по предметным областям. Такое деление позволяет изолировать изменения: правка оклада затрагивает только `people`, изменение расписания — только `routes` и `operations`.

## Приложения

| Приложение | Ответственность | Основные модели |
|---|---|---|
| `accounts` | Пользователи системы, JWT, регистрация, профиль | стандартный `User` |
| `people` | Водители, персоны, классы, простои | `Person`, `DriverClass`, `Driver`, `DriverDowntime` |
| `fleet` | Автобусы, типы, простои | `BusType`, `Bus`, `BusDowntime` |
| `routes` | Маршрутная сеть | `Route`, `Direction`, `MovementInterval`, `BusStop`, `DirectionStop` |
| `operations` | Эксплуатация и отчёты | `BusRoute`, `DriverBus`, `Flight` |

## Зависимости между приложениями

`operations` зависит от `people`, `fleet` и `routes`. Обратные зависимости отсутствуют: `people` и `fleet` не импортируют `operations` на уровне модулей.

Циклические зависимости разорваны двумя способами:

- импорт внутри метода (`get_queryset` в `DriverViewSet` и `BusViewSet`);
- сигналы в `operations/signals.py`, зарегистрированные в `OperationsConfig.ready()`.

## Сигналы

В `operations/signals.py` два обработчика `post_save`:

- **`close_driver_assignments`** — при заполнении `Driver.termination_date` закрывает активные закрепления водителя за автобусами (`DriverBus.end_date`).
- **`close_bus_assignments`** — при списании автобуса (`Bus.is_active = False`) закрывает его закрепления за маршрутами (`BusRoute`) и водителями (`DriverBus`).

Сигналы находятся в `operations`, потому что именно это приложение знает о связях между людьми, автобусами и маршрутами.

## Валидация

- `BusRoute.clean()` и `DriverBus.clean()` проверяют, что автобус не списан, водитель не уволен, дата окончания не раньше даты начала.
- `save()` вызывает `clean()` перед сохранением.
- Сериализаторы `BusRouteSerializer` и `DriverBusSerializer` дублируют проверки в `validate()`, чтобы DRF возвращал 400, а не 500.

## Версионирование расписания

`MovementInterval` содержит `valid_from` и `valid_to`. Слоты времени на дату строятся только по интервалам, действующим в этот день. При изменении расписания старый интервал закрывается, создаётся новый — история на прошлые даты не меняется.

## Определение типа дня

Тип дня (`weekday`, `weekend`, `holiday`) определяется функцией `resolve_day_type` в `routes/views.py`:

- праздник — через `holidays.Russia`;
- суббота и воскресенье — `weekend`;
- остальные — `weekday`.

Для праздников, если нет интервалов с `day_type='holiday'`, используются интервалы выходного дня.

