# LEGO NEXO KNIGHTS: MERLOK 2.0 - v1.4.3

[Русский](#русский) | [English](#english)

---

**LEGO NEXO KNIGHTS: MERLOK 2.0 (v1.4.3)** в одном APK — без ручной установки OBB/data, без отключённых серверов LEGO, с тремя полными озвучками и рабочим локальным турниром Еженедельного босса.

### Основные возможности и исправления

#### Всё в одном APK и три озвучки
- **Один APK (~666 МБ):** все файлы OBB и 1 026 файлов кэша (`data`) вшиты внутрь APK:
  - **Три полные озвучки:** русская (`ru` — 238 бандлов), американская английская (`en-US` — 237 бандлов) и польская (`pl` — 237 бандлов).
  - **Все 16 видеороликов:** вступительные ролики (`RU` / `PL`), 13 сюжетных вставок и финальный ролик кампании.
  - База сканера щитов Vuforia (`QCAR/Shields`), конфиги и обновлённый каталог ресурсов (`ResourcesLoader_Qu.svg`).
- **Авто-распаковка при первом запуске:** при первом старте данные автоматически распаковываются с индикатором прогресса — никаких ручных манипуляций с папками `Android/obb` и `Android/data`.
- **Оффлайн-переключение языка:** смена языка и озвучки в настройках игры работает полностью оффлайн, без запросов на докачку бандлов.

#### Работает с включённым интернетом и без него
- Полностью отключены проверки обновлений, killswitch, проверка минимальной версии и обращения к закрытым серверам LEGO (`Where2Go`, `AppConfig`, `LegoId`, `AssetBundleServer`, `VideoCaching`).
- Убраны 20-секундные зависания на старте и всплывающие окна «Упс! Проверьте подключение».
- Отключены сторонние SDK (`Flurry`, `iPerceptions`), из-за которых игра могла вылетать на карте мира после прохождения сюжетных миссий.

#### Еженедельный босс и Таблица лидеров (оффлайн)
- Убрана обязательная авторизация **LEGO ID** на всех экранах турнира и таблицы лидеров.
- Отключён скрытый флаг `IsChinaConfiguration`, который в оригинальной v1.4.3 прятал турнир при использовании оффлайн-конфига.
- **Встроенный локальный оффлайн-сервер турнира:**
  - Автоматический таймер сброса каждый понедельник в `00:00 UTC` и ротация еженедельного босса (турнир открывается после победы над 2 сюжетными боссами).
  - Локальная **Таблица лидеров** с 10 соперниками NEXO Knights и динамическим обновлением вашего ранга.
  - Ваши лучшие рекорды времени и экипированные NEXO-силы сохраняются локально (`local_weekly_leaderboard.txt`).
- Исправлены оригинальные баги турнира: вылет при первом поражении от еженедельного босса, запуск боя напрямую из таблицы лидеров и **отзеркаленные иконки щитов** в префабе таблицы лидеров.

#### Разблокировка FPS
- Снято ограничение разработчиков по FPS (`Application.targetFrameRate = 30` -> `120`, `vSyncCount = 0`).
- Игра плавно работает на родной частоте экрана устройства (60 / 90 / 120 Гц).

#### Доступ к сохранениям без root-прав
- Встроена автоматическая двусторонняя синхронизация сохранений с внешней папкой приложения (без root и без запроса лишних разрешений на Android 5–14):
  ```text
  Android/data/com.lego.nexoknights.mer143/files/Saves/
  ├── GuestData.bytes                # Основной прогресс игры
  └── local_weekly_leaderboard.txt   # Локальные рекорды Еженедельного босса
  ```
- **Восстановить сохранение:** закройте игру, скопируйте свой `GuestData.bytes` в папку `Saves/` с заменой и запустите игру — более свежий файл подхватится автоматически.

#### Раздельная установка рядом с v1.2.1 и совместимость с Android 5–13
- Пакет переименован в **`com.lego.nexoknights.mer143`** (название на экране — **`Merlok 2.0 1.4.3`**), поэтому **v1.4.3 и v1.2.1 (`com.lego.nexoknights.merlok`) можно установить одновременно** — у каждой версии свои данные и сохранения.
- Исправлен критичный баг v1.4.3 на Android 6–13 с бесконечным запросом разрешения `WRITE_EXTERNAL_STORAGE` на экране запуска.
- Исправлены зависания при запуске на старых устройствах и виртуальных машинах Android 5.
- Удалены лишние разрешения (`WRITE_EXTERNAL_STORAGE`, `READ_EXTERNAL_STORAGE`, `GET_TASKS`, `CHECK_LICENSE`); разрешение `CAMERA` сохранено для сканера NEXO-щитов.

### Установка

1. Скачайте последний APK из раздела **[Releases](../../releases)**.
2. Установите APK на устройство.

> **Обновление:** новые сборки подписываются тем же ключом, поэтому обновляться можно прямо поверх установленной `Merlok 2.0 1.4.3` без удаления и без потери прогресса.

## Как установить игру на новых версиях Android (Android 14–16)

На новых версиях Android система блокирует установку старых APK из-за низкого `targetSdk`. Этот блок можно обойти прямо на телефоне без ПК и без root-прав:

1. **Скачайте APK игры** из раздела Releases
2. **Установите и запустите Shizuku** по видеоинструкции:
   https://youtu.be/pLjp4wmA_CY?si=GpUgCrctnKE2Mwec
3. **Скачайте и установите InstallWithOptions:**
   https://github.com/zacharee/InstallWithOptions/releases
4. **Выдайте InstallWithOptions доступ через Shizuku**, откройте программу и выберите скачанный APK игры.
5. **Поставьте галочку «Обход блока SDK с низким целевым значением»** (*Bypass Low Target SDK Block*) и нажмите **«Установить»** (*Install*).
6. **Готово — запускайте игру!**

> **Примечание:** способ работает на устройствах с поддержкой 32-bit `armeabi-v7a`. Если смартфон поддерживает исключительно 64-bit `arm64-v8a` (без 32-битного слоя), установить 32-битную игру нативно не получится — в этом случае используйте виртуальную машину/эмулятор с поддержкой `armeabi-v7a`.
### Системные требования

- **ОС:** Android 5.0 – Android 13+
- **Архитектура:** устройства с поддержкой 32-bit **`armeabi-v7a`**
  *(устройства, поддерживающие исключительно 64-bit `arm64-v8a` без 32-битной прослойки, не смогут запустить 32-битный движок Unity 5.3 нативно — используйте эмулятор/ВМ с поддержкой `armeabi-v7a`).*

---

## English

Standalone, fixed offline build of **LEGO NEXO KNIGHTS: MERLOK 2.0 (v1.4.3)** in a single APK — no manual OBB/data installation, no defunct LEGO servers required, with three full voice-overs and a working local Weekly Boss tournament.

### Key Features & Fixes

#### All-in-One APK & Three Voice-Overs
- **Single APK (~666 MB):** all OBB assets and 1,026 cache files (`data`) are packed directly inside the APK:
  - **Three full voice-overs:** Russian (`ru` — 238 bundles), American English (`en-US` — 237 bundles), and Polish (`pl` — 237 bundles).
  - **All 16 videos:** intro cinematics (`RU` / `PL`), 13 story cutscenes, and the campaign ending cinematic.
  - Vuforia shield scanner database (`QCAR/Shields`), configs, and updated resource catalog (`ResourcesLoader_Qu.svg`).
- **Auto-extraction on first launch:** game data unpacks automatically with a progress bar on first start — no manual `Android/obb` or `Android/data` setup required.
- **Offline language switching:** switching language and voice-over in the in-game settings works completely offline with no download prompts.

#### Works Both Online and Offline
- Completely disabled update checks, killswitch, minimum version checks, and calls to discontinued LEGO servers (`Where2Go`, `AppConfig`, `LegoId`, `AssetBundleServer`, `VideoCaching`).
- Eliminated 20-second startup freezes and "Oops! Check your connection" popups.
- Disabled third-party SDKs (`Flurry`, `iPerceptions`) that could crash the game on the World Map after completing story missions.

#### Weekly Boss & Leaderboard (Offline)
- Removed mandatory **LEGO ID** login across all tournament and leaderboard screens.
- Disabled the hidden `IsChinaConfiguration` flag that hid the tournament in stock v1.4.3 when running with an offline config.
- **Built-in local offline tournament backend:**
  - Automatic weekly reset timer every Monday at `00:00 UTC` and Weekly Boss rotation (tournament unlocks after defeating 2 story bosses).
  - Local **Leaderboard** with 10 NEXO Knights rivals and dynamic player rank updates.
  - Your best completion times and equipped NEXO Powers are saved locally (`local_weekly_leaderboard.txt`).
- Fixed original tournament bugs: crash on first defeat against the Weekly Boss, launching battles directly from the leaderboard, and **horizontally mirrored shield icons** in the leaderboard prefab.

#### Unlocked FPS
- Removed the developer FPS cap (`Application.targetFrameRate = 30` -> `120`, `vSyncCount = 0`).
- Runs smoothly at your screen's native refresh rate (60 / 90 / 120 Hz).

#### No-Root Save Access
- Built-in automatic two-way save sync with the app's external folder (no root and no extra storage permissions required on Android 5–14):
  ```text
  Android/data/com.lego.nexoknights.mer143/files/Saves/
  ├── GuestData.bytes                # Main game progress
  └── local_weekly_leaderboard.txt   # Local Weekly Boss records
  ```
- **Restore a save:** close the game, copy your `GuestData.bytes` into `Saves/` replacing the existing file, and launch the game — the newer file is picked up automatically.

#### Side-by-Side Install with v1.2.1 & Android 5–13 Compatibility
- Package name changed to **`com.lego.nexoknights.mer143`** (app label: **`Merlok 2.0 1.4.3`**), so **v1.4.3 and v1.2.1 (`com.lego.nexoknights.merlok`) can be installed side-by-side** with separate data and saves.
- Fixed the critical v1.4.3 bug on Android 6–13 causing an infinite `WRITE_EXTERNAL_STORAGE` permission loop on startup.
- Fixed startup freezes on older devices and Android 5 virtual machines.
- Removed unnecessary permissions (`WRITE_EXTERNAL_STORAGE`, `READ_EXTERNAL_STORAGE`, `GET_TASKS`, `CHECK_LICENSE`); `CAMERA` permission is preserved for the NEXO Shield scanner.

### Installation

1. Download the latest APK from **[Releases](../../releases)**.
2. Install the APK on your device.

> **Updating:** new releases are signed with the same key, so you can install updates directly over an existing `Merlok 2.0 1.4.3` installation without uninstalling or losing progress.

## How to Install on Newer Android Versions (Android 14–16)

Newer Android versions block installing older APKs with a low `targetSdk`. You can bypass this restriction directly on your phone without a PC or root:

1. **Download the game APK** from Releases:
2. **Install and start Shizuku** (video guide):
   https://youtu.be/pLjp4wmA_CY?si=GpUgCrctnKE2Mwec
3. **Download and install InstallWithOptions:**
   https://github.com/zacharee/InstallWithOptions/releases
4. **Grant Shizuku permission to InstallWithOptions**, open the app, and select the downloaded game APK.
5. **Enable "Bypass Low Target SDK Block"** and tap **Install**.
6. **Done — launch the game and play!**

> **Note:** this method requires a device with 32-bit `armeabi-v7a` support. On strictly 64-bit-only (`arm64-v8a`) devices without a 32-bit compatibility layer, use a VM/emulator that supports `armeabi-v7a`.

### System Requirements

- **OS:** Android 5.0 – Android 13+
- **Architecture:** devices supporting 32-bit **`armeabi-v7a`**
  *(64-bit-only `arm64-v8a` devices without a 32-bit compatibility layer cannot run the 32-bit Unity 5.3 engine natively — use an emulator/VM with `armeabi-v7a` support).*
