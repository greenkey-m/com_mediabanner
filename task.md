# com_mediabanner — план работ

Дата: 2026-07-06  
Решение: **паритет** с Unite Revolution Slider (без упрощения до DJ-ImageSlider).  
Архитектура: [`architecture.md`](architecture.md)

---

## Цель

Заменить `com_uniterevolution2` + `mod_unite_revolution2` на:

| Часть | Назначение |
|-------|------------|
| `com_mediabanner` | Хранение, админка, API, импорт |
| `mod_mediabanner` | Вывод на сайте (позиция `banner`) |
| **Player** (GSAP + DOM) | Показ баннеров на фронте и в превью |
| **Editor** (отдельный SPA) | Визуальное создание/редактирование баннеров |

Формат данных: **JSON** `mediabanner/v1` + медиафайлы в `images/mediabanner/{alias}/`.

---

## Эталон паритета (triumf40)

Слайдер **«Triumf»** (alias `triumf`), 5 опубликованных слайдов из 7.

Проверять визуально против: https://triumf40.prod/ (главная, категория Production).

| Функция | Требование |
|---------|------------|
| Layout | fullwidth, базовый размер 960×350 |
| Фон | image, cover, Ken Burns 100→120 %, ~9 с |
| Слои | text (+ image при наличии), позиции left/top |
| Стили | `large_text`, `green1`, `yellow`, `white1`, `shadow`, `large_bg_red`, `shadowbox` |
| In/out | `sfr`, `lfr`, `lfb`, `tp-fade` и др. (маппинг preset) |
| Навигация | bullets, стрелки, autoplay ~9 с, touch/swipe |
| Назначение | пункты меню 101 (главная), 107 (Production) |
| a11y | pause, keyboard, `prefers-reduced-motion` |

---

## Проблема экспорта из Unite Slider

### Симптом

ZIP-экспорт в админке `com_uniterevolution2` даёт **битый архив**. Внутри — текст PHP-ошибок, например:

```
Deprecated: Function create_function() is deprecated in
.../inc_php/framework/pomo/translations.php on line 171
```

### Причина

- Компонент рассчитан на **PHP 5–7 / Joomla 3**.
- На **PHP 8+** `create_function()` удалена; даже на PHP 7.4 — deprecated.
- Предупреждения/ошибки **попадают в тело ответа** до бинарных данных ZIP → архив повреждён.
- Аналогичные вызовы `create_function()` есть ещё в `pomo/po.php`, `functions_wordpress.class.php`.

В самом UI Unite Slider есть подсказка: кнопка **«Export Slider - No Zip»** — «когда zip export don't works».

### Вывод

**Не полагаться на ZIP-экспорт** как на единственный источник миграции.

---

## Стратегия миграции данных (приоритет)

### Вариант A — прямой импорт из MySQL (рекомендуется)

Данные слайдера уже есть в БД prod:

- `t40_revslider_sliders` — 1 запись (Triumf)
- `t40_revslider_slides` — 7 слайдов (JSON `params` + JSON `layers`)
- `t40_revslider_css` — 50 стилей подписей
- SQL-дамп: `triumf40.prod/public/dump-t40-202202120546.sql` (и `t40.sql`)

**Задача этапа 1:** конвертер `RevSliderDbImporter` читает эти таблицы (или JSON-экспорт из SQL) → `mediabanner/v1`.

Плюсы: не зависит от сломанной админки, воспроизводимо, в git можно хранить анонимизированный JSON-эталон.

### Вариант B — Export Slider - No Zip

В админке Unite Slider: **Import / Export → «Export Slider - No Zip»**.

- Выдаёт **TXT** с `serialize()` PHP (не JSON), без ZIP.
- Может сработать, если отключить вывод ошибок (`display_errors=Off`) или запустить на PHP 7.4.
- Конвертер: `unserialize()` → маппинг → `mediabanner/v1`.

Попробовать **до** разработки импортера, как дополнительная проверка.

### Вариант C — одноразовый PHP-скрипт на старом сайте

Скрипт вне Joomla UI:

- подключается к БД prod;
- читает `revslider_*`;
- пишет `triumf-export.json` + копирует `images/uniterevolution/triumf/`.

Не требует починки админки.

### Вариант D — починить экспорт на prod (опционально, низкий приоритет)

Только если нужен ZIP для других слайдеров в будущем:

- временно PHP 7.4 для админки;
- или патч `create_function` → анонимные функции в `pomo/*.php`;
- `display_errors=Off` при export AJAX.

**Не блокирует** разработку `com_mediabanner`.

### Вариант E — ручная сборка (запасной)

5 активных слайдов — допустимо вручную в JSON/админке, если импорт застрянет. Использовать только как fallback.

---

## Этапы разработки

### Этап 0. Подготовка и миграционные данные

**Срок:** ~1 неделя  
**Статус:** [ ] не начат

#### Задачи

- [ ] **0.1** Зафиксировать чеклист паритета (см. выше) + скриншоты/видео эталона prod
- [ ] **0.2** Извлечь данные слайдера **из MySQL** (вариант A):
  - экспорт строк `revslider_sliders`, `revslider_slides`, `revslider_css` в файлы `migration/source/*.json`
  - инвентарь медиа: `images/uniterevolution/triumf/`, `images/slider/`
- [ ] **0.3** Попробовать **Export - No Zip** (вариант B), сохранить TXT если получится
- [ ] **0.4** Утвердить схему `mediabanner/v1` (см. `architecture.md` §6.4)
- [ ] **0.5** Scaffold репозитория:
  - `administrator/components/com_mediabanner/`
  - `components/com_mediabanner/`
  - `modules/mod_mediabanner/`
  - `media/com_mediabanner/`
  - `mediabanner.xml` (package или отдельные манифесты)
- [ ] **0.6** Настроить сборку: composer autoload PSR-4, npm для player/editor (позже)

#### Результат этапа

- Папка `migration/source/` с данными triumf
- Репозиторий с пустым, устанавливаемым каркасом J6
- Понятно, откуда брать данные (БД, не ZIP)

---

### Этап 1. Плеер + хранение + импорт

**Срок:** 3–4 недели  
**Статус:** [ ] не начат  
**Цель:** баннер triumf на triumf40.update **без SPA-редактора**

#### 1.1 База данных и модели

- [ ] Таблицы `#__mediabanner_banners`, `#__mediabanner_slides`
- [ ] Table-классы, Model (Banner, Slide), валидация alias
- [ ] Поле `document` (JSON) на слайд; `params` (JSON) на баннер

#### 1.2 Админка (минимальная)

- [ ] Список баннеров, публикация
- [ ] Просмотр слайдов (список, ordering), без визуального редактора
- [ ] Кнопка «Импорт» (файл JSON / legacy)
- [ ] Превью баннера (iframe с site preview URL)
- [ ] ACL: `core.manage`, `core.edit`, `core.delete`

#### 1.3 Импорт RevSlider

- [ ] **RevSliderDbImporter** — из SQL/JSON таблиц (вариант A)
- [ ] **RevSliderSerializeImporter** — из TXT No-Zip (вариант B), если появится файл
- [ ] Маппинг анимаций: `sfr`→`slideFromRight`, `lfr`→`slideFromLeft`, `lfb`→`slideFromBottom`, …
- [ ] Маппинг стилей из `revslider_css` → `styles` в JSON + CSS-файл
- [ ] Копирование изображений в `images/mediabanner/triumf/`
- [ ] Unit-тест: импорт → валидный `mediabanner/v1` для 5 published slides

#### 1.4 Player (PHP + JS)

- [ ] `PlayerRenderer` — SSR: разметка слайдов и слоёв
- [ ] `player.js` — GSAP 3:
  - смена слайдов, autoplay, delay
  - Ken Burns на фоне
  - in/out preset-анимации слоёв
  - bullets, arrows, touch
- [ ] `player.css` + перенос caption-стилей из `templates/triumf/css/revbanner.css`
- [ ] WebAssetManager J6, без jQuery
- [ ] `prefers-reduced-motion`: статичный первый кадр

#### 1.5 Модуль

- [ ] `mod_mediabanner` — выбор баннера по id
- [ ] Параметры: lazy load, class suffix
- [ ] Установка на позицию `banner` в `templates/triumf`
- [ ] Назначение: menu items 101, 107 (как mod_unite_revolution2 id 89)

#### 1.6 Приёмка этапа 1

- [ ] Визуальное сравнение с prod (desktop + mobile)
- [ ] Нет ошибок в консоли
- [ ] Импорт повторяем из `migration/source/` без ручной правки

---

### Этап 2. SPA-редактор

**Срок:** 4–6 недель  
**Статус:** [ ] не начат  
**Цель:** создание и правка баннеров без JSON вручную

#### 2.1 Инфраструктура редактора

- [ ] Отдельный npm-проект `editor/` (React или Vue — решить на старте этапа)
- [ ] Сборка → `media/com_mediabanner/editor/`
- [ ] Вход из админки: `view=editor&slide_id=N` (iframe или full page)
- [ ] JSON API: GET/PUT `document` слайда, CSRF + Joomla auth

#### 2.2 Функции редактора (MVP)

- [ ] Холст с размерами баннера (960×350)
- [ ] Панель слоёв (list, visibility, z-order)
- [ ] Типы слоёв: **text**, **image**
- [ ] Drag позиционирование на холсте
- [ ] Свойства слоя: стиль (CSS class), текст, ссылка
- [ ] Фон слайда: image, fit, position, Ken Burns toggle + params
- [ ] In/out: preset, duration, delay, easing
- [ ] Timeline: визуализация длительности слайда
- [ ] **Live preview через тот же `player.js`** (не дублировать логику)

#### 2.3 Стили слоёв

- [ ] Справочник стилей баннера (аналог `revslider_css`)
- [ ] Редактор CSS для класса или привязка к глобальным стилям баннера

#### 2.4 Приёмка этапа 2

- [ ] Создать новый тестовый слайд с нуля в редакторе
- [ ] Отредактировать существующий слайд triumf, сохранить, проверить на фронте
- [ ] Превью в редакторе = фронт (pixel-close)

---

### Этап 3. Продукт и полировка

**Срок:** 2–3 недели  
**Статус:** [ ] не начат

- [ ] Экспорт баннера JSON/ZIP из админки
- [ ] Дублирование баннера и слайдов
- [ ] Drag-and-drop порядка слайдов в списке
- [ ] Плагин `plg_content_mediabanner` — вставка в статьи (опционально)
- [ ] README: установка, импорт, редактор
- [ ] Регрессия triumf после изменений

#### Отложено (после v1)

- [ ] Видео-слои (YouTube/Vimeo/HTML5)
- [ ] Статические слои между слайдами
- [ ] Responsive breakpoints (как custom в RevSlider)
- [ ] Loop-анимации слоёв

---

## Сводный график

| Этап | Срок | Результат |
|------|------|-----------|
| 0. Подготовка + данные из БД | ~1 нед | `migration/source/`, scaffold |
| 1. Плеер + импорт | 3–4 нед | **баннер на сайте** |
| 2. SPA-редактор | 4–6 нед | **визуальное редактирование** |
| 3. Полировка | 2–3 нед | продукт для других проектов Greenkey |

**Итого:** ~2.5–3.5 месяца (1 разработчик).

---

## Порядок работ (важно)

```
Этап 0 (данные из БД)
    ↓
Этап 1 (player + импорт)  ← triumf живёт на новом сайте
    ↓
Этап 2 (SPA editor)       ← когда JSON и player стабильны
    ↓
Этап 3 (polish)
```

Редактор **не начинать** до стабилизации формата JSON и `player.js`.

---

## Структура репозитория (целевая)

```
com_mediabanner/
├── architecture.md
├── task.md
├── README.md
├── migration/
│   ├── source/              # дамп revslider из БД
│   ├── scripts/             # одноразовые конвертеры
│   └── triumf-v1.json       # эталон после импорта
├── administrator/components/com_mediabanner/
├── components/com_mediabanner/
├── modules/mod_mediabanner/
├── media/com_mediabanner/
│   ├── js/player.js
│   ├── css/player.css
│   └── editor/              # сборка SPA (этап 2)
├── editor/                  # исходники SPA (npm)
└── tests/
```

---

## Риски и митигация

| Риск | Митигация |
|------|-----------|
| ZIP/экспорт Unite Slider не работает | **Импорт из MySQL** (этап 0.2), не блокер |
| PHP warnings в старой админке | Не использовать админку для миграции |
| Расхождение preview и фронта | Один `player.js` для обоих |
| Долгая разработка редактора | Этап 1 даёт рабочий сайт раньше |
| Не все preset Revolution | Маппинг только используемых на triumf + расширение по мере надобности |

---

## Ближайшие действия (что сделать первым)

1. [ ] Выполнить **этап 0.2**: выгрузить `revslider_*` из БД prod в `migration/source/`
2. [ ] Скопировать `images/uniterevolution/triumf/` в `migration/media/`
3. [ ] Создать scaffold J6 component (этап 0.5)
4. [ ] Реализовать `RevSliderDbImporter` (этап 1.3) — первый код с реальной пользой
5. [ ] Параллельно попробовать **Export - No Zip** в админке (этап 0.3) — необязательно

---

## Связанные документы

- [`architecture.md`](architecture.md) — техническая архитектура, JSON-схема, сравнение решений
- Старый компонент: `C:\OSPanel\home\triumf40.prod\public\administrator\components\com_uniterevolution2`
- SQL-дамп: `C:\OSPanel\home\triumf40.prod\public\dump-t40-202202120546.sql`
- Шаблон (стили): `triumf40.update/templates/triumf/css/revbanner.css`
