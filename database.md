# Установка и запуск

Для запуска сайта нужны Docker и Docker Compose. В Windows запустите Docker Desktop. Команды Docker Compose выполняются в PowerShell из папки `pc-architect-backend`.

## Получение проекта

Скачайте репозитории в соседние папки. Из общей папки выполните команды ниже.

```powershell
git clone https://github.com/Percents00/pc-architect-backend.git
git clone https://github.com/Percents00/pc-architect-frontend.git
git clone https://github.com/Percents00/pc-architect-docs.git
```

[compose.yaml](https://github.com/Percents00/pc-architect-backend/blob/main/compose.yaml) и [.env.example](https://github.com/Percents00/pc-architect-backend/blob/main/.env.example) находятся в папке бэкенда. Для запуска сайта достаточно репозиториев бэкенда и фронтенда.

## Первая установка

Перейдите из общей папки проекта в `pc-architect-backend`. Если файла `.env` ещё нет, создайте его из примера.

```powershell
Set-Location pc-architect-backend
if (-not (Test-Path .env)) {
    Copy-Item .env.example .env
}
```

Для `POSTGRES_PASSWORD` и `APP_SECRET_KEY` подготовьте две разные случайные строки. Их можно получить в PowerShell.

```powershell
1..2 | ForEach-Object {
    $bytes = New-Object byte[] 32
    $rng = [System.Security.Cryptography.RandomNumberGenerator]::Create()
    $rng.GetBytes($bytes)
    $rng.Dispose()
    [BitConverter]::ToString($bytes).Replace('-', '')
}
```

Первую строку укажите в `POSTGRES_PASSWORD`, вторую — в `APP_SECRET_KEY`. Для локального HTTP оставьте `SECURE_COOKIES=0`. При работе по HTTPS значение `1` включает атрибут `Secure` для cookie. Не включайте `.env` в репозиторий.

```powershell
docker compose up --build -d
docker compose ps
```

Compose запускает PostgreSQL 18, FastAPI и Nginx. База и пользователь — `pc_architect`. Бэкенд подключается к `db:5432`. При первом запуске с пустым томом PostgreSQL выполняет файлы из [sql](https://github.com/Percents00/pc-architect-backend/tree/main/sql) по порядку.

| Файл | Назначение |
| --- | --- |
| `01-schema.sql` | Таблицы пользователей, сеансов, категорий, комплектующих и сборок |
| `02-catalog.sql` | Начальное заполнение каталога |
| `03-expansion.sql` | Накопители SSD, характеристики процессоров, модели и цены |
| `04-banners.sql` | Таблица рекламы и два примера объявлений сторонних сервисов |

В начальном каталоге 8 категорий и 87 комплектующих. Откройте [http://127.0.0.1:8080/](http://127.0.0.1:8080/). Проверка Nginx — [/healthz](http://127.0.0.1:8080/healthz), проверка подключения FastAPI к БД — [/api/health/](http://127.0.0.1:8080/api/health/).

Для доступа к админ-панели зарегистрируйте пользователя и [выдайте права по email](https://github.com/Percents00/pc-architect-backend/blob/main/README.md#админ-панель-и-реклама).

## Обычный запуск

Запустите Docker Desktop. Выполните команду в папке `pc-architect-backend`.

```powershell
docker compose up -d
```

Остановка — `docker compose stop`. Docker Compose использует имя проекта `oop_pc_arch` и том `oop_pc_arch_postgres_data`. В этом томе сохраняются каталог, учётные записи, сборки и баннеры.

## После обновления проекта

При изменении кода или зависимостей пересоберите образы и запустите приложение.

```powershell
docker compose up --build -d
```

В заполненном томе PostgreSQL не запускает SQL-файлы автоматически. При изменении схемы сделайте резервную копию БД и примените нужные скрипты. Например, таблицу рекламных объявлений можно создать отдельно при работающем сервисе `db`.

```powershell
docker compose exec -T db psql -X -v ON_ERROR_STOP=1 -U pc_architect -d pc_architect -f /docker-entrypoint-initdb.d/04-banners.sql
```

Сверка предложений магазинов описана в [README бэкенда](https://github.com/Percents00/pc-architect-backend/blob/main/README.md#цены-и-источники).

## Подключение отдельной PostgreSQL

Для подключения к собственной БД укажите в `.env` переменную `DATABASE_URL`. Пример для PostgreSQL на компьютере с Docker Desktop — `postgresql://pc_user:ENCODED_PASSWORD@host.docker.internal:5432/pc_architect`. Специальные символы в пароле кодируются для URL. Переменные `POSTGRES_PASSWORD` и `APP_SECRET_KEY` оставьте заполненными.

Если база пустая, выполните в ней четыре SQL-файла в порядке из таблицы. Команда ниже запускает бэкенд и фронтенд с отдельной БД.

```powershell
docker compose up --build -d --no-deps backend frontend
```

## Локальная разработка в PowerShell

Для запуска без Docker нужны Python 3.14, PostgreSQL 18 и Node.js 20 или новее. В первом терминале [подготовьте БД и запустите FastAPI](https://github.com/Percents00/pc-architect-backend/blob/main/README.md#подготовка). Во втором терминале откройте общую папку проекта и запустите фронтенд.

```powershell
Set-Location pc-architect-frontend
node scripts/dev-server.mjs --root src --proxy
```

Откройте [http://127.0.0.1:5173/](http://127.0.0.1:5173/). Запросы к `/api/` передаются в FastAPI на порт 8000. Остановка каждого процесса — `Ctrl+C`.

## Частые ошибки

| Ошибка | Что сделать |
| --- | --- |
| Compose просит задать переменную | Проверьте расположение `.env` рядом с `compose.yaml` и значения `POSTGRES_PASSWORD` и `APP_SECRET_KEY` |
| `password authentication failed` | Проверьте пользователя и пароль PostgreSQL. У заполненного тома пароль роли сохраняется при перезапуске |
| `connection refused` | Проверьте `docker compose ps` и `docker compose logs backend db`. При отдельном запуске проверьте порты 5432 и 8000 |
| Не открывается сайт | Проверьте, свободен ли порт 8080, и откройте `/healthz` |
| Пустой каталог | Убедитесь, что приложение подключено к нужной базе и выполнены скрипты заполнения каталога |
| Ошибка CSRF при входе | Откройте сайт через Nginx или локальный прокси. Для HTTP проверьте `SECURE_COOKIES=0` |
| Нет пункта «Управление» | Проверьте email при выдаче прав и обновите страницу под нужной учётной записью |
