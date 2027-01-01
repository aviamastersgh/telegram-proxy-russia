# Свой MTProto-прокси через Docker: 10 минут

Свой прокси знают только ваши близкие, поэтому он живёт дольше публичных. Нужен любой зарубежный VPS с Ubuntu или Debian, хватит самого дешёвого.

Берём [mtg](https://github.com/9seconds/mtg): он маскирует соединение под обычный сайт.

## 1. Поставьте Docker

```bash
curl -fsSL https://get.docker.com | sh
```

## 2. Создайте ключ

Вместо `www.example.com` подставьте крупный зарубежный сайт, который открывается без VPN:

```bash
docker run --rm nineseconds/mtg:2 generate-secret --hex www.example.com
```

Ответ начинается с `ee`. Это ключ, сохраните его.

## 3. Запустите прокси

```bash
docker run -d --name mtg --restart unless-stopped -p 443:3128 \
  nineseconds/mtg:2 simple-run -n 1.1.1.1 -i prefer-ipv4 0.0.0.0:3128 ВАШ_КЛЮЧ
```

Проверьте, что он работает:

```bash
docker ps --filter name=mtg
docker logs mtg
```

В столбце STATUS должно быть `Up`, а журнал – пустым.

## 4. Подключитесь

Соберите ссылку, отправьте себе в «Избранное» и нажмите:

```text
tg://proxy?server=IP_СЕРВЕРА&port=443&secret=ВАШ_КЛЮЧ
```

## Полезные команды

| Задача | Команда |
|---|---|
| Остановить | `docker stop mtg` |
| Запустить снова | `docker start mtg` |
| Обновить | `docker pull nineseconds/mtg:2`, затем `docker rm -f mtg` и шаг 3 |
| Сменить ключ | `docker rm -f mtg`, затем шаги 2 и 3 |

Если порт 443 занят сайтом, замените первую цифру: `-p 8443:3128`, и укажите `port=8443` в ссылке.

<p><a href="../README.md"><strong>← К содержанию</strong></a></p>
