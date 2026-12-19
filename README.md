<div align="center">

<img src="assets/icon.png" width="112" height="112" alt="Veil">

# Veil для Android

VPN-клиент для Android на базе ядра Xray.

<p>
  <a href="https://github.com/Kirmaster26533/Veil-Proxy/releases/latest">
    <img src="https://img.shields.io/github/v/release/Kirmaster26533/Veil-Proxy?label=%D0%92%D0%B5%D1%80%D1%81%D0%B8%D1%8F&color=6750A4&style=for-the-badge" alt="Последняя версия">
  </a>
  <a href="https://github.com/Kirmaster26533/Veil-Proxy/releases">
    <img src="https://img.shields.io/github/downloads/Kirmaster26533/Veil-Proxy/total?label=%D0%A1%D0%BA%D0%B0%D1%87%D0%B8%D0%B2%D0%B0%D0%BD%D0%B8%D0%B9&color=4F378B&style=for-the-badge" alt="Скачиваний">
  </a>
  <a href="https://t.me/KirProgramm">
    <img src="https://img.shields.io/badge/Telegram-KirProgramm-26A5E4?style=for-the-badge&logo=telegram&logoColor=white" alt="Telegram">
  </a>
</p>

<p>
  <a href="https://github.com/Kirmaster26533/Veil-Proxy/releases/latest">Скачать APK</a> •
  <a href="CHANGELOG.md">История изменений</a> •
  <a href="https://t.me/KirProgramm">Telegram-канал</a>
</p>

</div>

---

## Скриншоты

<table>
  <tr>
    <td align="center" width="25%">
      <img src="assets/screenshots/main.png" alt="Главный экран"><br>
      <sub><b>Главный экран</b></sub>
    </td>
    <td align="center" width="25%">
      <img src="assets/screenshots/one_button.png" alt="Режим одной кнопки"><br>
      <sub><b>Режим 1 кнопка</b></sub>
    </td>
    <td align="center" width="25%">
      <img src="assets/screenshots/monitoring.png" alt="Мониторинг и автопинг"><br>
      <sub><b>Мониторинг</b></sub>
    </td>
    <td align="center" width="25%">
      <img src="assets/screenshots/settings.png" alt="Настройки"><br>
      <sub><b>Настройки</b></sub>
    </td>
  </tr>
</table>

---

## Что умеет Veil

- **Протоколы:** VLESS (TCP / Reality / WS / gRPC / XHTTP), Hysteria 2, Trojan, VMess, Shadowsocks, WireGuard и AmneziaWG.
- **Подписки, QR-коды и файлы `.veilkey`:** обычные ссылки, QR-коды (сканирование и генерация для подписок и серверов), файлы `.veilkey` с открытием прямо в Veil из Telegram и проводника, готовые JSON-профили провайдера (в том числе балансировка), компактные гостевые ссылки `veil://guest/...` с группами, таймером после активации, скрытием описания и переносом настроек, быстрый поиск по серверам и избранное в одно нажатие.
- **Пинг и автосмена:** проверка задержки через прокси, TCP или ICMP с показом внешнего IP и города. Автопинг в фоне и автоматическое переключение на запасной сервер при обрыве или высоком пинге, черный список, приоритет пинга и предпочитаемый сервер.
- **Два режима экрана и виджет:** подробный список подписок, минималистичный режим "1 кнопка" с таймером и скоростью, а также виджет для рабочего стола Android с кнопкой включения/выключения и скоростью.
- **Гибкая настройка сети:** правила маршрутизации (Proxy / Direct / Block), готовые наборы для "Напрямую", удаление дубликатов правил, импорт и экспорт маршрутизации файлами `.veilmarsh`, автообновление гео-баз по расписанию (раз в неделю или раз в месяц, с опцией "Только по Wi-Fi"), выбор отдельных приложений (белый и черный списки, быстрый выбор приложений Google и РФ), свой DNS, выбор Xray TUN или альтернативных движков (`hev-socks5-tunnel`, `tun2proxy`, `sing-tun`), фрагментация, Mux и Kill Switch.
- **Мониторинг, анализ сети, история IP и приватность:** график трафика в реальном времени, раздел "Анализ сети" (соединения по приложениям и доменам, DNS-запросы, быстрые правила и автодобавление доменов приложения), "История IP" (общий журнал подключений, история и уведомления о смене IP по серверам, живая проверка репутации IP на VPN/дата-центр/резидентский и личные пометки), проверки приватности в стиле BrowserLeaks, статистика трафика, тест скорости сервера и проверка доступности сайтов.
- **Дополнительно:** интерактивное обучение по интерфейсу (при первом запуске и повторно в "Настройки -> О приложении"), кастомизация дизайна с новогодней цветовой схемой и отдельным падающим снегом, встроенный браузер с отдельным профилем, выборочный экспорт и импорт резервной копии настроек (с возможностью шифрования паролем) и встроенный менеджер обновлений.

---

## Какой APK выбрать

Требуется **Android 8.0 или выше**. В разделе [Releases](https://github.com/Kirmaster26533/Veil-Proxy/releases/latest) лежат два файла:

| Файл | Для каких устройств | Что выбрать |
| --- | --- | --- |
| `Veil-<версия>.apk` | Современные смартфоны (ARM64) | Подходит для большинства телефонов, весит меньше |
| `Veil-<версия>-universal.apk` | Любые устройства и эмуляторы | Если основной APK не установился |

Новые версии ставятся прямо поверх старых - все подписки, серверы и настройки сохраняются.

---

## Ссылки

- **Скачать последнюю версию:** [github.com/Kirmaster26533/Veil-Proxy/releases/latest](https://github.com/Kirmaster26533/Veil-Proxy/releases/latest)
- **История изменений:** [CHANGELOG.md](CHANGELOG.md)
- **Telegram-канал:** [t.me/KirProgramm](https://t.me/KirProgramm)
