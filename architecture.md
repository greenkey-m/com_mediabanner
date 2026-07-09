# com_mediabanner — анализ и архитектура

Дата: 2026-07-05  
Контекст: замена `com_uniterevolution2` (Unite Slider / ThemePunch Revolution Slider 4.x) на Joomla 6 для сайта triumf40 и потенциально других проектов Greenkey.

---

## 1. Краткий вывод

| Вопрос | Рекомендация |
|--------|--------------|
| Портировать `com_uniterevolution2` на J6? | **Нет** — устаревший стек (jQuery 1.11, WP-эмулятор, PHP 8+ несовместим) |
| Готовый слайдер только для triumf40 (1 баннер, 5 слайдов)? | **DJ-ImageSlider** или **Swiper Slider** — быстрый путь без слоёв |
| Нужны слои, анимации, Ken Burns, как у Revolution? | **Собственный `com_mediabanner`** — готовых J6-решений с визуальным редактором слоёв нет |
| Редактор баннеров | **Фаза 1:** упрощённый админ-CRUD в Joomla; **Фаза 2:** отдельный SPA-редактор на **GSAP + DOM** (или Konva для canvas-превью); **не** встраивать html5-studio (лицензия ELv2) |
| Формат хранения | **JSON** (версионированная схема) + медиафайлы в `images/mediabanner/` |
| Плеер на фронте | **GSAP 3** + семантический **HTML/CSS** (слои как DOM), без jQuery |

---

## 2. Анализ com_uniterevolution2

### 2.1. Общие сведения

| Параметр | Значение |
|----------|----------|
| Название | Unite Slider (ранее Unite Revolution Slider) |
| Версия компонента | 5.0.14 |
| Движок | ThemePunch Revolution Slider **4.8.2** (внутр. revision 5.0.4) |
| Автор | Unite CMS / Valiano (unitecms.net) |
| Лицензия | GPLv3 |
| Целевая Joomla | 1.7–3.x (на J4/J5/J6 **не работает** без серьёзного рефакторинга) |

Пути на prod:  
`administrator/components/com_uniterevolution2`, `modules/mod_unite_revolution2`, `media/com_uniterevolution2`.

### 2.2. Возможности (что нужно воспроизвести или заменить)

**Слайдер:**
- Типы: fixed, custom responsive, **fullwidth**, fullscreen
- Размер на triumf40: 960×350, fullwidth, задержка 9 с, bullets, стрелки, touch/swipe
- Ken Burns на фоне (`kenburn_effect`, zoom 100→120 %, 9 с)
- Lazy load, parallax (опционально)

**Слои (layers) на слайде:**
- Типы: text, image, video (YouTube/Vimeo/HTML5)
- Позиционирование: left/top, выравнивание, z-index через порядок
- Вход/выход: preset-анимации (`sfr`, `lfr`, `lfb`, `tp-fade`, `randomrotate` и др.)
- Easing: Power3, Linear и др. (GreenSock / ThemePunch)
- Loop-анимации (`rs-pulse` и т.д.)
- Статические слои между слайдами
- Стили подписей: 50 CSS-классов в БД (6 кастомных Triumf: `green1`, `yellow`, `white1`, `shadow`, `large_bg_red`, `shadowbox`)

**Админка:**
- HTML5 drag-and-drop редактор слоёв (не Flash)
- Импорт/экспорт слайдера в **ZIP** (`slider_export.txt` + изображения) или TXT
- CodeMirror для CSS, Google Fonts, превью

**Архитектура (упрощённо):**
```
mod_unite_revolution2
  → require administrator/.../includes.php
  → RevSliderOutput::putSliderBase($id)
  → jquery.themepunch.tools + revolution.min.js
  → HTML + inline init

com_uniterevolution2 (site)
  → только endpoint getcaptions (динамический CSS)
```

Админка построена через **WordPress-эмулятор** (`wpemulator.class.php`) — порт WP-плагина Revolution Slider.

### 2.3. Хранение данных

**Таблицы MySQL (префикс `t40_` на prod):**

| Таблица | Назначение |
|---------|------------|
| `revslider_sliders` | Метаданные + JSON `params` |
| `revslider_slides` | Слайды: `slider_id`, `slide_order`, JSON `params`, JSON **`layers`** |
| `revslider_static_slides` | Статические оверлеи |
| `revslider_settings` | Глобальные настройки |
| `revslider_css` | Динамические стили подписей |
| `revslider_layer_animations` | Пользовательские анимации |

Слои и настройки — **JSON в TEXT-полях**. Пример слоя: текст, координаты, `animation`/`endanimation`, `style`, `speed`, `easing`, Ken Burns на уровне слайда.

**Файлы:**
- `media/com_uniterevolution2/assets/rs-plugin/` — JS/CSS/fonts Revolution
- `images/uniterevolution/triumf/...` — медиа слайдера
- `images/slider/...` — доп. фоны

### 2.4. Встраивание на фронте

- **Модуль** `mod_unite_revolution2`, позиция **`top`** (triumf31)
- В новом шаблоне triumf — позиция **`banner`** (`<jdoc:include type="modules" name="banner" />`)
- Назначение модуля: пункты меню **101** (главная) и **107** (категория Production)
- Плагинов и shortcode на фронте **нет**

### 2.5. Масштаб на triumf40.prod

| Сущность | Количество |
|----------|------------|
| Слайдеры | **1** («Triumf», alias `triumf`, fullwidth) |
| Слайды | **7** (5 опубликованы) |
| Модули | **1** (id 89, «Слайдер Unite Revolution») |
| Кастомные анимации | 0 |
| Стили подписей | 50 (6 кастомных) |

В шаблоне `triumf` уже перенесены стили `.tp-caption` в `css/revbanner.css` (~3200 строк) — заготовка под визуальное сходство.

### 2.6. Почему не портировать as-is

- Зависимость от jQuery 1.11 и Revolution 4.8 (конфликты с J6/Bootstrap 5)
- WP-эмулятор, `JError`, устаревшие API Joomla 3
- Нет поддержки Unite CMS для Joomla 4+
- PHP 8+ ломает legacy-код
- GPLv3 + проприетарные ассеты ThemePunch — юридически и технически тупик для долгосрочной поддержки

---

## 3. Готовые open-source решения (Joomla, только плеер)

Эти решения закрывают **карусель изображений**, но **не** полноценный layer-based редактор как Revolution.

### 3.1. DJ-ImageSlider (рекомендуется как «быстрый путь»)

- **Сайт:** [extensions.joomla.org/extension/dj-imageslider/](https://extensions.joomla.org/extension/dj-imageslider/)
- **Joomla:** 4, 5, **6** (v4.6.6, ноябрь 2025)
- **Лицензия:** GPLv2+
- **Тип:** компонент + модуль, группы слайдов, drag-and-drop порядок
- **Плюсы:** бесплатный, WCAG, touch, CSS3-переходы, RTL, зрелый продукт
- **Минусы:** нет послайдовых слоёв с произвольной анимацией; title/description/link на слайд, не timeline

**Применимость для triumf40:** достаточно, если согласны **упростить** баннер до «фон + текст/кнопка в описании слайда» без точного воспроизведения `.tp-caption` и Ken Burns.

### 3.2. Swiper Slider (Joomla!LABS)

- **Сайт:** [joomlalabs.com/en/extensions/swiper-slider](https://joomlalabs.com/en/extensions/swiper-slider)
- **Joomla:** 4+
- **Движок:** [Swiper.js](https://swiperjs.com/) — без jQuery
- **Плюсы:** современный стек, breakpoints, эффекты fade/creative, template overrides
- **Минусы:** модуль, не layer-editor; анимации — на уровне слайдов, не отдельных элементов

### 3.3. Custom Carousel Pro

- **Joomla:** 5, **6**
- **Стек:** Bootstrap 5 carousel, subform в настройках модуля
- **Плюсы:** лёгкий, нативный BS5
- **Минусы:** только контент редактора на слайд, без timeline

### 3.4. OrdaSoft / Smart Slider / др.

- Smart Slider 3 — **не open source** (freemium)
- OrdaSoft — частично free, ограниченная анимация
- Для требований Greenkey (свой продукт, контроль формата) не подходят как долгосрочная база

### 3.5. Сводка по готовым Joomla-решениям

| Решение | J6 | Слои | Timeline | Ken Burns | Импорт RevSlider |
|---------|----|------|----------|-----------|------------------|
| DJ-ImageSlider | ✓ | ✗ | ✗ | ✗ | ✗ |
| Swiper module | ✓ | ✗ | ✗ | ✗ | ✗ |
| Custom Carousel Pro | ✓ | ✗ | ✗ | ✗ | ✗ |
| com_uniterevolution2 | ✗ | ✓ | ✓ | ✓ | — |

**Вывод:** для parity с Revolution на Joomla 6 **готового OSS-компонента нет**.

---

## 4. Open-source решения для редактора баннеров (вне Joomla)

| Проект | Стек | JSON | Лицензия | Встраивание в продукт |
|--------|------|------|----------|------------------------|
| [html5-studio](https://github.com/sfw/html5-studio) | React, Konva, GSAP, Vite | ✓ (файлы проекта) | **Elastic License 2.0** | ⚠️ Ограничения на hosted service; не GPLv2 |
| [MotionKit](https://github.com/RedWilly/motionkit) | GSAP, Scrawl-canvas, TS | ✓ (сериализация) | Проверить при интеграции | Библиотека, не готовый UI |
| [Banner Toolchain (bt)](https://github.com/PixelPerfectFOSS/bt) | GSAP, CLI, Node | конфиги | OSS | Dev-toolchain, не CMS |
| Bannerify (Figma) | Figma plugin | экспорт GSAP | Проприетарный | Внешний дизайн-процесс |
| Google Web Designer | Desktop | HTML5 | Проприетарный | Не для Joomla pipeline |

**Рекомендация по редактору:**
- **Не форкать html5-studio** из-за ELv2.
- Взять **идеи UX** (сцены, слои, timeline, keyframes).
- Реализовать редактор на **открытом стеке**: React/Vue SPA **или** Joomla custom element + **GSAP** + опционально **Konva** (MIT) только для canvas-превью.
- Экспорт в **собственный JSON-schema** `mediabanner/v1`.

---

## 5. Рекомендуемая технология плеера

### 5.1. Почему GSAP + DOM, а не Canvas

| Критерий | DOM + GSAP | Canvas (Konva/Fabric) |
|----------|------------|------------------------|
| SEO / индексация текста | ✓ текст в HTML | ✗ |
| Доступность (a11y) | ✓ при правильной разметке | сложнее |
| Стили из CSS (как `.tp-caption`) | ✓ переиспользовать `revbanner.css` | дублировать в рендере |
| Сложность плеера | средняя | выше |
| Видео / ссылки | нативно | обходные пути |

Revolution Slider сам использовал **DOM-слои** + GreenSock (ThemePunch Tools). Логичный преемник — **GSAP 3** (с апреля 2025 бесплатен для коммерции, включая рекламу).

### 5.2. Почему не чистый CSS3

- Ken Burns, stagger, сложные easing и синхронизация слоёв проще в GSAP
- CSS не покрывает import из старого формата без ручной переделки

### 5.3. Swiper — только как опция упрощения

Если в Фазе 0 решите **не** воспроизводить слои — Swiper для смены fullwidth-слайдов, текст статично в разметке слайда.

---

## 6. Архитектура com_mediabanner

### 6.1. Состав расширения

```
com_mediabanner/                    # Компонент (админка + API)
├── administrator/components/com_mediabanner/
│   ├── mediabanner.xml
│   ├── services/provider.php       # J6 DI
│   ├── src/
│   │   ├── Controller/             # BannersController, SlidesController, ImportController
│   │   ├── Model/                  # BannerModel, SlideModel
│   │   ├── View/                   # Html views + JsonView (API)
│   │   ├── Table/                  # Banner, Slide
│   │   └── Service/                # PlayerRenderer, ImportRevSlider, SchemaValidator
│   ├── forms/                      # XML forms
│   ├── sql/                        # install.mysql.utf8.sql
│   └── tmpl/                       # list, edit (фаза 1), editor iframe (фаза 2)
│
├── components/com_mediabanner/
│   ├── mediabanner.php             # Entry (preview, asset delivery)
│   └── src/Controller/DisplayController.php
│
├── modules/mod_mediabanner/
│   ├── mod_mediabanner.php         # Рендер выбранного баннера
│   ├── mod_mediabanner.xml
│   └── tmpl/default.php
│
├── plugins/content/mediabanner/    # Опционально: {mediabanner id=1} в статьях
│
└── media/com_mediabanner/
    ├── js/
    │   ├── player.js               # GSAP runtime
    │   └── player.css
    └── editor/                     # Фаза 2: собранный SPA (или отдельный npm-пакет)
```

### 6.2. Роли компонентов

| Часть | Назначение |
|-------|------------|
| **com_mediabanner (admin)** | CRUD баннеров и слайдов, загрузка медиа, импорт JSON/ZIP, превью |
| **com_mediabanner (site)** | Preview по URL, отдача JSON для AJAX (если нужно), скачивание экспорта |
| **mod_mediabanner** | Выбор баннера по id, параметры (lazy, mobile hide), позиция `banner` / `top` |
| **player.js** | Читает `data-mediabanner-config` или inline JSON, инициализирует GSAP timeline |
| **editor (фаза 2)** | Отдельное приложение: сохраняет JSON через admin API |

### 6.3. Модель данных (БД)

**Таблица `#__mediabanner_banners`**

| Поле | Тип | Описание |
|------|-----|----------|
| id | INT PK | |
| title | VARCHAR | Название |
| alias | VARCHAR | Уникальный ключ |
| width, height | INT | Базовый размер (960×350) |
| layout | VARCHAR | `fullwidth` \| `fixed` \| `responsive` |
| params | JSON | autoplay, delay, nav, arrows, touch, lazyload |
| published | TINYINT | |
| created, modified | DATETIME | |
| created_by, modified_by | INT | |

**Таблица `#__mediabanner_slides`**

| Поле | Тип | Описание |
|------|-----|----------|
| id | INT PK | |
| banner_id | INT FK | |
| ordering | INT | |
| title | VARCHAR | Админское имя |
| published | TINYINT | |
| schedule_from, schedule_to | DATETIME NULL | Опционально |
| **document** | JSON | Полное описание слайда (фон + слои + анимации) |
| thumb | VARCHAR | Превью для админки |

**Почему JSON в `document`, а не нормализация слоёв в SQL:**
- Как у Revolution — один blob на слайд, проще версионировать схему
- Редактор и плеер работают с одним документом
- Экспорт/импорт = один файл

**Медиа:** `images/mediabanner/{banner_alias}/` — копирование при импорте, относительные пути в JSON.

### 6.4. Формат JSON (черновик схемы `mediabanner/v1`)

```json
{
  "schema": "mediabanner/v1",
  "meta": {
    "title": "Triumf",
    "alias": "triumf",
    "width": 960,
    "height": 350,
    "layout": "fullwidth"
  },
  "settings": {
    "autoplay": true,
    "delay": 9000,
    "transition": { "type": "fade", "duration": 300 },
    "navigation": { "bullets": true, "arrows": true },
    "touch": true,
    "hideOnMobile": false
  },
  "styles": {
    "green1": { "css": "..." },
    "large_text": { "css": "..." }
  },
  "slides": [
    {
      "id": "slide-1",
      "published": true,
      "background": {
        "type": "image",
        "src": "images/mediabanner/triumf/greens.jpg",
        "fit": "cover",
        "position": "center top",
        "kenBurns": {
          "enabled": true,
          "fromScale": 1,
          "toScale": 1.2,
          "duration": 9000,
          "easing": "none"
        }
      },
      "layers": [
        {
          "id": "layer-1",
          "type": "text",
          "content": "8 (953) 336-1313",
          "styleClass": "large_text",
          "box": { "left": 611, "top": 26, "width": 330, "height": 40 },
          "in": { "preset": "slideFromRight", "duration": 300, "delay": 150, "easing": "power3.out" },
          "out": { "preset": "auto", "duration": 300, "at": 8700 }
        }
      ]
    }
  ]
}
```

Версионирование: поле `schema`; миграторы `v1 → v2` в PHP при загрузке.

### 6.5. Рендер на фронте

```html
<div class="mediabanner mediabanner--fullwidth"
     data-mediabanner
     data-mediabanner-id="1"
     style="--mb-height: 350px">
  <div class="mediabanner__viewport">
    <div class="mediabanner__slide is-active" data-slide="0">
      <div class="mediabanner__bg" data-kenburns>...</div>
      <div class="mediabanner__layer large_text" data-layer="layer-1">...</div>
    </div>
  </div>
  <nav class="mediabanner__nav">...</nav>
</div>
```

- **SSR в PHP** (`PlayerRenderer::render($bannerId)`): генерирует разметку + inline config для SEO
- **Hydration в JS**: GSAP строит master timeline по слайдам
- WebAssetManager: `media/com_mediabanner/js/player.js`, `player.css`
- Переиспользование классов из `revbanner.css` → постепенно переименовать в `mediabanner-caption--*`

### 6.6. API админки (фаза 2, для редактора)

| Метод | URL | Описание |
|-------|-----|----------|
| GET | `/administrator/index.php?option=com_mediabanner&task=banner.export&id=1` | JSON/ZIP |
| POST | `...&task=banner.import` | Загрузка JSON/ZIP |
| GET/PUT | `...&format=json&task=slide.document&id=N` | CRUD документа слайда |
| GET | `...&task=banner.preview&id=1` | Превью в iframe |

Авторизация: Joomla session + `core.manage` / `core.edit`.

### 6.7. Редактор — варианты внедрения

**Вариант A (рекомендуется): редактор внутри компонента, отдельный SPA-бандл**

- Вкладка «Визуальный редактор» в edit slide → iframe или full-page route `view=editor`
- SPA собирается отдельно (`editor/`, npm), артефакты в `media/com_mediabanner/editor/`
- Сохранение через JSON API
- Плюсы: единая точка входа, ACL Joomla
- Минусы: нужна разработка UI

**Вариант B: внешний редактор + импорт файла**

- Редактор как отдельный репозиторий `mediabanner-studio` (десктоп или localhost)
- В Joomla только import JSON/ZIP
- Плюсы: быстрее вывести плеер
- Минусы: два деплоя, хуже UX для контент-менеджера

**Вариант C: упрощённая админка без timeline (фаза 1)**

- Формы Joomla: фон, список слоёв (type, text, image, coords, preset animation)
- Без drag-and-drop — достаточно для миграции 5 слайдов triumf
- Timeline и canvas — фаза 2

**Рекомендация:** **A + C** — сначала CRUD и плеер, затем SPA-редактор.

---

## 7. Миграция с com_uniterevolution2

### 7.1. Быстрый путь (ручной)

1. В старой админке: **Export Slider ZIP** (слайдер `triumf`)
2. Распаковать `slider_export.txt`, изучить JSON
3. Вручную собрать 5 активных слайдов в новом формате (приемлемо при 5 слайдах)

### 7.2. Автоматический конвертер (рекомендуется в составе com_mediabanner)

`ImportRevSliderService`:
- Вход: ZIP экспорта Unite Slider или строки из `revslider_slides`
- Маппинг:
  - `layers[].animation` → `in.preset` (таблица соответствий `sfr` → `slideFromRight` и т.д.)
  - `layers[].style` → `styleClass` + перенос CSS из `revslider_css`
  - `params.kenburn_*` → `background.kenBurns`
  - пути `/images/uniterevolution/...` → `images/mediabanner/triumf/...`
- Выход: `mediabanner/v1` JSON + копирование файлов

### 7.3. Модуль

- Заменить `mod_unite_revolution2` → `mod_mediabanner`
- Позиция: `banner` в `templates/triumf`
- Те же назначения по меню (101, 107)

### 7.4. Стили

- `templates/triumf/css/revbanner.css` → рефакторинг в `_mediabanner.scss` с сохранением визуала `.tp-caption` → `.mb-caption--*`

---

## 8. План внедрения (фазы)

### Фаза 0 — решение для triumf40 «здесь и сейчас» (1–3 дня)

**Если допустимо упрощение баннера:**
- Установить **DJ-ImageSlider** или **Swiper**
- Пересобрать 5 слайдов (фон + текст + ссылка)
- Позиция `banner`, стили под шаблон

**Если нужен визуальный паритет с Revolution:**
- Переход сразу к Фазе 1

### Фаза 1 — MVP com_mediabanner (3–5 недель)

- [ ] Scaffold J6 component + module (MVC, services)
- [ ] Таблицы, CRUD баннеров/слайдов
- [ ] JSON schema v1, валидатор
- [ ] Player: fullwidth, image bg, Ken Burns, text/image layers, 5–10 preset in/out анимаций (GSAP)
- [ ] mod_mediabanner
- [ ] Импорт из RevSlider ZIP (базовый)
- [ ] Миграция слайдера triumf, стили из revbanner.css
- [ ] Документация для контент-менеджера

### Фаза 2 — визуальный редактор (4–8 недель)

- [ ] SPA editor (слои, drag, timeline, keyframes)
- [ ] Превью 1:1 с плеером (общий runtime)
- [ ] Экспорт/импорт JSON/ZIP
- [ ] Стили слоёв (редактор CSS-классов)

### Фаза 3 — расширения (по необходимости)

- [ ] Видео-слои
- [ ] Статические слои между слайдами
- [ ] Плагин `{mediabanner}` для статей
- [ ] Responsive breakpoints (как custom layout в RevSlider)
- [ ] a11y: pause, prefers-reduced-motion

---

## 9. Риски

| Риск | Митигация |
|------|-----------|
| Объём разработки редактора | Фаза 1 без canvas; редактор позже |
| Расхождение превью и фронта | Один JS-runtime для обоих |
| Производительность GSAP на слабых мобильных | `prefers-reduced-motion`, упрощённые анимации |
| Лицензии сторонних библиотек | GSAP (бесплатно), Konva MIT, без ELv2-кода |
| Конфликт с Bootstrap/jQuery в шаблоне | Плеер без jQuery, Web Assets J6 |

---

## 10. Итоговая рекомендация для Greenkey

1. **Для triumf40.update:** не восстанавливать `com_uniterevolution2`. Либо **DJ-ImageSlider** (упрощение), либо **com_mediabanner** (паритет).
2. **Для продукта Greenkey:** разрабатывать **com_mediabanner** в `C:\Users\info\Projects\com_mediabanner` как GPLv2+ расширение с JSON-форматом и GSAP-плеером.
3. **Редактор:** не искать готовый Joomla-плагин — **свой SPA** на открытом стеке; первый релиз — формы в админке + конвертер RevSlider.
4. **Репозиторий:** структура extension в git (не весь Joomla — текущий `.gitignore` корректен).

---

## 11. Ссылки

- Unite Slider (legacy): `C:\OSPanel\home\triumf40.prod\public\administrator\components\com_uniterevolution2`
- DJ-ImageSlider: https://extensions.joomla.org/extension/dj-imageslider/
- Swiper Slider (Joomla!LABS): https://joomlalabs.com/en/extensions/swiper-slider
- GSAP licensing: https://gsap.com/licensing/
- html5-studio (reference UX, не для fork): https://github.com/sfw/html5-studio
- MotionKit (runtime library): https://github.com/RedWilly/motionkit
- Старый баннер triumf40: https://triumf40.prod/production/car-shed/shed-triumf6
- Новый сайт (без слайдера): https://triumf40.update/production/car-shed/shed-triumf4

---

## 12. Следующий шаг

1. Утвердить: **упрощение (DJ-ImageSlider)** vs **com_mediabanner (паритет)**.
2. При выборе com_mediabanner — создать scaffold manifest + sql + пустой player в репозитории.
3. Экспортировать слайдер `triumf` со старого сайта для прототипа конвертера.
