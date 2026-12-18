# https://app2.shtaiger.kitek-pg.ru

# Лабораторная работа: приложение

## Цель

Развернуть приложение из [списка](https://github.com/awesome-selfhosted/awesome-selfhosted?tab=readme-ov-file#password-managers) на поддомене `app2.shtaiger.kitek-pg.ru` и настроить HTTPS с сертификатом от Let's Encrypt.

## Приложение

Vaultwarden — лёгкий менеджер паролей, совместимый с Bitwarden. Образ `vaultwarden/server:latest`, данные в `/srv/web/vaultwarden`.

## Развёртывание

- Docker Compose: `nginx` + `vaultwarden`, reverse proxy на контейнер приложения.
- HTTP `301` → HTTPS, открыты порты `80`, `443`, `32164`.
- Сертификат Let's Encrypt получен через `certbot --standalone` и подключён в nginx.
- `docker exec nginx nginx -t` — `syntax is ok`, `test is successful`.
- `docker compose config` — `CONFIG_OK`.

## Проверка DNS

```text
$ dig +short app2.shtaiger.kitek-pg.ru
(пусто — запись создаёт преподаватель)
```

## Проверки

| Проверка | Результат |
| --- | --- |
| `docker ps` | `nginx`, `vaultwarden` — Up |
| HTTP | `301 Moved Permanently` → HTTPS |
| HTTPS | `200 OK`, Vaultwarden Web |
| `certbot certificates` | сертификат валиден |
| Вход в хранилище | выполнен |

## Тестовый аккаунт

| Поле | Значение |
| --- | --- |
| Email | `lab@shtaiger.kitek-pg.ru` |
| Мастер-пароль | `VaultLab2026!Secure` |
| Подсказка | `lab` |

## Сдача

Ветка `wip`, пул-реквест №1: https://github.com/41ISR/websec-app-lab-shtaiger/pull/1
