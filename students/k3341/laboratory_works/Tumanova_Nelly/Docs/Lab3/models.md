# Модели данных
![Схема БД](img/img.png)

## `people`

### `Person`

| Поле | Тип | Описание |
|---|---|---|
| `first_name` | `CharField(100)` | Имя |
| `last_name` | `CharField(100)` | Фамилия |
| `patronymic` | `CharField(100, blank)` | Отчество |
| `birth_date` | `DateField` | Дата рождения |

### `DriverClass`

| Поле | Тип | Описание |
|---|---|---|
| `class_name` | `CharField(50)` | Название класса |
| `base_salary` | `DecimalField` | Базовый оклад |

### `Driver`

| Поле | Тип | Описание |
|---|---|---|
| `person` | `FK(Person)` | Персона |
| `driver_class` | `FK(DriverClass)` | Класс |
| `hire_date` | `DateField` | Дата приёма |
| `termination_date` | `DateField(null)` | Дата увольнения |
| `EXPERIENCE_BONUS` | `int = 500` | Надбавка за год стажа |

Вычисляемые значения:

- `experience_years_on(date)` — стаж на дату;
- `age_on(date)` — возраст на дату;
- `salary` — `base_salary + experience_years * 500`.

### `DriverDowntime`

| Поле | Тип | Описание |
|---|---|---|
| `driver` | `FK(Driver)` | Водитель |
| `start_datetime` | `DateTimeField` | Начало простоя |
| `end_datetime` | `DateTimeField(null)` | Конец простоя |
| `reason` | `CharField(255)` | Причина |

## `fleet`

### `BusType`

| Поле | Тип | Описание |
|---|---|---|
| `name` | `CharField(100)` | Название типа |
| `capacity` | `PositiveIntegerField` | Общая вместимость |
| `seats_number` | `PositiveIntegerField` | Число сидячих мест |

### `Bus`

| Поле | Тип | Описание |
|---|---|---|
| `type` | `FK(BusType)` | Тип |
| `state_number` | `CharField(20, unique)` | Госномер |
| `manufacture_date` | `DateField` | Дата производства |
| `commission_date` | `DateField(null)` | Дата ввода в эксплуатацию |
| `is_active` | `BooleanField` | В эксплуатации |
| `decommission_date` | `DateField(null)` | Дата списания |

`age_on(date)` считает возраст от `manufacture_date`.

### `BusDowntime`

| Поле | Тип | Описание |
|---|---|---|
| `bus` | `FK(Bus)` | Автобус |
| `start_datetime` | `DateTimeField` | Начало простоя |
| `end_datetime` | `DateTimeField(null)` | Конец простоя |
| `reason` | `CharField(255)` | Причина |

## `routes`

### `Route`

| Поле | Тип | Описание |
|---|---|---|
| `name` | `CharField(100)` | Название маршрута |

### `Direction`

| Поле | Тип | Описание |
|---|---|---|
| `route` | `FK(Route)` | Маршрут |
| `name` | `CharField(255)` | Название направления |

Свойства: `total_distance` (сумма `distance_from_prev`), `stops_count`, `total_time` (сумма `duration_from_prev` + 3 минуты на остановку).

### `MovementInterval`

| Поле | Тип | Описание |
|---|---|---|
| `direction` | `FK(Direction)` | Направление |
| `day_type` | `CharField` | `weekday`, `weekend`, `holiday` |
| `start_time` | `TimeField` | Начало движения |
| `end_time` | `TimeField` | Конец движения |
| `interval_min` | `PositiveIntegerField` | Интервал, мин |
| `valid_from` | `DateField` | Начало действия |
| `valid_to` | `DateField(null)` | Конец действия |

### `BusStop`

| Поле | Тип | Описание |
|---|---|---|
| `name` | `CharField(255)` | Название остановки |
| `coordinates` | `CharField(100)` | Координаты |

### `DirectionStop`

| Поле | Тип | Описание |
|---|---|---|
| `direction` | `FK(Direction)` | Направление |
| `stop` | `FK(BusStop)` | Остановка |
| `order_number` | `PositiveIntegerField` | Порядок |
| `duration_from_prev` | `PositiveIntegerField` | Время от предыдущей, мин |
| `distance_from_prev` | `PositiveIntegerField` | Расстояние от предыдущей |

## `operations`

### `BusRoute`

| Поле | Тип | Описание |
|---|---|---|
| `bus` | `FK(Bus)` | Автобус |
| `route` | `FK(Route)` | Маршрут |
| `start_date` | `DateField` | Начало закрепления |
| `end_date` | `DateField(null)` | Конец закрепления |

### `DriverBus`

| Поле | Тип | Описание |
|---|---|---|
| `bus` | `FK(Bus)` | Автобус |
| `driver` | `FK(Driver)` | Водитель |
| `start_date` | `DateField` | Начало закрепления |
| `end_date` | `DateField(null)` | Конец закрепления |

### `Flight`

| Поле | Тип | Описание |
|---|---|---|
| `direction` | `FK(Direction)` | Направление |
| `driver` | `FK(Driver)` | Водитель |
| `bus` | `FK(Bus)` | Автобус |
| `start_date` | `DateField` | Дата рейса |
| `start_time` | `TimeField` | Время выезда |
| `status` | `CharField` | `planned`, `done`, `cancelled` |
| `message` | `TextField(blank)` | Сообщение |
