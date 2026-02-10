# Установка для разработки

Этот раздел объясняет, как запустить документацию локально (учебный сценарий).

## Требования

- Python 3.7+
- pip
- Git (опционально)

## Установка MkDocs

Рекомендуется использовать виртуальное окружение.

### Windows (PowerShell)

    python -m venv venv
    Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
    .\venv\Scripts\Activate.ps1
    python -m pip install --upgrade pip
    pip install mkdocs mkdocs-material

## Локальный запуск

Из корня проекта документации:

    mkdocs serve

Откройте:
`http://127.0.0.1:8000/`

## Сборка сайта

    mkdocs build

Готовый сайт появится в папке `site/`.

## Частые проблемы

- Если PowerShell блокирует активацию окружения, используйте:
  `Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass`
- Если страницы не находятся, проверьте пути в mkdocs.yml (nav) и имена файлов.
