<img width="512" height="512" alt="media_6db645ea69690d05feed4d924dd92bb8" src="https://github.com/user-attachments/assets/9b8af960-b698-42b2-bd8e-12e61658d544" />

EN\
**Current version:** `0.9.0`

**WearSync** brings widgets and shortcuts from your Android smartphone directly to a **Wear OS** system Tile. You can swipe through them without opening an app, and interact with specific buttons within a widget with precise touch targeting.

It’s perfect for things like intercom controls, digital keys, public transit (commuter trains), weather, and other widgets—all while your phone stays in your pocket.

---

## Features
- **Live Widget & Shortcut Mirroring** — Displays the current content of your smartphone widgets on your watch via the Wearable Data Layer.
- **Tile-Based Control** — Swipe through widgets using `◀ / ▶` buttons directly within the Tile carousel, without needing to launch the main app on your watch.
- **Precise Touch Mapping (1:1)** — The app extracts the exact coordinates of buttons and elements from the widget’s layout on your phone, ensuring that individual buttons (e.g., "building entrance" vs. "street gate") remain distinct and clickable. Tapping the Tile header opens a full-screen view, allowing you to interact with any part of the widget interface.
- **"Pocket-Friendly" Interaction** — When you tap a widget on your watch (if enabled for that specific widget), your phone briefly wakes its screen at minimum brightness. If **Extend Unlock / Smart Lock** is active, it bypasses the lock screen, performs the tap, and turns the screen off again after approximately **2.8 seconds**.
- **Compact Design** — You can stack two narrow widgets one above the other on a single watch screen.
- **Material You Styling** — The interface on both your smartphone and watch automatically adapts to your system’s color palette. - **Protection against empty frames** — when performing a "soft" update of widgets containing dynamic lists (e.g., train schedules), the previously saved schedule is not overwritten by transient states such as "loading" or "no items in favorites."

---

## System Requirements
| Device | Requirements |
| --- | --- |
| **Smartphone** | Android 8.0+ (API 26+) |
| **Watch** | Wear OS 3.0+ (API 30+) |
| **Connectivity** | Both devices must be paired with each other |

> **Important:** Both APKs (`:mobile` and `:wear`) must share the same `applicationId` (`com.wearsync.bridge`) and **must be the exact same version**. Furthermore, they must be signed with the same key; otherwise, the Android system will not permit data exchange between the phone and the watch.

---
## Installing Pre-built APKs (from the Releases section)

Download the two files from the latest release in the **Releases** section:\
- `WearSync-Phone-release.apk` — for your smartphone
- `WearSync-Watch-release.apk` — for your watch

### 1. Installation on the smartphone
1. Transfer `WearSync-Phone-release.apk` to your phone (or download it directly from the release page).
2. Open the file and, if prompted, grant permission to install apps from unknown sources.
3. Wait for the installation to complete, then launch **WearSync**.

### 2. Installation on the watch (choose the method that works best for you)

**Preparation on the watch (required for both methods):**\
1. Go to **Settings → System → About → Versions**.
2. Tap **Build number** 7 times to enable Developer Options.
3. Navigate to **Settings → Developer options**. 4. Enable **ADB debugging** and **Wi-Fi debugging** (or **Wireless debugging**).
5. Ensure that your smartphone/PC and the watch are connected to the **same Wi-Fi network**, and note the watch's **IP address and port**.

#### Option A: Without a PC (via smartphone)
1. Install **Bugjaeger**, **Wear Installer 2**, or **WearPlay** from the Google Play Store on your smartphone.
2. Connect to the watch's IP address and port within the app (confirm the debugging request on the watch screen).
3. Select `WearSync-Watch-release.apk` and install it on the watch.

#### Option B: From a computer (via ADB)
```bash
adb connect <WATCH_IP>:<PORT>
adb install WearSync-Watch-release.apk
```
**Initial Setup**\
**On the smartphone**\
Open WearSync and grant the necessary permissions:
Display over other apps (SYSTEM_ALERT_WINDOW) — required for background content updates and waking the screen while in "pocket mode."
Notifications (POST_NOTIFICATIONS) — required for the background synchronization service and as a fallback for waking the screen in "pocket mode" (using `USE_FULL_SCREEN_INTENT`).
Accessibility → WearSync: Screen-off in pocket — a lightweight service that does not read screen content (`canRetrieveWindowContent="false"`). It is used to bypass background launch restrictions on Android 14–16, perform a "soft" swipe when "Extend Unlock" is active, and turn the screen back off after approximately 2.8 seconds.
Ignore battery optimizations — ensures the system does not terminate the background synchronization process. Optional — Extend Unlock (Smart Lock): in your Android settings, designate your watch as a trusted device so that commands issued while your phone is in your pocket (such as unlocking an intercom-controlled door) can be executed without requiring a PIN.
Next:\
Tap to add a widget or shortcut, then select the items you need (e.g., intercom, commuter trains, weather).
For widgets that require interaction while the device is in your pocket (such as an intercom or digital keys), enable "Pocket mode for clicks."
For narrow widgets, you can enable "Compact size" to display two widgets side-by-side on a single page.
**On your watch**
Long-press the watch face (or swipe until you reach the option to add tiles).
Add the "WearSync Widgets" tile.
Cycle through your widgets directly within the tile using the ◀ / ▶ buttons, and tap the desired controls. To interact with a specific point on a widget, tap the tile's header.

**Troubleshooting common issues**\
The phone no longer turns off its screen or bypasses the lock screen after an update.
Android sometimes disables accessibility services when an APK is updated. Go to Settings → Accessibility → WearSync: Screen-off in pocket and re-enable it.
The watch does not detect widgets from the phone.
Ensure that both APKs are signed with the same key, the devices are paired, and WearSync is excluded from battery optimization on your phone.
The lock screen is not bypassed when the intercom button is pressed.
Verify that the accessibility service is enabled and that "Extend Unlock" / "Smart Lock" is configured (if your phone uses a PIN or pattern lock). Android prevents third-party apps from bypassing a PIN on a secured, locked screen.
The commuter train widget appears empty (e.g., "no items in favorites").
As of version 0.9.0, "soft" synchronization—triggered when swiping to the tile—no longer resets the widget list or overwrites the last valid display state with a temporary empty screen. If the widget on your phone's home screen shows an empty list, open it once on your phone to refresh its cache.

**Project structure**\
:mobile — smartphone application (WearSync-Phone, Android 8.0+ / API 26+)\
:wear — application and system Tile for the watch (WearSync-Watch, Wear OS 3.0+ / API 30+)

**For feedback:** nshiptech@gmail.com

❤️Support the project:

- https://www.donationalerts.com/r/bifacial_
- usdt (TRC20) TMXwzynKYfC58wJyFfMkQtWAHKoe7egcqC
- BTC 14zZAZjv6b3b3ipzNihBCVKPuXuweqnMH8

RU\
**Текущая версия:** `0.9.0`\
**WearSync** переносит виджеты и ярлыки с Android-смартфона прямо на системную карточку часов **Wear OS** — с перелистыванием без открытия приложения и точными кликами по отдельным кнопкам виджета.
Удобно для домофона, ключей, транспорта (электрички), погоды и других виджетов, когда телефон лежит в кармане.

---

## Возможности
- **Живое зеркалирование виджетов и ярлыков** — отображение актуального содержимого виджетов со смартфона на часах через Wearable Data Layer.
- **Управление прямо на карточке (Tile)** — листайте виджеты кнопками `◀ / ▶` прямо в карусели циферблата, без запуска основного приложения на часах.
- **Точечные зоны нажатий (1:1)** — координаты реальных кнопок и строк извлекаются из иерархии виджета на телефоне, чтобы отдельные кнопки (например, подъезд / улица) не слипались в одну общую зону. При нажатии на заголовок карточки открывается полноэкранный режим для клика в любую точку изображения.
- **Карманный режим при клике** — при нажатии на виджет с часов (если опция включена для конкретного виджета) смартфон кратковременно пробуждает экран на минимальной яркости, аккуратно проходит экран блокировки при активном **Extend Unlock / Smart Lock**, выполняет нажатие и гасит экран обратно примерно через **2.8 секунды**.
- **Компактный размер** — два узких виджета можно разместить друг под другом на одной странице часов.
- **Оформление Material You** — интерфейс на смартфоне и часах подстраивается под системную палитру.
- **Защита от пустых кадров** — при мягком обновлении виджетов с переменным списком (например, расписание электричек) сохранённое расписание не перезаписывается временными состояниями вроде «загрузка» или «в избранном ничего нет».

---

## Системные требования
| Устройство | Требования |
| --- | --- |
| **Смартфон** | Android 8.0+ (API 26+) |
| **Часы** | Wear OS 3.0+ (API 30+) |
| **Связь** | Оба устройства сопряжены между собой |

> **Важно:** оба APK (`:mobile` и `:wear`) имеют одинаковый `applicationId` (`com.wearsync.bridge`) и **обязательно должны быть одной версии**. Без совпадения подписи система Android не разрешит обмен данными между телефоном и часами.

---
## Установка готовых APK (из раздела Releases)

Скачайте два файла из последнего релиза в разделе **Releases**:
- `WearSync-Phone-release.apk` — для смартфона
- `WearSync-Watch-release.apk` — для часов

### 1. Установка на смартфон
1. Перенесите `WearSync-Phone-release.apk` на телефон (или скачайте напрямую со страницы релиза).
2. Откройте файл и при запросе разрешите установку из неизвестных источников.
3. Дождитесь завершения установки и запустите **WearSync**.

### 2. Установка на часы (выберите удобный способ)

**Подготовка на часах (общая для обоих способов):**
1. Откройте **Настройки → Система → О часах → Версии**.
2. Нажмите **Номер сборки** 7 раз, чтобы включить режим разработчика.
3. Перейдите в **Настройки → Для разработчиков**.
4. Включите **Отладка по ADB** и **Отладка по Wi-Fi** (или **Беспроводная отладка**).
5. Убедитесь, что смартфон / ПК и часы подключены к **одной Wi-Fi сети**, и запомните **IP-адрес и порт** часов.

#### Вариант А: Без ПК (через смартфон)
1. Установите на смартфон **Bugjaeger** или **Wear Installer 2** или **WearPlay** из Google Play.
2. Подключитесь в приложении к IP-адресу и порту часов (подтвердите запрос отладки на экране часов).
3. Выберите `WearSync-Watch-release.apk` и установите на часы.

#### Вариант Б: С компьютера (через ADB)
```bash
adb connect <IP_ЧАСОВ>:<ПОРТ>
adb install WearSync-Watch-release.apk
```

**Первичная настройка**\
**На смартфоне**\
Откройте WearSync и выдайте необходимые разрешения:
Поверх других окон (SYSTEM_ALERT_WINDOW) — нужно для фонового обновления содержимого и пробуждения экрана в карманном режиме.
Уведомления (POST_NOTIFICATIONS) — нужно для работы фоновой службы синхронизации и резервного запуска экрана в карманном режиме (USE_FULL_SCREEN_INTENT).
Спецвозможности → WearSync: Гашение экрана в кармане — лёгкая служба без чтения содержимого экрана (canRetrieveWindowContent="false"). Используется для корректного обхода ограничений фонового запуска на Android 14–16, мягкого свайпа при активном Extend Unlock и выключения экрана обратно через ~2.8 секунды.
Исключение из оптимизации батареи — чтобы система не выгружала фоновую синхронизацию.
Опционально — Extend Unlock (Smart Lock): в настройках Android укажите ваши часы как доверенное устройство, чтобы команды в карманном режиме (например, открытие домофона) проходили без ввода ПИН-кода.
Далее:\
Нажмите добавление виджета или ярлыка и выберите нужные элементы (например, домофон, электрички, погоду).
Для виджетов, которым нужен клик из кармана (домофон, ключи), включите «Карманный режим при клике».
Для узких виджетов можно включить «Компактный размер», чтобы показывать по два виджета на одной странице.
**На часах**\
Удерживайте циферблат (или проведите свайп до добавления карточек).
Добавьте карточку (Tile) «WearSync Виджеты».
Листайте виджеты прямо на карточке кнопками ◀ / ▶ и нажимайте нужные кнопки. Если нужно нажать в произвольную точку — коснитесь заголовка карточки.

**Решение частых проблем**\
После обновления телефон перестал гасить экран или пропускать экран блокировки.
Android иногда отключает службу спецвозможностей при обновлении APK — зайдите в Настройки → Спецвозможности → WearSync: Гашение экрана в кармане и включите её заново.
Часы не видят виджеты с телефона.
Проверьте, что оба APK подписаны одним и тем же ключом, устройства сопряжены, а на телефоне WearSync исключён из оптимизации батареи.
Экран блокировки не пропускается при нажатии кнопки домофона.
Убедитесь, что включена служба спецвозможностей и настроен Extend Unlock / Smart Lock (если на телефоне стоит ПИН-код или графический ключ). При защищённом заблокированном экране Android не позволяет стороннему приложению обойти ПИН.
Пустое состояние в виджете электричек (например, «в избранном ничего нет»).
Начиная с v0.9.0 мягкая синхронизация при свайпе на карточку не сбрасывает список виджета и не перезаписывает последний валидный кадр временным пустым экраном. Если сам виджет на рабочем столе телефона показывает пустой список — откройте его один раз на телефоне, чтобы он обновил кэш.

**Структура проекта**\
:mobile — приложение для смартфона (WearSync-Phone, Android 8.0+ / API 26+)\
:wear — приложение и системная карточка Tile для часов (WearSync-Watch, Wear OS 3.0+ / API 30+)

**Для обратной связи:** nshiptech@gmail.com

❤️Ваша поддержка проекта:

- https://www.donationalerts.com/r/bifacial_
- usdt (TRC20) TMXwzynKYfC58wJyFfMkQtWAHKoe7egcqC
- BTC 14zZAZjv6b3b3ipzNihBCVKPuXuweqnMH8
