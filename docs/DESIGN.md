# DESIGN.md — дизайн-система и решения TLLD (ОБРАЗЕЦ)

> **Это заполненный образец.** Все значения ниже — черновые примеры, чтобы был виден полный каркас.  
> Замените токены, имена, размеры и копирайт на свои. Пока правите — оставляйте пометку `SAMPLE` у спорных блоков.  
> Технические нормы скриптов/сервера: [`dayz-modding-rules.md`](./dayz-modding-rules.md), [`dayz-server-manager-rules.md`](./dayz-server-manager-rules.md).  
> История правок дизайна → [`MEMORY.md`](./MEMORY.md). Задачи → [`TASKS.md`](./TASKS.md).

**Статус документа:** `SAMPLE / DRAFT`  
**Версия:** 0.1.0-sample  
**Обновлено:** 2026-12-10 (Europe/Moscow)

---

## 0. Как пользоваться этим файлом

1. Пройтись сверху вниз и заменить все поля с пометкой `(sample)`.
2. Неудачные sample-решения помечать `REJECTED` и писать замену рядом.
3. Любое принятое визуальное решение фиксировать здесь **до** реализации в `.layout` / текстурах.
4. Код и XML ссылаются на имена токенов из §3–§5, а не на «магические» числа вразнобой.

---

## 1. Продукт и бренд

| Поле | Значение (sample) | Ваше значение |
|------|-------------------|---------------|
| Код проекта | `TLLD` | |
| Полное имя | `TLLD Framework` (sample) | |
| Короткое имя / лаунчер | `TLLD` | |
| Tagline | `Survive with clarity.` (sample) | |
| Автор / студия | `SamurAi` | |
| Тон голоса | спокойный, техничный, без сленга (sample) | |
| Язык UI по умолчанию | `ru` + `en` fallback (sample) | |
| Префикс классов | `TLLD_` | |
| Префикс логов | `[TLLD]` | |
| Workshop preview style | тёмный ключ-арт, один герой-объект (sample) | |

### 1.1 Бренд-тест (landing / меню мода)

- Имя продукта — hero-level сигнал, не только текст в углу.
- Первый экран: бренд + 1 заголовок + 1 фраза + 1 группа CTA + 1 доминантный визуал.
- Без карточек в hero, без плавающих badges поверх арта.

---

## 2. Платформы и поверхности

| Поверхность | Есть? | Примечание (sample) |
|-------------|:-----:|---------------------|
| In-game HUD | да | минимальный оверлей |
| In-game menu / panel | да | `UIScriptedMenu` |
| DayZ launcher mod.cpp | да | name / overview / logo |
| Workshop page | позже | скрины + описание |
| Discord embeds (server-manager) | опционально | не брендировать жёстко |
| Web UI server-manager | чужой UI | не кастомизировать без форка |
| Документация `docs/` | да | markdown, нейтральная вёрстка |

---

## 3. Цвета (sample tokens)

> Sample-палитра: холодный «ночной металл», не purple-AI и не cream-terracotta.  
> Замените HEX под свой бренд.

### 3.1 Core

| Token | HEX (sample) | Роль |
|-------|--------------|------|
| `--color-bg-deep` | `#0B0F14` | фон мира UI / панелей |
| `--color-bg-panel` | `#121A22` | панели, sheets |
| `--color-bg-elevated` | `#1A2430` | поднятые блоки, inputs |
| `--color-bg-muted` | `#243040` | secondary surfaces |
| `--color-border-subtle` | `#2E3C4C` | волосяные границы |
| `--color-border-strong` | `#4A6078` | фокус / активные рамки |
| `--color-text-primary` | `#E7EEF5` | основной текст |
| `--color-text-secondary` | `#A7B6C5` | подписи, мета |
| `--color-text-disabled` | `#6B7B8C` | disabled |
| `--color-accent` | `#3D9B8F` | CTA, ключевые акценты (teal) |
| `--color-accent-hover` | `#4FB3A6` | hover accent |
| `--color-accent-pressed` | `#2F7F75` | pressed |
| `--color-danger` | `#C75B5B` | ошибки, урон, kick |
| `--color-warning` | `#C9A227` | предупреждения |
| `--color-success` | `#5FAF6A` | успех, online |
| `--color-info` | `#5B8FC7` | info / tips |
| `--color-overlay` | `#0B0F14CC` | 80% dimmer |

### 3.2 Семантика игровых статусов (sample)

| Статус | Цвет | Token |
|--------|------|-------|
| Online / OK | `#5FAF6A` | `--color-success` |
| Degraded | `#C9A227` | `--color-warning` |
| Critical / Ban | `#C75B5B` | `--color-danger` |
| Admin / privileged | `#C9A227` | `--color-warning` |
| Neutral meta | `#A7B6C5` | `--color-text-secondary` |

### 3.3 Правила цвета

1. Не больше **одного** акцента на экран (кроме статуса danger/warn).
2. Текст на accent: только `#0B0F14` или `#E7EEF5` с проверкой контраста ≥ 4.5:1.
3. Не использовать glow / неон / фиолетовые градиенты по умолчанию.
4. Карты/HUD: полупрозрачность через `--color-overlay`, не «мыльный» белый.

---

## 4. Типографика (sample)

> DayZ UI часто упирается в доступные bitmap/TT шрифты движка. Ниже — **целевой** стек;  
> если движок не даёт кастом — указать fallback.

| Роль | Family (sample) | Fallback | Weight | Size (px sample) | Line-height | Letter-spacing |
|------|-----------------|----------|--------|------------------|-------------|----------------|
| Display / Brand | `Rajdhani` | `RobotoCondensed`, system sans | 700 | 42 | 1.1 | 0.02em |
| H1 Panel title | `Rajdhani` | same | 600 | 28 | 1.2 | 0.01em |
| H2 Section | `Rajdhani` | same | 600 | 22 | 1.25 | 0 |
| Body | `Source Sans 3` | `Roboto`, system sans | 400 | 16 | 1.45 | 0 |
| Body small / meta | `Source Sans 3` | same | 400 | 13 | 1.4 | 0.01em |
| Mono / IDs / coords | `IBM Plex Mono` | `Consolas` | 400 | 13 | 1.35 | 0 |
| Button label | `Rajdhani` | same | 600 | 15 | 1 | 0.04em |
| HUD ticker | `IBM Plex Mono` | Consolas | 500 | 14 | 1.2 | 0.02em |

### 4.1 Правила текста

1. Один display-шрифт + один body + один mono — не больше.
2. Заголовки — sentence case или Title Case (выбрать одно; sample: **Title Case**).
3. В UI не кричать CAPS LOCK целыми абзацами; caps только для коротких labels кнопок (sample: `ACCEPT`).
4. Числа и Steam ID — mono.
5. Переносы: русские строки в панелях ≤ ~42–48 символов комфортной ширины колонки.

---

## 5. Сетка, отступы, радиусы (sample)

### 5.1 Spacing scale

| Token | px | Использование |
|-------|---:|---------------|
| `--space-0` | 0 | |
| `--space-1` | 4 | плотные иконки |
| `--space-2` | 8 | внутри кнопок / чипов |
| `--space-3` | 12 | между label и field |
| `--space-4` | 16 | базовый внутренний padding панели |
| `--space-5` | 24 | между секциями |
| `--space-6` | 32 | внешние поля экрана |
| `--space-7` | 48 | крупные разделители |
| `--space-8` | 64 | редкие hero-отступы |

### 5.2 Layout grid (sample)

| Параметр | Значение |
|----------|----------|
| Референс разрешения UI | 1920×1080 (layout coords DayZ) |
| Safe margin | 48 px от краёв (`--space-8` не обязателен, sample: 48) |
| Колонки панели | 12 logical columns |
| Gutter | 16 px |
| Max panel width | 720 px (меню) / 420 px (side sheet) |
| HUD anchor | top-left + top-right; низ экрана — только критичные alerts |

### 5.3 Radius / stroke

| Token | px | Где |
|-------|---:|-----|
| `--radius-none` | 0 | таблицы, списки «инвентарь-like» |
| `--radius-sm` | 2 | inputs |
| `--radius-md` | 4 | кнопки, панели (sample: почти остро) |
| `--radius-lg` | 8 | модалки |
| `--stroke-hairline` | 1 | default border |
| `--stroke-focus` | 2 | focus ring accent |

**Правило sample:** без «пузырьковых» `rounded-full` pills; чипы — `radius-sm` + border.

---

## 6. Иконография и изображения (sample)

| Параметр | Решение (sample) |
|----------|------------------|
| Стиль иконок | outline 1.5px, corner joins miter |
| Размеры | 16 / 20 / 24 / 32 |
| Цвет иконок | inherit text / accent on active |
| Imageset path | `TLLD_MAIN/GUI/imagesets/tlld_icons.imageset` |
| Текстуры UI | `.edds`, atlas, без «шумного» градиента |
| Hero / Workshop art | полный bleed, один фокусный объект, без стикеров поверх |
| Фото/скрин | реальный геймплей или 3D продукта; не абстрактный purple void |

---

## 7. Компоненты UI (sample)

### 7.1 Button

| Variant | BG | Text | Border | Padding |
|---------|----|------|--------|---------|
| Primary | `--color-accent` | `#0B0F14` | none | 12×16 |
| Secondary | transparent | `--color-text-primary` | `--color-border-strong` | 12×16 |
| Danger | `--color-danger` | `#E7EEF5` | none | 12×16 |
| Ghost | transparent | `--color-text-secondary` | none | 8×12 |
| Disabled | `--color-bg-muted` | `--color-text-disabled` | subtle | same |

Состояния: default → hover (+hover token) → pressed → disabled → focus (2px accent ring).

### 7.2 Input / field

- BG `--color-bg-elevated`, border `--color-border-subtle`, focus `--color-accent`.
- Label сверху, `--space-3` до поля.
- Error text: `--color-danger`, 13px.

### 7.3 Panel / modal

- BG `--color-bg-panel`, border hairline, radius `--radius-lg`.
- Заголовок H1 + secondary subtitle.
- Footer: secondary слева / primary справа (sample RTL-исключение для RU не делать).
- Закрытие: крестик 24 + hotkey hint `Esc`.

### 7.4 List / table row

- Высота строки 36–40 px.
- Zebra: не нужна; hover = `--color-bg-elevated`.
- Выделение: left accent bar 3px.

### 7.5 HUD chip / alert

- Не карточка-«плашка на герое».
- Компактный блок: mono text + status color bar.
- Max 3 одновременных HUD alerts.

### 7.6 Cards

**По умолчанию — без cards.**  
Card разрешён только как контейнер взаимодействия (торговый слот, выбор пресета). Если border/shadow/radius можно убрать без потери смысла — убрать.

---

## 8. Экраны и композиции (sample wire)

### 8.1 Main menu panel (`TLLD_StatusMenu`)

```
+--------------------------------------------------+
| TLLD                         [x]                 |
| Survive with clarity.                            |
|--------------------------------------------------|
| Section: Overview                                |
|  meta line                                       |
|                                                  |
|  [ Primary CTA ]   [ Secondary ]                 |
|--------------------------------------------------|
| footer status · v0.1.0                           |
+--------------------------------------------------+
```

Отступы: padding панели `--space-5`; gap секций `--space-5`.

### 8.2 HUD (sample)

- Top-left: бренд-маркер 20px + короткий status.
- Top-right: только критичные индикаторы (server restart timer и т.п.).
- Center: пусто (не перекрывать прицел).
- Bottom: не занимать без нужды.

### 8.3 Notification toast

- 5s default; цвет по severity.
- Текст ≤ 2 строки; без иконок-эмодзи.

---

## 9. Motion (sample)

| Motion | Duration | Easing | Где |
|--------|----------|--------|-----|
| Panel open | 180ms | ease-out | opacity + translateY(8→0) |
| Panel close | 120ms | ease-in | opacity |
| Hover button | 80ms | linear | color/bg |
| Toast in | 160ms | ease-out | |
| Toast out | 200ms | ease-in | |
| HUD pulse danger | 900ms loop | soft | только critical |

Правила: 2–3 осмысленных motion на продукт; без бесконечного glow-шума.

> Enforce/DayZ UI анимации ограничены — фиксируем intent; реализация может быть упрощена.

---

## 10. Звук и тактильность (sample)

| Событие | Звук (sample) | Громкость |
|---------|---------------|-----------|
| Open panel | soft tick UI | low |
| Confirm | short confirm | med |
| Error | dull warn | med |
| Danger alert | sharper alert | med-high |

Пути sample: `TLLD_MAIN/Sounds/ui_*.ogg`. Без голоса диктора в v1.

---

## 11. Контент и микрокопирайт (sample)

| Ключ | RU (sample) | EN (sample) |
|------|-------------|-------------|
| `STR_TLLD_MENU_TITLE` | TLLD | TLLD |
| `STR_TLLD_MENU_SUB` | Спокойный контроль сервера | Calm server control |
| `STR_TLLD_BTN_ACCEPT` | Принять | Accept |
| `STR_TLLD_BTN_CANCEL` | Отмена | Cancel |
| `STR_TLLD_ERR_GENERIC` | Не удалось выполнить действие | Action failed |
| `STR_TLLD_OK_SAVED` | Сохранено | Saved |

Правила: без мемов; короткие глаголы; ошибки — что случилось + что делать, если место есть.

Файл: `stringtable.csv` в Scripts/PBO root (по нормам packing).

---

## 12. Layout / Widget naming (sample)

| Widget name | Тип | Назначение |
|-------------|-----|------------|
| `RootPanel` | FrameWidget | корень |
| `TitleText` | TextWidget | заголовок |
| `SubtitleText` | TextWidget | подзаголовок |
| `PrimaryButton` | ButtonWidget | CTA |
| `SecondaryButton` | ButtonWidget | отмена/вторичное |
| `CloseButton` | ButtonWidget | закрыть |
| `StatusText` | TextWidget | футер-статус |
| `ContentList` | Scroll/Wrap | списки |

Имена в `.layout` **обязаны** совпадать с `FindAnyWidget("...")`.

Путь sample: `TLLD_MAIN/GUI/layouts/tlld_status_menu.layout`.

---

## 13. Свет / атмосфера / карта (sample)

| Параметр | Решение |
|----------|---------|
| UI lighting | плоский UI, без drop-shadow стеков |
| In-world markers | холодный teal accent, читаемость ночью |
| Map pin color | `--color-accent` |
| Fog/overlay photos | darken 40% + vignette лёгкий (Workshop only) |

---

## 14. Доступность и читаемость (sample)

1. Контраст текста ≥ 4.5:1 к фону панели.
2. Кликовые зоны ≥ 32×32 px.
3. Не опираться только на цвет статуса — дублировать текстом/иконкой.
4. Цветовая слепота: danger не единственный красный квадрат без label.
5. HUD не перекрывает vanilla vital indicators.

---

## 15. Анти-паттерны (запрещено без отдельного решения)

- Purple-on-white / indigo glow «AI default».
- Warm cream + terracotta + serif newspaper.
- Pill clusters, stat strips в hero.
- Карточки ради карточек.
- Эмодзи в HUD/меню.
- Многослойные тени.
- Inset hero / коллаж из 4 скринов в первом вьюпорте промо.

---

## 16. Архитектурные дизайн-решения (не визуал)

| Тема | Решение (sample → подтвердить) |
|------|--------------------------------|
| Пакеты | `TLLD_MAIN` мод + `TLLD_SERVER` ops |
| Script layers | 3_Game / 4_World / 5_Mission |
| UI layer | только `5_Mission` + GUI PBO |
| Config UX | JSON в `$profile:TLLD/`, без GUI-редактора в v1 |
| Admin UX | сначала in-game panel; Discord/Web — через server-manager as-is |
| Logo files | `logo.edds` / png для mod.cpp (пути прописать при появлении ассетов) |

---

## 17. Ассеты — чеклист имён (sample)

```
TLLD_MAIN/
  GUI/
    layouts/tlld_status_menu.layout
    imagesets/tlld_icons.imageset
    imagesets/tlld_icons.edds
    looknfeel/tlld.styles          # если понадобится
  Data/Textures/ui/
    tlld_logo_co.paa
  Sounds/
    ui_open.ogg
    ui_confirm.ogg
    ui_error.ogg
```

---

## 18. Решения DESIGN — журнал

| Дата (MSK) | Решение | Статус |
|------------|---------|--------|
| 2026-12-10 | Создан полный SAMPLE каркас DESIGN | draft |
| — | Пользователь подставит свои цвета/шрифты/копирайт | pending |

---

## 19. Поля, которые нужно заполнить вам в первую очередь

- [ ] Имя продукта и tagline  
- [ ] Палитра §3 (все HEX)  
- [ ] Шрифты §4 (реальные доступные в DayZ/пакете)  
- [ ] Радиусы: острые vs мягкие  
- [ ] Нужен ли HUD в v1  
- [ ] Тон RU-копирайта  
- [ ] Логотип / ключ-арт  

После правок напишите в [`MEMORY.md`](./MEMORY.md) запись `DECISION` и при необходимости создайте задачи в [`TASKS.md`](./TASKS.md) на внедрение в layout/assets.
