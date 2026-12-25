# PC ARCHITECT — Документация

Требования, роадмапа, архитектура приложения, схема PostgreSQL и описание HTTP API конфигуратора ПК.

## Репозитории проекта

- [Фронтенд](https://github.com/Percents00/pc-architect-frontend)
- [Бэкенд](https://github.com/Percents00/pc-architect-backend)

## Запуск

Разместите папки `pc-architect-frontend`, `pc-architect-backend` и `pc-architect-docs` рядом. Подготовьте `.env` в папке бэкенда и запустите приложение по [инструкции](database.md). Откройте [http://127.0.0.1:8080/](http://127.0.0.1:8080/).

## Файлы

| Файл | Назначение |
| --- | --- |
| [docs.md](docs.md) | Функциональные, нефункциональные и бизнес-требования, роадмапа по лабораторным работам |
| [architecture.md](architecture.md) | Устройство приложения, таблицы и связи, авторизация, API и проверка совместимости |
| [database.md](database.md) | Первая установка, обычный запуск и частые ошибки |
| [deployment.md](deployment.md) | Настройка GitHub Actions и автоматическое обновление сайта на VPS |
| [get_project.py](get_project.py) | Загрузка трёх репозиториев в новую или пустую папку |

Форматы запросов и ответов приведены в [контракте API](https://github.com/Percents00/pc-architect-frontend/blob/main/docs/API_CONTRACT.md), сценарии для демонстрации — в [проверке проекта](https://github.com/Percents00/pc-architect-frontend/blob/main/docs/AUDIT.md).
