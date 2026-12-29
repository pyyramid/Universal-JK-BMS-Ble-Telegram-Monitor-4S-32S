# Універсальний монітор батарей 4S–32S (ESP32-S3 + JK BMS + Telegram)

[Українська](#українська) · [English](#english)

---

## Українська

Універсальний проєкт на базі **ESPHome (ESP-IDF)** для моніторингу **від 1 до 3** акумуляторних батарей (**12V/4S, 24V/8S, 36V/12S, 48V/16S і до 24S/32S**) із платами **JK BMS** через Bluetooth Low Energy (BLE). Підтримує сповіщення та зведені звіти в **Telegram**, інтеграцію з **Home Assistant** та локальний веб-інтерфейс.

> Проєкт працює в режимі **лише читання** (без керування MOSFET-ключами заряду/розряду BMS).
<img width="425" height="441" alt="{D1E3CBE0-2B9F-497C-AB95-F0776F87EC7B}" src="https://github.com/user-attachments/assets/0ffc33a0-e14d-44c4-bc94-871cb986395c" />

### Можливості

- Універсальна підтримка збірок **від 1S до 32S** (`12V/4S`, `24V/8S`, `36V/12S`, `48V/16S`, `24S`, `32S`). Можна навіть комбінувати різні батареї на одній ESP32 (наприклад, BMS 1 = `8S / 24V`, BMS 2 = `16S / 48V`).
- Підключення **1, 2 або 3** JK BMS одночасно (`esp32_ble: max_connections: 3`, компонент `syssi/esphome-jk-bms`).
- Окремий файл `bms-devices.yaml` для зберігання MAC-адрес, вибору типу АКБ (`bms_type`), кількості комірок (`bms_cells`) та ввімкнення/вимкнення батарей без редагування основного конфігу.
- Повний набір сенсорів для кожної BMS: напруга, струм, SOC (%), 2 температури АКБ, температура плати BMS (MOSFET), min/max/delta комірок, напруга комірок **1–32** (у Telegram автоматично показуються лише перші `bms_cells` комірок), статус ключів заряду та розряду.
- Підтримка різних хімій АКБ (**LiFePO4**, **Li-ion/NMC**, **LTO**) — достатньо змінити пороги комірок і температури в `alerts.yaml`.
- Незалежні **Telegram-алерти** для кожної батареї з префіксом `[АКБ N]`:
  - гістерезис (одне сповіщення на подію + повідомлення про повернення в норму);
  - debounce проти коротких пускових просадок;
  - відсіювання обривів термодатчиків NTC (поза діапазоном `-35…100 °C`);
  - backoff (`120 с`) після помилки HTTPS, щоб уникнути шторму запитів.
- Команди в Telegram (авторизація лише для дозволеного `tg_chat`, боти відсіюються):
  - `/status` або кнопка **📊 Поточні показники** — зведений звіт по всіх активних BMS, активні попередження, час роботи ESP32 та сигнал Wi-Fi.
  - `/cells` або кнопка **🔋 Комірки** — напруга комірок `1..bms_cells` (по 4 в рядок), min/max/Δ і статус MOSFET-ключів для кожної активної BMS.
- Інтеграція з **Home Assistant** (шифрований ESPHome API, `reboot_timeout: 0s`).
- Локальний веб-інтерфейс (`web_server` v3) із Digest-автентифікацією.
- OTA-оновлення прошивки через мережу.

### Структура файлів

| Файл | Призначення |
| --- | --- |
| `solar-monitor.yaml` | Головна конфігурація ESP32-S3: Wi-Fi, API, OTA, веб-сервер, опитування Telegram і збір спільних звітів. |
| `bms-devices.yaml` | Усі MAC-адреси BMS, підпис `bms_type`, кількість комірок `bms_cells`, протоколи та вибір кількості активних батарей (1–3). |
| `bms-unit.yaml` | Універсальний шаблон однієї JK BMS (BLE-клієнт, сенсори комірок 1–32, алерти, динамічне форматування звітів). |
| `alerts.yaml` | Спільні пороги спрацювання/скидання алертів і попереджень (за замовчуванням для LiFePO4, із прикладами для NMC та LTO). |
| `secrets.yaml` | Секретні дані (Wi-Fi, паролі, API-ключ, токен і ID чату Telegram). **Не додавайте реальний файл у публічний репозиторій!** |
| `create_telegram_bot.txt` | Покрокова інструкція зі створення Telegram-бота через `@BotFather` (UA + EN). |

### Компактне відображення комірок у web_server та Home Assistant

Оскільки ESPHome не вміє динамічно приховувати окремі сенсори у Web UI на льоту, усі 32 сенсори `cell_voltage_1..32` позначено як `internal: true`. Вони не засмічують вебінтерфейс ESPHome (`web_server` v3) та Home Assistant, але продовжують оновлюватись усередині ESP32 для звітів Telegram (`/cells`).

Замість них для кожної активної АКБ публікуються лише 2 компактні текстові сенсори (`text_sensor`), які показують тільки вибрані `4..S` комірки:
- `АКБ 1 Комірки 1–16`
- `АКБ 1 Комірки 17–32`

### Апаратні вимоги

- Плата **ESP32-S3-N16R8** (16 MB Flash, 8 MB Octal PSRAM) — якщо використовується інший модуль без Octal PSRAM, скоригуйте або видаліть секцію `psram:` у `solar-monitor.yaml`.
- Від 1 до 3 акумуляторних батарей (4S–32S) із платами **JK BMS** (BLE).

### Швидкий старт

1. Покладіть усі 5 YAML-файлів в одну директорію ESPHome.
2. Створіть Telegram-бота (див. `create_telegram_bot.txt`) і заповніть `secrets.yaml`:
   - `wifi_ssid`, `wifi_password` — дані Wi-Fi (2.4 ГГц);
   - `ap_password` — пароль резервної точки доступу;
   - `api_key` — ключ шифрування ESPHome API (32 байти у base64);
   - `web_password` — пароль для входу у `web_server` (логін `admin`);
   - `tg_token` — токен бота від `@BotFather`;
   - `tg_chat` — числовий ID вашого чату Telegram.
3. У `bms-devices.yaml` задайте MAC-адресу, підпис `bms_type` та кількість комірок `bms_cells` (`4`, `8`, `12`, `16`, `24` або `32`):
   - `12V / 4S`:  `bms_type: "LiFePO4 4S / 12V"`,  `bms_cells: '4'`
   - `24V / 8S`:  `bms_type: "LiFePO4 8S / 24V"`,  `bms_cells: '8'`
   - `36V / 12S`: `bms_type: "LiFePO4 12S / 36V"`, `bms_cells: '12'`
   - `48V / 16S`: `bms_type: "LiFePO4 16S / 48V"`, `bms_cells: '16'`
   - `24S`:       `bms_type: "LiFePO4 24S"`,       `bms_cells: '24'`
   - `32S`:       `bms_type: "LiFePO4 32S"`,       `bms_cells: '32'`
4. Перевірте `bms_protocol` у `bms-devices.yaml`:
   - `JK02_32S` — нові плати JK (`v11+` / `v14+` / `PB`, до 32S);
   - `JK02_24S` — старіші плати JK (`< v11`, до 24S);
   - `JK04` — старі плати (`<= v3.0`).
5. За потреби скоригуйте пороги в `alerts.yaml` (для Li-ion/NMC або LTO змініть лише пороги напруги комірок і температур — вони не залежать від кількості `S`).
6. Зберіть та прошийте пристрій:
   ```bash
   esphome run solar-monitor.yaml
   ```

> Перевірте знак струму в `АКБ 1 Струм`: очікується `+` для заряду і `-` для розряду (від цього залежать алерти струму, холодного заряду та перегріву при заряді/розряді).

### Як підключити 2 або 3 BMS

Відкрийте `bms-devices.yaml`, розкоментуйте блок `bms2` (та/або `bms3`) і впишіть реальну MAC-адресу, `bms_type` та `bms_cells`. Значення `bms_idx` (`0`, `1`, `2`) та `bms_id` (`bms1`, `bms2`, `bms3`) мають бути унікальними. Після цього перепрошийте ESP32.

### Алерти за замовчуванням для LiFePO4 (`alerts.yaml`)

| Подія | Спрацювання | Скидання |
| --- | --- | --- |
| Розбаланс комірок (Δ) | `> 0.10 В` (debounce 3×) | `< 0.06 В` |
| Низька напруга комірки | `< 2.88 В` (debounce 3×) | `> 3.00 В` |
| Критично низька комірка | `< 2.85 В` (debounce 2×) | `> 2.95 В` |
| Висока напруга комірки | `> 3.60 В` | `< 3.55 В` |
| Температура АКБ | `> 40 °C` | `< 37 °C` |
| Температура плати BMS | `> 70 °C` | `< 60 °C` |
| Холодний заряд | заряд і `< 0 °C` | `> 3 °C` або стоп |
| Втрата зв'язку JK BMS | `> 60 с` (`> 120 с` зі старту) | відновлення (`< 20 с`) |
| Великий струм заряду / розряду | `>= 120 А` / `>= 80 А` | `-10%` від порогу |
| Заряд при перегріві АКБ | заряд і `>= 45 °C` | `< 42 °C` або стоп |
| Розряд при перегріві АКБ | розряд і `>= 55 °C` | `< 52 °C` або стоп |
| Розряд на морозі | розряд і `<= -15 °C` | `> -12 °C` або стоп |

### Безпека

- Додайте `secrets.yaml` до `.gitignore`, щоб не опублікувати паролі та токен Telegram-бота.
- `web_server` використовує Digest-автентифікацію без TLS — відкривайте його лише в довіреній локальній мережі (LAN).

---

## English

A universal **ESPHome (ESP-IDF)** project for monitoring **1 to 3** battery packs (**12V/4S, 24V/8S, 36V/12S, 48V/16S, and up to 24S/32S**) equipped with **JK BMS** boards over Bluetooth Low Energy (BLE). Supports **Telegram** alerts and combined status reports, **Home Assistant** integration, and a local web interface.

> This configuration operates in **read-only** mode (it does not toggle BMS charging/discharging MOSFET switches).
<img width="425" height="441" alt="image" src="https://github.com/user-attachments/assets/7824921c-ec7b-42db-8bcb-708dadb86292" />

### Features

- Universal support for **1S up to 32S** packs (`12V/4S`, `24V/8S`, `36V/12S`, `48V/16S`, `24S`, `32S`). You can even mix different pack sizes on the same ESP32 (e.g., BMS 1 = `8S / 24V`, BMS 2 = `16S / 48V`).
- Monitors **1, 2, or 3** JK BMS units concurrently (`esp32_ble: max_connections: 3`, `syssi/esphome-jk-bms` pinned commit).
- Dedicated `bms-devices.yaml` file for MAC addresses, battery label (`bms_type`), cell count (`bms_cells`), and enabling/disabling batteries without touching the main config.
- Full sensor set per BMS: pack voltage, current, SOC (%), 2 battery temperatures, BMS MOSFET board temperature, min/max/delta cell voltage, cells **1–32** (Telegram automatically prints only the first `bms_cells` cells), and charging/discharging MOSFET status.
- Supports different cell chemistries (**LiFePO4**, **Li-ion/NMC**, **LTO**) — simply adjust the per-cell voltage and temperature thresholds in `alerts.yaml`.
- Independent **Telegram alerts** per battery, prefixed with `[АКБ N]`:
  - hysteresis (one alert per event + recovery notification);
  - debounce against short inrush voltage sags;
  - NTC open-circuit/fault filtering (outside `-35…100 °C`);
  - retry backoff (`120 s`) after HTTPS errors to prevent request storms.
- Telegram commands (restricted to the authorized `tg_chat`, bots ignored):
  - `/status` or **📊 Поточні показники** button — combined report for all enabled BMS units, active warnings, ESP32 uptime, and Wi-Fi RSSI.
  - `/cells` or **🔋 Комірки** button — cell voltages `1..bms_cells` (4 per row), min/max/Δ, and MOSFET switch states for each enabled BMS.
- **Home Assistant** integration (encrypted ESPHome API, `reboot_timeout: 0s`).
- Local web interface (`web_server` v3) protected with Digest auth.
- Over-the-Air (OTA) firmware updates.

### File Structure

| File | Purpose |
| --- | --- |
| `solar-monitor.yaml` | Main ESP32-S3 configuration: Wi-Fi, API, OTA, web server, Telegram polling, and combined report builder. |
| `bms-devices.yaml` | All BMS MAC addresses, `bms_type` labels, `bms_cells` counts, protocol versions, and enabling/disabling of 1–3 batteries. |
| `bms-unit.yaml` | Universal single JK BMS package template (BLE client, cell sensors 1–32, alerts, dynamic report formatting). |
| `alerts.yaml` | Shared alert and warning trigger/clear thresholds (LiFePO4 defaults with NMC & LTO reference values). |
| `secrets.yaml` | Credentials (Wi-Fi, passwords, API key, Telegram bot token & chat ID). **Never commit real secrets to Git!** |
| `create_telegram_bot.txt` | Step-by-step guide to creating a Telegram bot via `@BotFather` (UA + EN). |

### Hardware Requirements

- **ESP32-S3-N16R8** board (16 MB Flash, 8 MB Octal PSRAM) — if using a different variant without Octal PSRAM, adjust or remove the `psram:` block in `solar-monitor.yaml`.
- 1 to 3 battery packs (4S–32S) with **JK BMS** (BLE).

### Quick Start

1. Place all 5 YAML files in the same ESPHome folder.
2. Create a Telegram bot (see `create_telegram_bot.txt`) and fill in `secrets.yaml`:
   - `wifi_ssid`, `wifi_password` — 2.4 GHz Wi-Fi credentials;
   - `ap_password` — fallback hotspot password;
   - `api_key` — 32-byte base64 ESPHome API encryption key;
   - `web_password` — `web_server` password (username: `admin`);
   - `tg_token` — Telegram bot token from `@BotFather`;
   - `tg_chat` — numeric Telegram chat ID.
3. In `bms-devices.yaml`, set the MAC address, `bms_type` label, and `bms_cells` count (`4`, `8`, `12`, `16`, `24`, or `32`):
   - `12V / 4S`:  `bms_type: "LiFePO4 4S / 12V"`,  `bms_cells: '4'`
   - `24V / 8S`:  `bms_type: "LiFePO4 8S / 24V"`,  `bms_cells: '8'`
   - `36V / 12S`: `bms_type: "LiFePO4 12S / 36V"`, `bms_cells: '12'`
   - `48V / 16S`: `bms_type: "LiFePO4 16S / 48V"`, `bms_cells: '16'`
   - `24S`:       `bms_type: "LiFePO4 24S"`,       `bms_cells: '24'`
   - `32S`:       `bms_type: "LiFePO4 32S"`,       `bms_cells: '32'`
4. Verify `bms_protocol` in `bms-devices.yaml`:
   - `JK02_32S` — newer JK boards (`v11+` / `v14+` / `PB`, up to 32S);
   - `JK02_24S` — older JK boards (`< v11`, up to 24S);
   - `JK04` — very old boards (`<= v3.0`).
5. Optionally tune thresholds in `alerts.yaml` (for Li-ion/NMC or LTO, only cell voltage and temperature thresholds need changing — they do not depend on `S` count).
6. Compile and flash:
   ```bash
   esphome run solar-monitor.yaml
   ```

> Verify the sign of the current sensor (`АКБ 1 Струм`): `+` must mean charging and `-` discharging (current, cold-charging, and over-temperature alerts depend on it).

### Adding a 2nd or 3rd BMS

Open `bms-devices.yaml`, uncomment the `bms2` (and/or `bms3`) block, and enter the real MAC address, `bms_type`, and `bms_cells`. Ensure `bms_idx` (`0`, `1`, `2`) and `bms_id` (`bms1`, `bms2`, `bms3`) remain unique, then reflash the ESP32.

### Default Alert Thresholds for LiFePO4 (`alerts.yaml`)

| Event | Trigger | Clear |
| --- | --- | --- |
| Cell imbalance (Δ) | `> 0.10 V` (3× debounce) | `< 0.06 V` |
| Low cell voltage | `< 2.88 V` (3× debounce) | `> 3.00 V` |
| Critically low cell | `< 2.85 V` (2× debounce) | `> 2.95 V` |
| High cell voltage | `> 3.60 V` | `< 3.55 V` |
| Battery temperature | `> 40 °C` | `< 37 °C` |
| BMS board temperature | `> 70 °C` | `< 60 °C` |
| Cold charging | charging & `< 0 °C` | `> 3 °C` or stopped |
| JK BMS connection lost | `> 60 s` (`> 120 s` after boot) | restored (`< 20 s`) |
| High charge / discharge current | `>= 120 A` / `>= 80 A` | `-10%` below threshold |
| Charging while overheated | charging & `>= 45 °C` | `< 42 °C` or stopped |
| Discharging while overheated | discharging & `>= 55 °C` | `< 52 °C` or stopped |
| Discharging in freezing cold | discharging & `<= -15 °C` | `> -12 °C` or stopped |

### Security Notes

- Add `secrets.yaml` to `.gitignore` to avoid committing passwords or your Telegram bot token.
- `web_server` uses Digest auth over plain HTTP (no TLS) — expose it only on a trusted local network (LAN).
