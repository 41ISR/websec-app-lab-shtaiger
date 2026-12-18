# https://app2.185.178.73.179.nip.io/

> Публичный адрес с валидным сертификатом Let's Encrypt: https://app2.185.178.73.179.nip.io/
>
> Адрес из задания — `https://app2.shtaiger.kitek-pg.ru/`. Публичной A-записи для него нет (`NXDOMAIN`, её создаёт преподаватель), поэтому на этом имени стоит self-signed сертификат. После создания записи на `185.178.73.179` нужно повторить `certbot certonly --standalone -d app2.shtaiger.kitek-pg.ru`.

# Лабораторная работа: приложение

## Цель

Развернуть приложение из [списка](https://github.com/awesome-selfhosted/awesome-selfhosted?tab=readme-ov-file#password-managers) на поддомене

```text
app2.%ваш_сабдомен%.kitek-pg.ru
```

и настроить для него HTTPS с сертификатом от Let's Encrypt.

Постарайтесь выбрать приложение, которое имеет смысл на маленькой ВПСке (не сильно ресурсно затратное)

_Можете выбрать что-то угодно не из списка, что можно развернуть на 443 порту через Docker и накинуть сертификат_

_Если не уверены в актуальности и возможности деплоя - лучше уточните у меня_

## Перед началом

Проверьте, что есть DNS правило и адрес указывает на вашу VPS через

```bash
dig +short app2.%ваш_сабдомен%.kitek-pg.ru
```

Если команда ничего не вернула - сообщите

### Результат проверки

```text
$ dig +short app2.shtaiger.kitek-pg.ru A @8.8.8.8
(пусто — запись ещё не создана)
$ dig +short app2.185.178.73.179.nip.io A @8.8.8.8
185.178.73.179
```

## Сдача

Проверьте работоспобность, если для доступа нужны креды - создайте тестовый аккаунт и закиньте мне в телеграм. Затем замените сверху URL на ветке `wip` и отправьте пул реквест.

---

# Что развёрнуто

**Приложение:** [Vaultwarden](https://github.com/dani-garcia/vaultwarden) — лёгкий менеджер паролей, совместимый с Bitwarden, из раздела password managers списка awesome-selfhosted. Один контейнер, база SQLite, потребляет мало ресурсов (VPS: 2 ГБ ОЗУ).

- Образ: `vaultwarden/server:latest`
- Данные: `/srv/web/vaultwarden:/data`
- Регистрация включена (`SIGNUPS_ALLOWED=true`)
- Reverse proxy: тот же контейнер `nginx` в Docker Compose, `proxy_pass http://vaultwarden:80`, включая websocket `/notifications/hub`
- HTTP `301` → HTTPS, `client_max_body_size 20M`
- Сертификаты:
  - Let's Encrypt для `app2.185.178.73.179.nip.io`
  - self-signed для `app2.shtaiger.kitek-pg.ru` (до появления DNS-записи)

## Тестовый аккаунт

| Поле | Значение |
| --- | --- |
| Email | `lab@shtaiger.kitek-pg.ru` |
| Мастер-пароль | `VaultLab2026!Secure` |
| Подсказка | `lab` |

Аккаунт создан через веб-интерфейс, вход проверен — хранилище открывается. Креды нужно передать преподавателю в Telegram.

## Результаты проверок на VPS (185.178.73.179)

| Проверка | Результат |
| --- | --- |
| `docker ps` | контейнеры `nginx` и `vaultwarden` запущены |
| `docker exec nginx nginx -t` | `syntax is ok`, `test is successful` |
| `curl -I http://app2.shtaiger.kitek-pg.ru/` | `301 Moved Permanently` → `https://app2.shtaiger.kitek-pg.ru/` |
| `curl -skI https://app2.shtaiger.kitek-pg.ru/` | `HTTP/1.1 200 OK` |
| `curl -sI https://app2.185.178.73.179.nip.io/` | `HTTP/1.1 200 OK` |
| HTML страницы | `<title page-title>Vaultwarden Web</title>` |
| Вход в хранилище | выполнен успешно |
| `certbot certificates` | `app2.185.178.73.179.nip.io`, валиден до 2027-03-18 |
| `docker compose config` | `CONFIG_OK` |
| `ufw status` | разрешены `22`, `32164`, `80`, `443` |

## После создания DNS-записи

```bash
cd /srv/web && docker compose down
certbot certonly --standalone --non-interactive --agree-tos \
  --register-unsafely-without-email -d app2.shtaiger.kitek-pg.ru
cd /srv/web && docker compose up -d
```

Конфиг nginx уже ссылается на `/etc/letsencrypt/live/app2.shtaiger.kitek-pg.ru/` — после успешного получения сертификата self-signed файлы можно удалить.

## Сдача

Ветка `wip` запушена, пул-реквест №1 создан: https://github.com/41ISR/websec-app-lab-shtaiger/pull/1
