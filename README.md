<div align="center">

# Свой прокси для Telegram – MTProto и SOCKS5 на своём сервере

<sub>Установка через Docker за 10 минут, маскировка под сайт, проверка и частые ошибки.</sub>

<h3><a href="docs/setup.md">⚙️ ПОСТАВИТЬ СВОЙ ПРОКСИ</a></h3>
<h3><a href="https://aviamastersgh.github.io/mtproto-free-russia/">⚡ ВЗЯТЬ ГОТОВЫЙ БЕСПЛАТНЫЙ</a></h3>
<h3><a href="https://aviamastersgh.github.io/vpn-free-russia/go/tg-readme/">🚀 НУЖЕН СТАБИЛЬНЫЙ VPN БЕЗ СВОЕГО СЕРВЕРА?</a></h3>

</div>

---

## 🚀 Коротко: три команды

На сервере с Docker. Вместо `www.example.com` – крупный зарубежный сайт, который открывается без VPN.

```bash
docker run --rm nineseconds/mtg:2 generate-secret --hex www.example.com
docker run -d --name mtg --restart unless-stopped -p 443:3128 \
  nineseconds/mtg:2 simple-run -n 1.1.1.1 -i prefer-ipv4 0.0.0.0:3128 ВАШ_КЛЮЧ
docker logs mtg
```

Ссылка для подключения: `tg://proxy?server=IP_СЕРВЕРА&port=443&secret=ВАШ_КЛЮЧ`

[Подробно, с нуля и без опыта](docs/setup.md)

---

## 📚 Инструкции

| Инструкция | Что получится |
|---|---|
| [Свой MTProto-прокси](docs/setup.md) | Прокси с маскировкой под сайт |
| [Официальный образ Telegram](docs/oficialnyy.md) | Несколько ключей и канал-спонсор |
| [Свой SOCKS5](docs/socks5.md) | Прокси для Telegram, браузера и программ |
| [MTProto или SOCKS5](docs/mtproto.md) | Что выбрать |
| [Не подключается](docs/troubleshooting.md) | Пять проверок на сервере |

---

## 🎯 Какой вариант подойдёт

| Ситуация | Решение |
|---|---|
| Нужно сейчас и бесплатно | [Список готовых прокси](https://aviamastersgh.github.io/mtproto-free-russia/) |
| Для семьи и надолго | [Свой MTProto](docs/setup.md) |
| Нужен ещё и браузер | [Свой SOCKS5](docs/socks5.md) или [VPN](https://github.com/aviamastersgh/vpn-free-russia) |

---

## ❓ FAQ

**Сколько стоит свой прокси для Telegram?** Только аренда сервера. Для семьи хватит самого дешёвого VPS: прокси почти не нагружает процессор.

**Сколько человек выдержит один прокси?** Десятки людей – без проблем даже на одном ядре. Дальше упрётесь в скорость канала.

**Чем свой прокси лучше бесплатного из списка?** О нём никто не знает, он не перегружен, и рекламного канала вверху чатов нет.

**Какой образ взять: mtg или официальный?** Для сети с блокировками – [mtg](docs/setup.md), он маскируется под сайт. [Официальный](docs/oficialnyy.md) нужен ради канала-спонсора.

**Законно ли держать прокси?** Правила зависят от страны и меняются. Не открывайте прокси для всех подряд: за чужие действия спросят с владельца сервера.

**Где взять готовый бесплатный прокси?** В [mtproto-free-russia](https://aviamastersgh.github.io/mtproto-free-russia/): подключение в одно нажатие.

---

<!-- network:start -->
## 🤝 Партнёры

Если оплатите по этой ссылке, проект получит процент. Цена для вас не меняется.

| Партнёр | Что предлагает |
|---|---|
| [Носок VPN](https://aviamastersgh.github.io/vpn-free-russia/go/tg-partner/) | Платный VPN в Telegram: до 10 устройств, трафик без ограничений, отдельные режимы для YouTube и мобильного интернета |

---

## 🔗 Другие наши проекты

| Проект | Что внутри |
|---|---|
| [Бесплатный VPN для России](https://github.com/aviamastersgh/vpn-free-russia) | Подписка с проверкой серверов каждые 2 часа и инструкции для любых устройств |
| [Прокси для Telegram](https://github.com/aviamastersgh/mtproto-free-russia) | MTProto с подключением в одно нажатие, обновление каждые 2 часа |
| [Бесплатные прокси HTTP и SOCKS5](https://github.com/aviamastersgh/free-proxy-russia) | Список с проверкой через HTTPS каждые 2 часа, по типам и странам |
| [Нейросети в России](https://github.com/aviamastersgh/free-ai-russia) | Чаты и API, которые работают без VPN, боты, промпты, модели на своём компьютере |
| [Бесплатные LLM API](https://github.com/aviamastersgh/awesome-free-llm-apis-ru) | Где дают бесплатный ключ: модели, лимиты, адреса и примеры кода |
| [n8n на русском](https://github.com/aviamastersgh/n8n-russia) | Готовые схемы автоматизации: Telegram, GigaChat, 1С, ВКонтакте, таблицы и ИИ-агенты |
| [VPN без лишних слов](https://github.com/aviamastersgh/vpn-articles) | Короткие разборы: почему VPN отваливается и что проверить |
| [VLESS и Reality](https://github.com/aviamastersgh/vless-russia) | Как устроена ссылка vless://, какие программы подходят, ошибки и свой сервер |
| [Конфиги по протоколам](https://github.com/aviamastersgh/vpn-configs-russia) | Отдельные файлы VLESS, Trojan, Shadowsocks, VMess и Hysteria2 |
| [VPN с нуля за 7 шагов](https://github.com/aviamastersgh/vpn-guides-russia) | Курс для новичка: от выбора программы до раздельного трафика |
| [Проверка VPN-подписки](https://github.com/aviamastersgh/vpn-tools-russia) | Программа на Python: какие серверы из подписки отвечают с вашего компьютера |
<!-- network:end -->

---

## ⭐ Сохраните страницу

Пригодилось – поставьте звезду: так инструкцию легче найти другим.

<p align="center">
<a href="https://github.com/aviamastersgh/telegram-proxy-russia"><strong>⭐ Поставить звезду</strong></a>
&nbsp; · &nbsp;
<a href="https://github.com/aviamastersgh/telegram-proxy-russia/discussions"><strong>Задать вопрос</strong></a>
&nbsp; · &nbsp;
<a href="CONTRIBUTING.md"><strong>Как помочь</strong></a>
</p>

<p align="center"><sub>Ссылка на VPN партнёрская: проект получает процент, если вы оплатите.</sub></p>

<p align="center"><a href="LICENSE">MIT</a></p>
