<div align="center">

<img src="assets/media/icon.png" alt="Obxod Ultimate" width="88" />

# Obxod Ultimate 2.0.6

Простая программа с удобным окном для обхода блокировок **YouTube, Discord, Roblox, X и Telegram**.  
Работает на **Windows 10/11** и **Linux** без консоли и пачки батников.

[![Версия](https://img.shields.io/badge/version-2.0.6-38bdf8?style=flat-square)](https://github.com/nikter/ObxodUltimate/releases/latest)
[![Системы](https://img.shields.io/badge/OS-Windows%2010%2F11%20%7C%20Linux-7dd3fc?style=flat-square)](https://github.com/nikter/ObxodUltimate/releases/latest)
[![Подарок](https://img.shields.io/badge/Зимняя%20тема-бесплатно-34d399?style=flat-square)](#что-нового-в-206)
[![Сайт](https://img.shields.io/badge/сайт-живое%20демо%20%2B%20версии-0ea5e9?style=flat-square)](https://nikter.github.io/ObxodUltimate/)

**[Скачать для Windows (.exe)](https://github.com/nikter/ObxodUltimate/releases/download/v2.0.6/ObxodUltimate-2.0.6.exe)** · **[История версий](https://nikter.github.io/ObxodUltimate/#versions)** · **[Все файлы релиза](https://github.com/nikter/ObxodUltimate/releases/latest)**

</div>

---

## Что нового в 2.0.6

- **Исправлено быстрое переключение обхода** — частые нажатия вкл/выкл больше не ломают работу обхода на Windows.
- **Новый трей на Windows и Linux** — левый клик открывает окно, правый открывает аккуратное меню в цвет темы с лёгкими эффектами и тематической иконкой.
- **Фиксированный размер окна** — аккуратный вид без растягивания; компактный виджет убран.
- **Свои ставки в играх и улучшения** — в Колесе и 21 Очке можно вводить свою ставку от 150 до 10 000, плюс избранные стратегии, сортировка, фильтры журнала, горячие клавиши и экономный режим.

---

## Установка

### Windows 10 и 11 (64-bit) — основной способ

Нужен **только один `.exe` файл**:

> **[Скачать ObxodUltimate-2.0.6.exe](https://github.com/nikter/ObxodUltimate/releases/download/v2.0.6/ObxodUltimate-2.0.6.exe)**

Просто запустите его: программа сама тихо установится, создаст ярлык на рабочем столе, появится в **Меню Пуск и Поиске Windows**, сразу откроется и аккуратно удалит установочный файл. Дальше обновляется сама.

### CachyOS / Arch Linux

Скачайте `obxod-ultimate-2.0.6-1-x86_64.pkg.tar.zst` из [Releases](https://github.com/nikter/ObxodUltimate/releases/latest):

```bash
sudo pacman -U obxod-ultimate-2.0.6-1-x86_64.pkg.tar.zst
sudo systemctl enable --now obxod-helper.service
```

Запуск из меню приложений или командой `obxod-ultimate`.

### Debian / Ubuntu / Linux Mint

Скачайте `obxod-ultimate_2.0.6_amd64.deb` из [Releases](https://github.com/nikter/ObxodUltimate/releases/latest):

```bash
sudo dpkg -i obxod-ultimate_2.0.6_amd64.deb
sudo apt -f install
sudo systemctl enable --now obxod-helper.service
```

### Другой Linux (архив)

Скачайте `obxod-ultimate-2.0.6-linux-x86_64.tar.gz` из [Releases](https://github.com/nikter/ObxodUltimate/releases/latest):

```bash
sudo tar -xzf obxod-ultimate-2.0.6-linux-x86_64.tar.gz -C /
sudo systemctl daemon-reload
sudo systemctl enable --now obxod-helper.service
```

---

## Чем отличается от обычного zapret

Под капотом та же проверенная основа, но вместо консоли и 20+ `.bat`-файлов — одно понятное окно:

| | Обычный zapret | Obxod Ultimate |
|---|---|---|
| Интерфейс | Консоль и куча `.bat`-файлов | Обычное окно, одна кнопка, значок в трее |
| Поиск стратегии | Перебирать и проверять руками | Сам проверяет сайты в фоне без лагов |
| Системы | Только Windows | Windows 10/11 и Linux (CachyOS, Arch, Debian, Ubuntu) |
| Telegram | Не работает | Встроенный прокси во вкладке «Инструменты» |
| Обновления | Качать архив и переносить заново | Быстро замечает выход, сам качает и перезапускается |
| Конфликты | Легко забыть старый процесс | Сам находит другой zapret/прокси и предлагает закрыть |
| Автозапуск | Ручная настройка | Галочки в настройках: окно, обход и Telegram |

---

## Что внутри

- **24 готовые стратегии** на базе свежего zapret 2 (bol-van и Flowseal).
- **Быстрый неблокирующий автоподбор** — проверяет YouTube, Discord, Roblox, X и Steam, запоминает результат для вашей сети и не тормозит интерфейс.
- **Быстрое фоновое автообновление** — почти мгновенно замечает новую версию без нагрузки на систему и качает в фоне без отключения обхода. Покупки и игры на время обновления ставятся на паузу; перезапуск по уведомлению, кнопке сверху или автоматически через 5 минут бездействия.
- **Встроенный прокси для Telegram** — «Инструменты → Telegram Proxy», включается одной кнопкой и сразу добавляется в Telegram.
- **Картинки в Roblox** — галочка в настройках, чтобы нормально загружались превью и изображения.
- **24 темы в плавных 60 FPS** — ❄️ «Зимний Снегопад» бесплатен к Новому году! Снежинки-кристаллы, лепестки сакуры, золотая пыльца, лопающиеся пузыри, молнии, созвездия и конструктор своей темы.
- **7 честных мини-игр** — Колесо, Bird, Арканоид, Змейка, Раннер, 21 Очко и Сапёр. Одинаковый заработок по времени в каждой игре и защита баланса от подкрутки. Скрытые игры полностью спят и не нагружают ПК.
- **Трей, два языка и Discord** — меню трея в цвет темы, переключение RU/EN без перезапуска, статус в Discord.

---

## История версий (кратко)

Полный список с удобным просмотром — на сайте: **[nikter.github.io/ObxodUltimate/#versions](https://nikter.github.io/ObxodUltimate/#versions)**

- **2.0.6** — Исправлено быстрое переключение обхода, новый трей на Windows и Linux с иконками и эффектами под тему, фиксированный размер окна, свои ставки (150–10 000), избранные стратегии, фильтры журнала и десятки улучшений.
- **2.0.5** — Цветное меню и иконка в трее под активную тему, честный баланс и защита монет, быстрое автообновление и автоочистка старого автозапуска.
- **2.0.4** — Оптимизация автоподбора, игр и плавных 60 FPS частиц, проверка обновлений каждую минуту, вкладка версий на сайте.
- **2.0.3** — Умное автообновление в фоне, тихая установка на Windows, бесплатная зимняя тема и живые эффекты во всех темах.
- **2.0.2** — Исправления запуска и стабильности.
- **2.0.1** — Исправления предпросмотра тем и баланса монет.
- **2.0.0** — Полный перезапуск: быстрее, кроссплатформенность, английский язык, новые темы и стратегии.
- **1.1.3** — Звуковое обновление и исправление ошибок.
- **1.1.2** — Новые темы и улучшения игр.
- **1.1.1 / 1.1.0 / 1.0.0** — Первые версии программы.

---

<div align="center">

В основе обхода — [bol-van/zapret2](https://github.com/bol-van/zapret2) и стратегии [Flowseal/zapret-discord-youtube](https://github.com/Flowseal/zapret-discord-youtube).  
Автор: **[nikter](https://github.com/nikter)** · Сообщить о проблеме: **[Issues](https://github.com/nikter/ObxodUltimate/issues)**

</div>
