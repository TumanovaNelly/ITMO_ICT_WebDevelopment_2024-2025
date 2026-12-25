# Авторизация

Реализована через **JWT** (`djangorestframework-simplejwt`).

## Настройки

```python
REST_FRAMEWORK = {
    'DEFAULT_AUTHENTICATION_CLASSES': (
        'rest_framework_simplejwt.authentication.JWTAuthentication',
    ),
    'DEFAULT_PERMISSION_CLASSES': (
        'rest_framework.permissions.IsAuthenticated',
    ),
    'DEFAULT_SCHEMA_CLASS': 'drf_spectacular.openapi.AutoSchema',
}

SIMPLE_JWT = {
    'ACCESS_TOKEN_LIFETIME': timedelta(hours=1),
    'REFRESH_TOKEN_LIFETIME': timedelta(days=7),
    'AUTH_HEADER_TYPES': ('Bearer',),
}
```

Все ViewSet'ы по умолчанию требуют токен. Исключения:

- `RegisterView` — `AllowAny`;
- `TokenObtainPairView` (login), `TokenRefreshView` — `AllowAny`;
- `SpectacularAPIView`, `SpectacularSwaggerView` — `AllowAny`.

## Сценарий

1. `POST /api/auth/register/` с `{username, password, email, first_name, last_name}` — создаётся пользователь.
2. `POST /api/auth/login/` с `{username, password}` — возвращаются `access` и `refresh`.
3. Клиент прикладывает `Authorization: Bearer <access>` ко всем запросам.
4. По истечении часа `access` обновляется через `POST /api/auth/refresh/` с `{refresh}`.
5. Если `refresh` истёк — повторный вход.

## Изменение учётных данных

`PATCH /api/auth/me/` принимает `email`, `first_name`, `last_name`. `username` не меняется.

## Защита от CSRF

При JWT CSRF не используется: токен идёт в заголовке `Authorization`, а не в cookie. `SessionAuthentication` из `DEFAULT_AUTHENTICATION_CLASSES` убрана, поэтому CSRF-проверка не срабатывает.

## CORS

В `settings.py`:

```python
CORS_ALLOWED_ORIGINS = [
    'http://localhost:5173',
    'http://127.0.0.1:5173',
]
```

Vite проксирует `/api` на `http://127.0.0.1:8000`, поэтому в dev-режиме запросы идут с того же origin и CORS не мешает. Список origins нужен для прямых запросов с фронта без прокси.
