# MTProto или SOCKS5: чем отличаются

| | MTProto | SOCKS5 |
|---|---|---|
| Кто понимает | Только Telegram | Telegram, браузеры, программы |
| Вход | По ключу | По логину и паролю или без них |
| Маскировка | Есть: ключ с `ee` похож на сайт | Нет |
| Звонки | Не всегда | Да, если сервер пропускает UDP |
| Подключение | Одна ссылка | Ссылка или ручной ввод |

**Для Telegram в сети с блокировками берите MTProto.** SOCKS5 нужен, когда тем же сервером пользуется ещё и браузер.

## Ссылки

```text
tg://proxy?server=АДРЕС&port=443&secret=КЛЮЧ
tg://socks?server=АДРЕС&port=1080&user=ИМЯ&pass=ПАРОЛЬ
```

Вместо `tg://proxy` можно писать `https://t.me/proxy`: ссылка та же, но откроется через сайт Telegram.

Про ключи `dd` и `ee`: [разбор ссылки](https://github.com/aviamastersgh/mtproto-free-russia/blob/main/docs/klyuch.md).

<p><a href="../README.md"><strong>← К содержанию</strong></a></p>
