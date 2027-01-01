# Официальный прокси Telegram: образ telegrammessenger/proxy

Telegram выпускает свой образ. В нём есть то, чего нет в mtg: канал-спонсор и несколько ключей.

```bash
docker run -d -p 443:443 --name mtproto-proxy --restart always \
  -v proxy-config:/data telegrammessenger/proxy:latest
docker logs mtproto-proxy
```

В журнале появятся готовые ссылки `tg://` и `https://t.me/proxy`.

| Настройка | Что делает |
|---|---|
| `-e SECRET=32_знака` | Свой ключ вместо случайного. Несколько – через запятую |
| `-e SECRET_COUNT=4` | Создать сразу четыре ключа |
| `-e TAG=метка` | Показывать ваш канал. Метку выдаёт [@MTProxybot](https://t.me/MTProxybot) |
| `-e WORKERS=4` | Больше процессов для большого числа людей |

Источник: [страница образа на Docker Hub](https://hub.docker.com/r/telegrammessenger/proxy).

## Что выбрать

| | mtg | Официальный |
|---|---|---|
| Маскировка под сайт | Да | Нет |
| Канал-спонсор | Нет | Да |
| Несколько ключей | Нет | Да |
| Для семьи в сети с блокировками | Лучше | Хуже |

Начните с [mtg](setup.md), если реклама канала не нужна.

<p><a href="../README.md"><strong>← К содержанию</strong></a></p>
