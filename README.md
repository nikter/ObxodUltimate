<div align="center">

<img src="assets/media/icon.png" alt="Obxod Ultimate" width="88" />

# Obxod Ultimate 2.0.3

Простая программа с удобным окном для обхода блокировок **YouTube, Discord, Roblox, X и Telegram**.  
Работает на **Windows 10/11** и **Linux** без консоли и пачки батников.

[![Версия](https://img.shields.io/badge/version-2.0.3-38bdf8?style=flat-square)](https://github.com/nikter/ObxodUltimate/releases/latest)
[![Системы](https://img.shields.io/badge/OS-Windows%2010%2F11%20%7C%20Linux-7dd3fc?style=flat-square)](https://github.com/nikter/ObxodUltimate/releases/latest)
[![Подарок](https://img.shields.io/badge/Зимняя%20тема-бесплатно-34d399?style=flat-square)](#что-нового-в-203)
[![Сайт](https://img.shields.io/badge/сайт-живое%20демо-0ea5e9?style=flat-square)](https://nikter.github.io/ObxodUltimate/)

**[Скачать для Windows (.exe)](https://github.com/nikter/ObxodUltimate/releases/download/v2.0.3/ObxodUltimate-2.0.3.exe)** · **[Все файлы релиза](https://github.com/nikter/ObxodUltimate/releases/latest)** · **[Открыть сайт](https://nikter.github.io/ObxodUltimate/)**

</div>

---

## Что нового в 2.0.3

- **Умные обновления в фоне** — новая версия скачивается сама, не выключая обход. Когда всё готово, появляется уведомление и кнопка **«Перезапустить»** сверху окна (а если отойти на 5 минут — программа обновится сама и вернёт всё как было). Во время обновления магазин и мини-игры временно ставятся на паузу.
- **Удобная установка на Windows** — один `.exe` файл сам тихо распаковывает программу, добавляет ярлык на рабочий стол и в **Поиск Windows** («Obxod Ultimate»), сразу открывает окно и удаляет скачанный файл.
- **❄️ Новогодний подарок** — тема **«Зимний Снегопад»** теперь **бесплатна**! Снег и все 24 темы получили новые живые эффекты с реакцией на курсор.
- **Быстрее и стабильнее** — ускорено переключение стратегий и автоподбор, исправлены редкие сбои при повторном запуске.

---

## Установка

### Windows 10 и 11 (64-bit) — основной способ

Нужен **только один `.exe` файл**:

> **[Скачать ObxodUltimate-2.0.3.exe](https://github.com/nikter/ObxodUltimate/releases/download/v2.0.3/ObxodUltimate-2.0.3.exe)**

Просто запустите его: программа сама тихо установится, создаст ярлык на рабочем столе, появится в **Меню Пуск и Поиске Windows**, сразу откроется и аккуратно удалит установочный файл. Дальше обновляется сама.

### CachyOS / Arch Linux

Скачайте `obxod-ultimate-2.0.3-1-x86_64.pkg.tar.zst` из [Releases](https://github.com/nikter/ObxodUltimate/releases/latest):

```bash
sudo pacman -U obxod-ultimate-2.0.3-1-x86_64.pkg.tar.zst
sudo systemctl enable --now obxod-helper.service
```

Запуск из меню приложений или командой `obxod-ultimate`.

### Debian / Ubuntu / Linux Mint

Скачайте `obxod-ultimate_2.0.3_amd64.deb` из [Releases](https://github.com/nikter/ObxodUltimate/releases/latest):

```bash
sudo dpkg -i obxod-ultimate_2.0.3_amd64.deb
sudo apt -f install
sudo systemctl enable --now obxod-helper.service
```

### Другой Linux (архив)

Скачайте `obxod-ultimate-2.0.3-linux-x86_64.tar.gz` из [Releases](https://github.com/nikter/ObxodUltimate/releases/latest):

```bash
sudo tar -xzf obxod-ultimate-2.0.3-linux-x86_64.tar.gz -C /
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
| Обновления | Качать архив и переносить заново | Сам скачивает в фоне, уведомляет и перезапускается |
| Конфликты | Легко забыть старый процесс | Сам находит другой zapret/прокси и предлагает закрыть |
| Автозапуск | Ручная настройка | Галочки в настройках: окно, обход и Telegram |

---

## Что внутри

- **24 готовые стратегии** на базе свежего zapret 2 (bol-van и Flowseal).
- **Быстрый автоподбор** — проверяет YouTube, Discord, Roblox, X и Steam, запоминает результат для вашей сети.
- **Фоновое автообновление** — качает новую версию, не мешая работе обхода. Перезапуск в один клик по уведомлению, кнопке сверху или автоматически через 5 минут бездействия.
- **Встроенный прокси для Telegram** — «Инструменты → Telegram Proxy», включается одной кнопкой и сразу добавляется в Telegram.
- **Картинки в Roblox** — галочка в настройках, чтобы нормально загружались превью и изображения.
- **24 темы с интерактивными эффектами** — ❄️ «Зимний Снегопад» бесплатен к Новому году! Снежинки-кристаллы, лепестки сакуры, золотая пыльца, лопающиеся пузыри, молнии, созвездия и конструктор своей темы.
- **7 мини-игр** — Колесо, Bird, Арканоид, Змейка, Раннер, 21 Очко и Сапёр. Работают без интернета.
- **Трей, два языка и Discord** — меню трея в цвет темы, переключение RU/EN без перезапуска, статус в Discord.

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
<summary><b>Как работает новое автообновление?</b></summary>
<p>Когда выходит новая версия, Obxod Ultimate сам скачивает её в фоне, не отключая обход. Покупки и мини-игры на это время ставятся на паузу. После загрузки появится уведомление и кнопка «Перезапустить» сверху окна — либо программа сама аккуратно перезапустится, если отойти от ПК на 5 минут.</p>
</details>

<details>
<summary><b>Куда устанавливается Windows-версия и как её потом найти?</b></summary>
<p>Один <code>.exe</code> файл тихо распаковывается в системную папку пользователя, создаёт ярлык на рабочем столе и в меню Пуск (находится в Поиске Windows по запросу «Obxod Ultimate»), а сам скачанный файл после запуска удаляется.</p>
</details>

<details>
<summary><b>Нужно ли выключать старый zapret или TgWsProxy?</b></summary>
<p>Да, они могут мешать друг другу. При запуске Obxod Ultimate сам предупредит, если найдёт их в памяти или автозапуске, и предложит закрыть.</p>
</details>

<details>
<summary><b>Не работают сайты или всё сломалось — что делать?</b></summary>
<p>Нажмите <b>Аварийный сброс</b> в правом нижнем углу окна: программа остановит обход и вернёт настройки сети в исходное состояние.</p>
</details>

<details>
<summary><b>Сохранятся ли темы и монеты при обновлении?</b></summary>
<p>Да! Начиная с 2.0.0 все монеты, рекорды и купленные темы сохраняются полностью при каждом обновлении.</p>
</details>

---

<div align="center">

В основе обхода — [bol-van/zapret2](https://github.com/bol-van/zapret2) и стратегии [Flowseal/zapret-discord-youtube](https://github.com/Flowseal/zapret-discord-youtube).  
Автор: **[nikter](https://github.com/nikter)** · Сообщить о проблеме: **[Issues](https://github.com/nikter/ObxodUltimate/issues)**

</div>
