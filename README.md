<div align="center">

<img src="assets/media/icon.png" alt="Obxod Ultimate" width="88" />

# Obxod Ultimate 2.1.2

Простая программа с удобным окном для обхода блокировок **YouTube, Discord, Roblox, X и Telegram**.  
Работает на **Windows 10/11** и **Linux** без консоли и пачки батников.

[![Версия](https://img.shields.io/badge/version-2.1.2-38bdf8?style=flat-square)](https://github.com/nikter/ObxodUltimate/releases/latest)
[![Системы](https://img.shields.io/badge/OS-Windows%2010%2F11%20%7C%20Linux-7dd3fc?style=flat-square)](https://github.com/nikter/ObxodUltimate/releases/latest)
[![Сайт](https://img.shields.io/badge/сайт-скриншоты%20%2B%20версии-0ea5e9?style=flat-square)](https://nikter.github.io/ObxodUltimate/)

**[Скачать для Windows (.exe)](https://github.com/nikter/ObxodUltimate/releases/download/v2.1.2/ObxodUltimate-2.1.2.exe)** · **[Сайт](https://nikter.github.io/ObxodUltimate/)** · **[История версий](https://nikter.github.io/ObxodUltimate/#versions)**

</div>

---

## Скриншоты

<div align="center">
  <img src="assets/screenshots/dash-winter.png" alt="Главное окно Obxod Ultimate 2.1.0" width="49%" />
  <img src="assets/screenshots/onboarding-tour.png" alt="Обучение при первом запуске" width="49%" />
  <img src="assets/screenshots/themes-achievements.png" alt="Темы за достижения" width="49%" />
  <img src="assets/screenshots/constructor-palette.png" alt="Конструктор темы" width="49%" />
</div>

---

## Что нового в 2.1.2

- **Ставки до 1 000 000 монет** — в «Колесе» и «21 очко» теперь можно ставить от `150` до `1 000 000` Coins.
- **Промокоды** — в **Настройках** появилось поле для активации промокодов (с криптографической подписью Ed25519 и защитой от повторного ввода на одном устройстве). Первый промокод **`WINTER20267`** даёт **+500 монет**!
- **Стабильность** — улучшена работа одноразовых подарков на Windows и сохранены все исправления `2.1.1` (фикс самовыключений, VPN-фильтр, исключение Защитника Windows, оптимизация «Змейки»).

---

## Установка

### Windows 10 / 11 (64-bit)

**[Скачать ObxodUltimate-2.1.2.exe](https://github.com/nikter/ObxodUltimate/releases/download/v2.1.2/ObxodUltimate-2.1.2.exe)** — тихо установится, создаст ярлык и появится в Поиске Windows.

### Linux (Arch / CachyOS)

```bash
sudo pacman -U obxod-ultimate-2.1.2-1-x86_64.pkg.tar.zst
sudo systemctl enable --now obxod-helper.service
```

### Linux (Debian / Ubuntu)

```bash
sudo dpkg -i obxod-ultimate_2.1.2_amd64.deb
sudo apt -f install
sudo systemctl enable --now obxod-helper.service
```

---

<div align="center">

В основе обхода — [bol-van/zapret2](https://github.com/bol-van/zapret2) и стратегии [Flowseal/zapret-discord-youtube](https://github.com/Flowseal/zapret-discord-youtube).  
Автор: **[nikter](https://github.com/nikter)** · **[Issues](https://github.com/nikter/ObxodUltimate/issues)**

</div>
