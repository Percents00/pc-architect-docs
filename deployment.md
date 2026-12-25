# Автоматическое обновление сайта

В репозиториях [бэкенда](https://github.com/Percents00/pc-architect-backend/actions) и [фронтенда](https://github.com/Percents00/pc-architect-frontend/actions) работает GitHub Actions. Для pull request в `main` запускаются тесты и сборка Docker. После пуша в `main` или ручного запуска для `main` за успешной проверкой следует деплой.

Бэкенд проходит тесты на Python 3.14 с отдельной PostgreSQL 18, фронтенд — модульные тесты на Node.js 24. Каждый репозиторий обновляет только свой сервис. Изменения документации в отдельном репозитории на сайт не влияют.

## Первая настройка

Эти шаги выполняются один раз перед первым пушем с CI/CD. На VPS уже должны работать контейнеры проекта и Caddy. Скрипт рассчитан на пользователя `root`, SSH на порту 22 и каталог `/root/pc-architect` с двумя клонами, файлом `compose.vps.yaml` и шаблоном Nginx. Оба клона должны получать `origin/main` без ввода пароля. Файл `.env` остаётся в каталоге бэкенда на сервере.

### 1. Ключ и скрипт

В Git Bash на компьютере укажите IP сервера вместо `IP_СЕРВЕРА`. Используйте новое имя ключа, если такой файл уже есть. При первом подключении сверьте отпечаток ключа сервера с отпечатком из доверенной консоли VPS.

```bash
cd /d/OOP_PC_ARCH
host=IP_СЕРВЕРА
mkdir -p ~/.ssh
ssh-keygen -t ed25519 -N '' -f ~/.ssh/pc_architect_actions -C pc-architect-actions
scp pc-architect-backend/scripts/deploy.sh ~/.ssh/pc_architect_actions.pub root@"$host":/root/
```

Для сверки отпечатка в консоли VPS выполните `ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub` при использовании Ed25519.

В PuTTY под `root` установите скрипт и разрешите ключу запускать только его. Строку с `>>` выполните один раз.

```bash
cd /root
bash -n deploy.sh && install -m 700 deploy.sh /usr/local/bin/pc-architect-deploy
mkdir -p -m 700 ~/.ssh
printf 'restrict,command="/usr/local/bin/pc-architect-deploy" %s\n' "$(cat pc_architect_actions.pub)" >> ~/.ssh/authorized_keys
chmod 600 ~/.ssh/authorized_keys
host=IP_СЕРВЕРА
echo "$host $(cat /etc/ssh/ssh_host_ed25519_key.pub)"
```

Подставьте тот же IP в обеих командах `host=...`. Последняя команда выводит публичный ключ сервера для GitHub. При изменении `scripts/deploy.sh` повторите копирование и установку скрипта.

### 2. Секреты GitHub

Откройте **Settings → Secrets and variables → Actions → New repository secret** для [бэкенда](https://github.com/Percents00/pc-architect-backend/settings/secrets/actions) и [фронтенда](https://github.com/Percents00/pc-architect-frontend/settings/secrets/actions). В каждом создайте три секрета.

| Имя | Значение |
| --- | --- |
| `DEPLOY_HOST` | IP сервера без протокола и порта |
| `DEPLOY_KNOWN_HOSTS` | Вся строка из PuTTY, которая начинается с IP и `ssh-ed25519` |
| `DEPLOY_SSH_KEY` | Приватный ключ целиком, включая строки BEGIN и END. В Git Bash скопируйте его командой `clip.exe < ~/.ssh/pc_architect_actions` |

Храните приватный ключ вне репозитория. Доступ к записи в `main` даёт возможность менять код на VPS, включая конфигурацию Docker. Ограничьте запись доверенными участниками. Для автоматического запуска окружение `production` должно разрешать деплой из `main` без ручного подтверждения.

## Проверка обновления

После пуша откройте **Actions → CI/CD** и выберите нужный коммит. Если этап `ci` завершился ошибкой, `deploy` пропускается. Для повторного запуска откройте **Run workflow** и выберите `main`.

Скрипт на VPS ставит обновления в очередь через `flock`, сверяет коммит с текущей вершиной `main` и выполняет `git merge --ff-only`. Если уже появился новый коммит, в журнале будет `Skipped`. При локальных изменениях в каталогах репозиториев скрипт остановится.

Docker Compose пересобирает выбранный сервис на VPS. Затем скрипт проверяет `/api/health/` через локальный Nginx. Строка `Deployed` с идентификатором коммита означает, что проверка прошла. Внешний HTTPS можно проверить в браузере.

При ошибке запуска проверьте состояние и логи в PuTTY.

```bash
cd ~/pc-architect/pc-architect-backend
docker compose -f compose.yaml -f ../compose.vps.yaml ps
docker compose -f compose.yaml -f ../compose.vps.yaml logs --tail 60 backend frontend
```

Автоматического отката нет. Для возврата к рабочей версии отмените проблемный коммит через `git revert` и отправьте изменения в `main`. Обновления схемы существующей БД выполняются отдельно. Деплой не пересоздаёт PostgreSQL и не удаляет том с данными.
