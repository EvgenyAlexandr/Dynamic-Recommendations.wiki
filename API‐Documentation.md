# Документация REST API

## Swagger UI
После запуска приложения документация доступна по адресу:
`http://localhost:8080/swagger-ui.html`

## Основные эндпоинты

### GET /recommendation/{user_id}
Получить рекомендации для пользователя.

### POST /rule
Создать новое динамическое правило.

### GET /rule
Получить все правила.

### DELETE /rule/{id}
Удалить правило.

### GET /rule/stats
Получить статистику срабатываний.

### POST /management/clear-caches
Очистить кеш.