# Эндпоинты задач

Ниже описаны основные эндпоинты (учебный пример). Все примеры используют базовый URL:

`https://api.tasktracker.example.com/v1`

## GET /tasks — получить список задач

Описание: возвращает список задач.

Пример запроса:

    curl -H "Authorization: Bearer <TOKEN>" ^
      https://api.tasktracker.example.com/v1/tasks

Пример ответа:

    [
      {
        "id": 1,
        "title": "Проанализировать требования",
        "status": "in_progress",
        "assignee": "saida",
        "priority": "high"
      },
      {
        "id": 2,
        "title": "Сверстать документацию",
        "status": "new",
        "assignee": "saida",
        "priority": "medium"
      }
    ]

## GET /tasks/{id} — получить задачу по id

Описание: возвращает одну задачу.

Пример:

    curl -H "Authorization: Bearer <TOKEN>" ^
      https://api.tasktracker.example.com/v1/tasks/1

## POST /tasks — создать задачу

Описание: создаёт новую задачу.

Тело запроса (пример):

    {
      "title": "Создать документацию",
      "description": "Заполнить основные страницы MkDocs",
      "assignee": "saida",
      "priority": "medium"
    }

Пример запроса:

    curl -X POST ^
      -H "Authorization: Bearer <TOKEN>" ^
      -H "Content-Type: application/json" ^
      -d "{ \"title\": \"Создать документацию\", \"description\": \"Заполнить основные страницы MkDocs\", \"assignee\": \"saida\", \"priority\": \"medium\" }" ^
      https://api.tasktracker.example.com/v1/tasks

## PATCH /tasks/{id} — обновить задачу

Описание: частично обновляет задачу (например, статус или исполнителя).

Пример смены статуса:

    curl -X PATCH ^
      -H "Authorization: Bearer <TOKEN>" ^
      -H "Content-Type: application/json" ^
      -d "{ \"status\": \"review\" }" ^
      https://api.tasktracker.example.com/v1/tasks/1

Пример смены исполнителя:

    curl -X PATCH ^
      -H "Authorization: Bearer <TOKEN>" ^
      -H "Content-Type: application/json" ^
      -d "{ \"assignee\": \"ivan\" }" ^
      https://api.tasktracker.example.com/v1/tasks/1

## DELETE /tasks/{id} — удалить задачу

Описание: удаляет задачу по id.

Пример:

    curl -X DELETE ^
      -H "Authorization: Bearer <TOKEN>" ^
      https://api.tasktracker.example.com/v1/tasks/1

Примечание: набор полей и правил — учебный.
