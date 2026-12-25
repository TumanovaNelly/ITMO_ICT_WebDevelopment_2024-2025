# Взаимодействие с API

## Axios-инстанс

`src/api/http.js`:

```js
export const http = axios.create({
  baseURL: '/api',
  headers: { 'Content-Type': 'application/json' },
})
```

Vite проксирует `/api` на `http://127.0.0.1:8000`, поэтому в dev-режиме CORS не мешает.

## Модули API

| Файл | Что содержит |
|---|---|
| `api/auth.js` | `login`, `register`, `refreshToken`, `fetchMe`, `updateMe` |
| `api/drivers.js` | `fetchDrivers`, `fetchDriver`, `fetchDriverClasses`, `fetchPersons`, `createDriver` |
| `api/buses.js` | `fetchBuses`, `fetchBus`, `fetchBusTypes`, `createBus` |
| `api/routes.js` | `fetchRoutes`, `fetchRouteDay`, `fetchDirection` |
| `api/operations.js` | `fetchFlights`, `createFlight`, `updateFlight`, `fetchDriverBus` |

## Даты и статусы

Дата передаётся как query-параметр `on_date=YYYY-MM-DD`. От неё зависят:

- возраст, стаж, оклад водителя;
- возраст автобуса;
- статус (работает / неактивен / уволен / списан);
- закреплённые автобусы, водители, маршруты;
- слоты расписания.

Если `on_date` не передан, бэкенд считает от сегодняшней даты.

## Обработка ошибок

Интерцептор `http.js` вытаскивает сообщение из `response.data`:

- строка — как есть;
- `detail` — если есть;
- объект с ошибками полей — склеивает значения.

Страницы показывают это сообщение в блоке ошибки.

## Пагинация

DRF возвращает `{count, next, previous, results}`. Фронт читает `results` и `count`. Если `results` не массив — подставляет пустой список.
