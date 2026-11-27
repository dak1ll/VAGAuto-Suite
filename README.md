# VAGAuto-Suite — AnyAuto + UnknownAuto (RU, без root)

Единая точка скачивания готовых APK и русскоязычных инструкций для вывода любых приложений телефона на экран **Android Auto** без root-прав (через **Shizuku** / **Shevery**).

👉 **[Скачать последний релиз (обе APK + контрольные суммы SHA-256)](https://github.com/dak1ll/VAGAuto-Suite/releases/latest)**

| Компонент | Назначение | Исходный код и релизы | Лицензия |
|---|---|---|---|
| **AnyAuto** (`AnyAuto-v*.apk`) | Трансляция любых приложений телефона на экран Android Auto + автообновление | [dak1ll/AnyVAGAuto](https://github.com/dak1ll/AnyVAGAuto) (форк [GitMag/AnyAuto](https://github.com/GitMag/AnyAuto)) | GPL-3.0 |
| **UnknownAuto** (`UnknownAuto-v*.apk`) | Установщик с меткой Google Play без ПК + офлайн-мердж `.xapk` без root | [dak1ll/VAGAuto](https://github.com/dak1ll/VAGAuto) (форк [GitMag/UnknownAuto](https://github.com/GitMag/UnknownAuto)) | MIT |
| **Shizuku / Shevery** | Права `shell` (UID `2000`) без root через *Беспроводную отладку* | [Shizuku](https://github.com/RikkaApps/Shizuku/releases/latest) ([сайт](https://shizuku.rikka.app/)) · [Shevery](https://github.com/HmnDev-Tech/shevery/releases/latest) | Apache-2.0 / GPL |

> *Сторонние APK (`Shizuku` / `Shevery`) не включаются в этот репозиторий и не перезаливаются — скачивайте их только по официальным ссылкам разработчиков выше.*

---

## Перед установкой (ВАЖНО)

1. **Удалите оригинальные версии от `GitMag`, если устанавливали их раньше.**
   У сборок `dak1ll` свой постоянный релизный ключ подписи — Android отклонит установку «поверх» оригиналов от `GitMag`. Сначала удалите старые `AnyAuto` и `UnknownAuto`.
2. **Устанавливайте `AnyAuto` строго через `UnknownAuto`.**
   Сам `UnknownAuto` можно поставить обычным способом (из проводника или через `adb`). А вот `AnyAuto-*.apk` нужно открыть и установить **внутри `UnknownAuto`**, чтобы Android Auto видел системную метку Google Play (`com.android.vending`).

---

## Быстрая установка за 4 шага (без root, Android 10–17)

1. Скачайте и установите **[Shizuku](https://github.com/RikkaApps/Shizuku/releases/latest)** или **[Shevery](https://github.com/HmnDev-Tech/shevery/releases/latest)** (рекомендуется для автозапуска после перезагрузки). Запустите службу через *Беспроводную отладку* (на Android 11+ ПК не нужен; на Android 10 запуск Shizuku по проводу через `adb`).
2. Скачайте из **[последнего релиза `VAGAuto-Suite`](https://github.com/dak1ll/VAGAuto-Suite/releases/latest)** оба файла:
   - `UnknownAuto-<версия>.apk`
   - `AnyAuto-<версия>.apk`
3. Установите `UnknownAuto` как обычный APK, выдайте ему разрешение *«Установка из неизвестных источников»* и доступ к Shizuku (*«Разрешать всегда»*).
4. Откройте `UnknownAuto` → **Выбрать APK или XAPK…** → выберите `AnyAuto-<версия>.apk` → **Установить для Android Auto** → убедитесь, что появился зелёный баннер `✔ ... Android Auto примет его`.

После этого откройте **AnyAuto**, отметьте нужные приложения и проверьте работу кнопкой **Попробовать** на телефоне или подключившись к авто.

Подробный гайд по **автозапуску Shizuku / Shevery после перезагрузки** (MacroDroid / Tasker, работа без домашнего Wi-Fi и полный чек-лист Xiaomi / HyperOS / MIUI):
👉 **[docs/shizuku-autostart-ru.md](docs/shizuku-autostart-ru.md)**

---

## Что нового в этой сборке

### В `AnyAuto` ([dak1ll/AnyVAGAuto](https://github.com/dak1ll/AnyVAGAuto))
- **Профили для каждого приложения:** индивидуальный DPI (`Авто`, `120`, `160`, `200`, `240`, `320`), отступ от краёв (`0 / 16 / 32 dp`) и ориентация (`Фиксировать альбомную` / `По приложению`).
- **Временное пробуждение для голоса:** опция `⋮ → Клавиатура → Кратко будить экран телефона для голоса` включает экран только на время работы микрофона клавиатуры и гасит обратно без ложного срабатывания защиты `PhonePower` (`fights`).
- **Быстрое переключение и разделение экрана:** кнопка **`Пред.`** в боковой панели на экране авто (1 клик назад к прошлому приложению) + экспериментальный режим `⋮ → Разделение экрана (Freeform)` (Android 11+, `60/40`).
- **Диагностика HyperOS / MIUI и батареи (`OemHealth`):** автоматические карточки-подсказки на главном экране при ограничениях фона или блокировке `INJECT_EVENTS` («Отладка по USB (Настройки безопасности)»).
- **Полная русская локализация** всего интерфейса и **автопроверка обновлений (`Updater`)** из релизов `dak1ll/AnyVAGAuto`.

### В `UnknownAuto` ([dak1ll/VAGAuto](https://github.com/dak1ll/VAGAuto))
- **Полная русская локализация** всех экранов, статусных баннеров, диалогов и журнала установки.
- **Поддержка форков `Shevery`** наравне с официальным `Shizuku` при установке с меткой Play.
- **Офлайн-объединение `.xapk` без root (`SplitMerger`):** кнопка **«Объединить в 1 APK (смена подписи)»** собирает base + split APK через `ARSCLib` в единый APK, подписывает его локальным ключом устройства (`apksig` v1/v2/v3) и позволяет установить через Shizuku с меткой Google Play.

---

## Честные ограничения без root

- **Защищённые окна (`FLAG_SECURE`):** банковские клиенты, DRM-стриминги (Netflix, Кинопоиск и др.) и вкладки инкогнито отображаются чёрным экраном.
- **Звук:** AnyAuto транслирует изображение и тачи, звук идёт через Bluetooth или стандартный аудиоканал Android Auto отдельно.
- **Кнопка клавиатуры в авто:** принудительное открытие/скрытие IME кнопкой `Клавиа.` требует **Android 11+**.
- **Xiaomi / HyperOS / MIUI:** без включённого пункта **«Отладка по USB (Настройки безопасности)»** в *Для разработчиков* нажатия на экране авто работать не будут.
- **Переподпись `.xapk` в `UnknownAuto`:** из-за локальной смены подписи установленную ранее версию приложения нужно сначала удалить, приложения со строгой проверкой подписи разработчика могут не запуститься, а файлы OBB без root в `/Android/obb` не копируются.

---

## Исходный код, сборка и лицензии

Все исходники и CI/CD-пайплайны живут в соответствующих форках с сохранением оригинальных лицензий:
- **[dak1ll/AnyVAGAuto](https://github.com/dak1ll/AnyVAGAuto)** — **GPL-3.0** (форк [GitMag/AnyAuto](https://github.com/GitMag/AnyAuto)).
- **[dak1ll/VAGAuto](https://github.com/dak1ll/VAGAuto)** — **MIT** (форк [GitMag/UnknownAuto](https://github.com/GitMag/UnknownAuto)).

Подробнее о лицензиях и сторонних библиотеках см. [LICENSES.md](LICENSES.md).
