<div align="center">

<img src="assets/media/icon.png" alt="Obxod Ultimate" width="84" />

# Obxod Ultimate 2.0.2

Обычная программа с нормальным окном для обхода блокировок **YouTube, Discord, Roblox, X и Telegram**.  
Работает на **Windows 10/11** и **Linux** без консоли и пачки батников.

[![Версия](https://img.shields.io/badge/version-2.0.2-38bdf8?style=flat-square)](https://github.com/nikter/ObxodUltimate/releases/latest)
[![Системы](https://img.shields.io/badge/OS-Windows%2010%2F11%20%7C%20Linux-7dd3fc?style=flat-square)](https://github.com/nikter/ObxodUltimate/releases/latest)
[![Telegram](https://img.shields.io/badge/Telegram-встроенный%20прокси-34d399?style=flat-square)](#что-внутри)
[![Сайт](https://img.shields.io/badge/сайт-зима%20%2B%20демо-0ea5e9?style=flat-square)](https://nikter.github.io/ObxodUltimate/)

**[Скачать для Windows (.exe)](https://github.com/nikter/ObxodUltimate/releases/download/v2.0.2/ObxodUltimate-2.0.2.exe)** · **[Все файлы релиза](https://github.com/nikter/ObxodUltimate/releases/latest)** · **[Открыть сайт](https://nikter.github.io/ObxodUltimate/)**

</div>

---

## Установка

### Windows 10 и 11 (64-bit) — основной способ

Для Windows нужен **только один `.exe` файл**:

> **[Скачать ObxodUltimate-2.0.2.exe (35 МБ)](https://github.com/nikter/ObxodUltimate/releases/download/v2.0.2/ObxodUltimate-2.0.2.exe)**

Просто запустите его: без лишних окон установки он сам всё подготовит в `C:\ObxodUltimate`, создаст ярлык на рабочем столе и **сразу откроет программу**. При следующих запусках открывается мгновенно.

### CachyOS / Arch Linux

Скачайте `obxod-ultimate-2.0.2-1-x86_64.pkg.tar.zst` из [Releases](https://github.com/nikter/ObxodUltimate/releases/latest):

```bash
sudo pacman -U obxod-ultimate-2.0.2-1-x86_64.pkg.tar.zst
sudo systemctl enable --now obxod-helper.service
```

Запуск из меню приложений или командой `obxod-ultimate`.

### Debian / Ubuntu / Linux Mint

Скачайте `obxod-ultimate_2.0.2_amd64.deb` из [Releases](https://github.com/nikter/ObxodUltimate/releases/latest):

```bash
sudo dpkg -i obxod-ultimate_2.0.2_amd64.deb
sudo apt -f install
sudo systemctl enable --now obxod-helper.service
```

### Другой Linux (архив)

Скачайте `obxod-ultimate-2.0.2-linux-x86_64.tar.gz` из [Releases](https://github.com/nikter/ObxodUltimate/releases/latest):

```bash
sudo tar -xzf obxod-ultimate-2.0.2-linux-x86_64.tar.gz -C /
sudo systemctl daemon-reload
sudo systemctl enable --now obxod-helper.service
```

---

## Чем отличается от обычного zapret

Под капотом та же проверенная основа, но вместо консоли и 20+ `.bat`-файлов — одно понятное окно:

| | Обычный zapret | Obxod Ultimate |
|---|---|---|
| Интерфейс | Консоль и куча `.bat`-файлов | Обычное окно, одна кнопка, значок в трее |
| Поиск стратегии | Перебирать и проверять руками | Сам проверяет сайты и выбирает лучшую |
| Системы | Только Windows | Windows 10/11 и Linux (CachyOS, Arch, Debian, Ubuntu) |
| Telegram | Не работает | Встроенный прокси во вкладке «Инструменты» |
| Обновления | Качать архив и переносить заново | Кнопки «Обновить стратегии» и «Проверить обновления» |
| Конфликты | Легко забыть старый процесс | Сам находит другой zapret/прокси и предлагает закрыть |
| Автозапуск | Ручная настройка | Галочки в настройках: окно, обход и Telegram |

---

## Что внутри

- **24 готовые стратегии** на базе свежего zapret 2 (bol-van и Flowseal).
- **Быстрый автоподбор** — проверяет YouTube, Discord, Roblox, X и Steam, запоминает результат для вашей сети. Если отойти от ПК на 3 минуты, может сам перепроверить лучшую стратегию (не чаще раза в 2 часа).
- **Встроенный прокси для Telegram** — «Инструменты → Telegram Proxy», включается одной кнопкой и сразу добавляется в Telegram.
- **Картинки в Roblox** — галочка в настройках, чтобы нормально загружались превью и изображения.
- **Зимнее оформление и 24 темы** — ❄️ есть зимняя тема со снегом на кнопках, который можно сметать курсором, плюс конструктор своей темы.
- **7 мини-игр** — Колесо (с таблицей выигрышей), Bird, Арканоид, Змейка, Раннер, 21 Очко и Сапёр. Работают без интернета.
- **Трей, два языка и Discord** — цвет меню трея подстраивается под тему, RU/EN переключаются без перезапуска, статус в Discord показывает активную стратегию.
- **Свежее в 2.0.2** — исправлена ошибка запуска на Windows со старыми списками стратегий, улучшено Колесо и Bad Apple, убраны подвисания при включении и смене стратегий.

---

## Как начать пользоваться

При первом запуске программа сама покажет короткую подсказку:

1. Откройте **Стратегии** → нажмите **Обновить с GitHub**.
2. На главном экране нажмите **Быстрый (6)** или **Все (24)** — программа сама найдёт рабочую стратегию.
3. Нажмите большую круглую кнопку по центру, чтобы включить обход.
4. Если нужен Telegram — откройте **Инструменты → Telegram Proxy** → **Включить** → **Подключить в Telegram**.
5. В **Настройках** можно включить запуск вместе с ПК, обход и Telegram Proxy.

---

## Частые вопросы

<details>
<summary><b>Нужно ли выключать старый zapret или TgWsProxy?</b></summary>
<p>Да, они могут мешать друг другу. При запуске Obxod Ultimate сам предупредит, если найдёт их в памяти или автозапуске, и предложит закрыть.</p>
</details>

<details>
<summary><b>Не работают сайты или всё сломалось — что делать?</b></summary>
<p>Нажмите <b>Аварийный сброс</b> в правом нижнем углу окна: программа остановит обход и вернёт настройки сети в исходное состояние.</p>
</details>

<details>
<summary><b>Где обновлять программу и стратегии?</b></summary>
<p>В <b>Настройках</b> есть кнопка <b>Проверить обновления</b> — новая версия скачается и установится сама. Стратегии обновляются отдельно во вкладке «Стратегии».</p>
</details>

<details>
<summary><b>Сохранятся ли темы и монеты при обновлении?</b></summary>
<p>При первом переходе со старых версий (до 2.0) прогресс сбрасывается один раз. Начиная с 2.0.0 и выше монеты и купленные темы сохраняются полностью.</p>
</details>

---

<div align="center">

В основе обхода — [bol-van/zapret2](https://github.com/bol-van/zapret2) и стратегии [Flowseal/zapret-discord-youtube](https://github.com/Flowseal/zapret-discord-youtube).  
Автор: **[nikter](https://github.com/nikter)** · Сообщить о проблеме: **[Issues](https://github.com/nikter/ObxodUltimate/issues)**

</div>
