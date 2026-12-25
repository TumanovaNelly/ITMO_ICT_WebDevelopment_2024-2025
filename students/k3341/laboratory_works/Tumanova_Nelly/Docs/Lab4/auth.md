# Авторизация

Реализована через JWT. Токены хранятся в `localStorage`: `access_token` и `refresh_token`.

## Pinia-стор `auth`

`src/stores/auth.js`:

- `access`, `refresh` — токены;
- `user` — объект текущего пользователя;
- `isAuthenticated` — `Boolean(access)`;
- `login(username, password)` — запрос `/api/auth/login/`, сохранение токенов, загрузка профиля;
- `register(payload)` — `/api/auth/register/`, затем автоматический вход;
- `loadMe()` — `/api/auth/me/`;
- `refreshAccess()` — `/api/auth/refresh/`;
- `logout()` — очистка токенов и пользователя.

## Интерцепторы axios

`src/api/http.js`:

- **request** — добавляет `Authorization: Bearer <access>`, если токен есть;
- **response** — при `401` и наличии `refresh` пытается обновить `access` и повторить исходный запрос. Если обновление не удалось — `logout()` и редирект на `/login`.

## Экраны

- **`LoginView`** — логин и пароль. После успеха — редирект на `route.query.redirect` или `/buses`.
- **`RegisterView`** — логин, email, имя, фамилия, пароль. После регистрации — автоматический вход и редирект на `/buses`.
- **`ProfileView`** — текущий логин (только чтение), email, имя, фамилия. Кнопка «Сохранить» вызывает `PATCH /api/auth/me/`. Кнопка «Выйти» очищает токены и ведёт на `/login`.

## Сайдбар

Для авторизованного пользователя внизу сайдбара — круглая аватарка (если есть `avatar`) или инициалы. Клик ведёт на `/profile`. Для неавторизованного сайдбар не рендерится: публичные страницы открываются без layout.
