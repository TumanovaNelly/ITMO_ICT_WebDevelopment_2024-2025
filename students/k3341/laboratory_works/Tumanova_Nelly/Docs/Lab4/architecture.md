# Архитектура

## Слои

| Слой | Где | Назначение |
|---|---|---|
| API | `src/api/` | Запросы к бэкенду, интерцепторы |
| Состояние | `src/stores/` | Pinia-стор авторизации |
| Роутинг | `src/router/` | Маршруты и navigation guard |
| UI-компоненты | `src/components/ui/` | Переиспользуемые карточки, бейджи, фильтры, календарь |
| Layout | `src/components/layout/` | Сайдбар и обёртка контента |
| Страницы | `src/views/` | Экраны разделов |

## Роутинг

| Путь | Имя | Компонент | Публичный |
|---|---|---|---|
| `/login` | `login` | `LoginView` | да |
| `/register` | `register` | `RegisterView` | да |
| `/buses` | `buses` | `BusesView` | нет |
| `/buses/new` | `bus-create` | `BusFormView` | нет |
| `/buses/:id` | `bus-detail` | `BusDetailView` | нет |
| `/drivers` | `drivers` | `DriversView` | нет |
| `/drivers/new` | `driver-create` | `DriverFormView` | нет |
| `/drivers/:id` | `driver-detail` | `DriverDetailView` | нет |
| `/routes` | `routes` | `RoutesView` | нет |
| `/routes/:id` | `route-detail` | `RouteDetailView` | нет |
| `/directions/:id` | `direction-detail` | `DirectionDetailView` | нет |
| `/profile` | `profile` | `ProfileView` | нет |

## Guard

`router.beforeEach` проверяет:

- если маршрут не публичный и `auth.isAuthenticated === false` — редирект на `/login?redirect=<исходный путь>`;
- если маршрут публичный и пользователь уже залогинен — редирект на `/buses`.

## Layout

- `App.vue` рендерит `RouterView` без layout для публичных маршрутов и `AppLayout` для остальных.
- `AppLayout` — flex-контейнер: `AppSidebar` слева, `RouterView` справа.
- `AppSidebar` — `position: sticky`, иконки разделов, внизу — аватар пользователя (или инициалы), ссылка на профиль.

## Стили

Все цвета, отступы, радиусы и размеры шрифтов вынесены в `src/styles/_variables.scss`. В компонентах используются только переменные, «магических» чисел нет.

Чёрно-белая палитра: `$color-text` (чёрный), `$color-bg` (белый), `$color-bg-soft` (светло-серый). Цвета статусов: зелёный (`$status-success`), жёлтый (`$status-warning`), красный (`$status-danger`), серый (`$status-neutral`).
