# Свой SOCKS5-прокси: для Telegram, браузера и программ

MTProto понимает только Telegram. SOCKS5 подходит и браузеру, и программам, но не маскируется: в сети со строгими блокировками он проработает недолго.

## Быстрый способ без установки: SSH

Если есть доступ к серверу, прокси появится одной командой на вашем компьютере:

```bash
ssh -N -D 1080 user@IP_СЕРВЕРА
```

Пока команда работает, прокси доступен по адресу `127.0.0.1`, порт `1080`. Только для этого компьютера, зато соединение зашифровано.

## Постоянный прокси с паролем: Dante

```bash
apt install dante-server
useradd -r -s /usr/sbin/nologin proxyuser
passwd proxyuser
ip route get 1.1.1.1
```

Последняя команда покажет имя сетевой карты после слова `dev`, например `eth0`. Запишите в `/etc/danted.conf`:

```text
logoutput: syslog
internal: eth0 port = 1080
external: eth0
clientmethod: none
socksmethod: username
user.privileged: root
user.unprivileged: nobody
client pass { from: 0.0.0.0/0 to: 0.0.0.0/0 }
socks pass { from: 0.0.0.0/0 to: 0.0.0.0/0 command: connect udpassociate }
```

```bash
systemctl restart danted
systemctl status danted --no-pager
```

Без строки `socksmethod: username` прокси станет открытым для всех, и за чужой трафик спросят с вас.

## Проверка

```bash
curl -x socks5h://proxyuser:ПАРОЛЬ@IP_СЕРВЕРА:1080 https://example.com -I
```

`HTTP/2 200` значит, что всё работает.

## Куда вписать

| Программа | Где |
|---|---|
| Telegram | Настройки → Данные и память → Прокси → SOCKS5 |
| Firefox | Настройки → Параметры сети → Ручная настройка → Узел SOCKS, включите «DNS через прокси» |
| Python | `requests.get(url, proxies={"https": "socks5h://…"})`, нужна `pip install requests[socks]` |
| curl | Параметр `-x`, как в примере |

<p><a href="../README.md"><strong>← К содержанию</strong></a></p>
