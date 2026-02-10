# Обзор API

TaskTracker предоставляет учебный REST API для автоматизации операций с задачами: создание, просмотр, обновление и удаление.

> Примечание: это демонстрационный API для учебной документации. Поля, статусы и примеры условные.

## Базовый URL

`https://api.tasktracker.example.com/v1`

## Формат запросов и ответов

- Формат данных: JSON
- Кодировка: UTF-8
- Даты (если используются) — ISO 8601, например: `2026-02-10T12:00:00Z`

## Аутентификация

API использует токен доступа (Bearer Token).

Заголовок авторизации (пример):

    Authorization: Bearer <TOKEN>

Если токен отсутствует или неверный, сервер возвращает:
- 401 Unauthorized

## Общие заголовки

Для запросов с телом (POST/PATCH/PUT) используйте:

    Content-Type: application/json

## Коды ответов

- 200 OK — запрос выполнен успешно
- 201 Created — ресурс создан
- 204 No Content — выполнено, но тело ответа отсутствует (например, при удалении)
- 400 Bad Request — некорректные параметры запроса
- 401 Unauthorized — требуется авторизация / неверный токен
- 403 Forbidden — недостаточно прав
- 404 Not Found — ресурс не найден
- 500 Internal Server Error — ошибка сервера

## Модель данных (пример)

Пример объекта **Task**:

    {
      "id": 101,
      "title": "Проанализировать требования",
      "description": "Собрать и задокументировать требования к новому модулю",
      "status": "in_progress",
      "priority": "high",
      "assignee": "saida",
      "created_at": "2026-02-10T10:00:00Z",
      "updated_at": "2026-02-10T11:20:00Z"
    }

Допустимые значения (учебный пример):

- status: new, in_progress, review, done, blocked
- priority: low, medium, high

## Быстрые примеры запросов

### Получить список задач

    curl -H "Authorization: Bearer <TOKEN>" ^
      https://api.tasktracker.example.com/v1/tasks

### Создать задачу

    curl -X POST ^
      -H "Authorization: Bearer <TOKEN>" ^
      -H "Content-Type: application/json" ^
      -d "{ \"title\": \"Создать документацию\", \"description\": \"Заполнить основные страницы MkDocs\", \"assignee\": \"saida\", \"priority\": \"medium\" }" ^
      https://api.tasktracker.example.com/v1/tasks

### Обновить статус задачи

    curl -X PATCH ^
      -H "Authorization: Bearer <TOKEN>" ^
      -H "Content-Type: application/json" ^
      -d "{ \"status\": \"done\" }" ^
      https://api.tasktracker.example.com/v1/tasks/101

## Ошибки (пример)

Если запрос составлен неверно, сервер может вернуть:

    {
      "error": "ValidationError",
      "message": "Поле title обязательно",
      "details": {
        "title": "required"
      }
    }

## Следующий раздел

Подробные эндпоинты см. здесь: [Эндпоинты задач](./endpoints/tasks.md).
