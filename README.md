# Привет, я strnb

**Информационная безопасность · Python / C++ / Kotlin · сети, аудит, CTF**

Студент Московского Политехнического университета («Информационная
безопасность», 2 курс). Делаю инструменты для аудита защищённости, разбираю
сетевые протоколы, пишу под Android и играю в CTF за команду
[«Периметр»](https://ctftime.org/team/443226).

![Kotlin](https://img.shields.io/badge/Kotlin-7F52FF?style=flat-square&logo=kotlin&logoColor=white)
![Android](https://img.shields.io/badge/Android-3DDC84?style=flat-square&logo=android&logoColor=white)
![C++](https://img.shields.io/badge/C%2B%2B-00599C?style=flat-square&logo=c%2B%2B&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Qt](https://img.shields.io/badge/Qt-41CD52?style=flat-square&logo=qt&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)

---

### Проекты

| Проект | Что внутри | Стек | Статус |
| :--- | :--- | :--- | :---: |
| [**pocket-koan**](https://github.com/strnb/pocket-koan) | Агент для Android прямо на телефоне, на подписке OpenCode: без ПК и сервера<br>• чат со стримингом, вложения, Markdown и LaTeX, ответ не теряется при уходе из чата<br>• проекты, чаты и файлы в Room, запись только внутри папки проекта (`PathGuard`)<br>• Python 3 + SymPy на устройстве, Word и PDF, встроенный просмотр<br>• ключ API в Android Keystore, исключён из бэкапов<br>• подписанный APK 36,5 МБ (arm64, Android 8.0+), CI и тесты | Kotlin, Compose, Room, Chaquopy | v0.1.1 |
| [**perimeter**](https://github.com/strnb/perimeter) | CLI-аудит в семи командах: `dlp`, `scan`, `osint`, `web`, `rev`, `vault`, `report`<br>• DLP ищет секреты в файлах и в истории git, учитывает `.dlpignore`<br>• сканер портов с определением сервисов, WHOIS, DNS и проверка утечек<br>• web-проверки на стенде DVWA, CTF rev/pwn через встроенный ctfkit<br>• PDF-отчёты и SARIF с baseline для CI<br>• 10 200 строк Python, 7 наборов тестов, CI на Ubuntu и Windows | Python, YARA, httpx | v1.0.0 |
| [**Zapret_upgraded**](https://github.com/strnb/Zapret_upgraded) | Сборка zapret для Windows на базе Flowseal 1.9.9d<br>• 21 стратегия обхода DPI с выбором из меню<br>• служба с автозапуском и C#-трей в панели задач<br>• установщик и релизы по тегам: GitHub Actions собирает архив и SHA256SUMS<br>• PowerShell-тесты на 38 КБ | Batch, C#, WinDivert | активен |
| [**GradientProject**](https://github.com/strnb/GradientProject/tree/main) | Клиент на Qt 6, TCP-сервер и PostgreSQL 17 в Docker<br>• SHA-256 и шифр Виженера, роли и RBAC<br>• градиентный спуск, сплайны, расчёт MSE<br>• пять таблиц: users, user_logs, error_logs, algorithm_history, test_results<br>• 72 теста Google Test<br>• рабочий код в ветке `main`, дефолтная `main-legacy` — старая версия | C++17, Qt 6, Docker | завершён |
| [**CoreTCP**](https://github.com/strnb/CoreTCP) | Многопоточный TCP-сервер общего списка на порту 80<br>• до четырёх клиентов одновременно<br>• команды `/add`, `/remove`, `/finish`, изменения рассылаются всем<br>• один код на POSIX и Winsock | C++17, сокеты | завершён |
| [**IP_BOT**](https://github.com/strnb/IP_BOT) | Telegram-бот на aiogram 3<br>• локальный и внешний IP, MAC-адрес хоста<br>• история пяти последних запросов в PostgreSQL, вывод в Markdown<br>• юнит systemd для запуска на VPS | Python, aiogram 3 | завершён |
| [**Web_RichStreetFood**](https://github.com/strnb/Web_RichStreetFood) | Сайт доставки на чистом JavaScript<br>• 30 блюд из API Московского Политеха<br>• корзина в localStorage и оформление заказа<br>• история заказов с редактированием и удалением<br>• отдельный адаптивный лендинг на Bootstrap 5 | HTML, CSS, JS | учебный |

---

### CTF и writeups

- Команда [«Периметр»](https://ctftime.org/team/443226): 23 события в сезоне 2026, 30-е место по России.
- [**writeups**](https://github.com/strnb/writeups) — разборы задач:
  [dead-air](https://github.com/strnb/writeups/blob/main/HICyberCON2026/writeup_dead-air.md)
  с HICyberCON 2026, forensics/stego: два канала в WAV, Морзе, текст в
  спектрограмме, Виженер по модулю 37.
- Практика: PortSwigger Web Security Academy, OWASP Juice Shop.

---

### Навыки

**Безопасность:** оценка защищённости веб-приложений и сетей (Nmap, ffuf, Kali), OSINT, DLP, CTF.
**Сети:** Wireshark, iptables / ufw, Ubuntu Server, Cisco Packet Tracer, WireGuard / AmneziaWG / Xray.
**Разработка:** Kotlin / Jetpack Compose, Android (Room, Keystore, Chaquopy),
C++17/20, Python, Qt 6, SQLite, PostgreSQL, HTML / CSS / JavaScript.
**Инструменты:** Git, Gradle, Bash, Docker, Docker Compose, VirtualBox, Termux.

---

### Образование

**Московский Политехнический университет** — «Информационная безопасность», 2 курс

---

### Связаться

[![Telegram](https://img.shields.io/badge/Telegram-@Dalanhavefun-26A5E4?style=flat-square&logo=telegram&logoColor=white)](https://t.me/Dalanhavefun)
[![Email](https://img.shields.io/badge/Email-ktotiboti@gmail.com-EA4335?style=flat-square&logo=gmail&logoColor=white)](mailto:ktotiboti@gmail.com)
[![CTFtime](https://img.shields.io/badge/CTFtime-perimeter-1F8ACB?style=flat-square)](https://ctftime.org/team/443226)
