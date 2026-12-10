# MEMORY.md — история действий и памяти проекта

> Сюда пишем **всю** историю: что сделали, что изменили, что решили, что запомнили,  
> что отменили, что пробовали и почему не пошло.  
> Новые записи — **сверху** в журнале.  
> Связано с: [`TASKS.md`](./TASKS.md) · [`DESIGN.md`](./DESIGN.md)

---

## Как вести

| Тип записи | Когда |
|------------|--------|
| `ACTION` | Сделали работу в репо / на сервере |
| `CHANGE` | Изменили существующее поведение/файл/структуру |
| `DECISION` | Приняли решение (даже временное) |
| `REMEMBER` | Важно не забыть (ловушка, факт, договорённость) |
| `CANCEL` | Отменили задачу, фичу, подход |
| `NOTE` | Прочий контекст, ссылки, уточнения пользователя |

Формат журнала: дата-время **Europe/Moscow**, тип, кратко, детали.

---

## Текущий снимок (быстрый контекст)

| Поле | Значение |
|------|----------|
| Репозиторий | `sSamurai58/DayZ_Mods` |
| Проект | TLLD |
| Ветка | `cursor/add-tlld-folders-49d9` |
| PR | https://github.com/sSamurai58/DayZ_Mods/pull/2 → base `main` |
| Структура | `TLLD_MAIN/` · `TLLD_SERVER/` · `docs/` · `README.md` |
| Стандарты | `docs/dayz-modding-rules.md`, `docs/dayz-server-manager-rules.md` |
| Владелец | SamurAi |

---

## Журнал (полные записи)

### 2026-12-10 11:48 (MSK) — ACTION / CHANGE
Переписаны `TASKS.md`, `MEMORY.md`, `DESIGN.md` под регламент пользователя:
- TASKS = все задачи + % + история статусов
- MEMORY = полная история действий/решений/отмен
- DESIGN = полный дизайн-образец (отступы, сетка, цвета, шрифты, компоненты, motion) — SAMPLE для ручной правки

### 2026-12-10 11:45 (MSK) — NOTE
Пользователь уточнил формат трёх файлов (задачи/история/дизайн-образец).

### 2026-12-10 11:44 (MSK) — ACTION
Созданы первичные `docs/TASKS.md`, `docs/MEMORY.md`, `docs/DESIGN.md`. Коммит `e1bb293`. PR #2 обновлён.

### 2026-12-10 11:43 (MSK) — DECISION
Пользователь уточнил назначение трёх файлов (задачи/память/дизайн). Предыдущие короткие версии считать черновиком → заменить полным форматом.

### 2026-12-10 11:39 (MSK) — ACTION
Проанализирован [mr-guard/dayz-server-manager](https://github.com/mr-guard/dayz-server-manager) (README + `src/config/config.ts`, events, hooks).  
Добавлен `docs/dayz-server-manager-rules.md`. Перекрёстные ссылки в `dayz-modding-rules.md`. Коммит `ee90d24`.

### 2026-12-10 11:37 (MSK) — ACTION
Проанализирован [StarDZ-Team/DayZ-Modding-Wiki](https://github.com/StarDZ-Team/DayZ-Modding-Wiki) (EN source of truth, ~92 главы).  
Добавлен `docs/dayz-modding-rules.md` (~730 строк норм Enforce Script / слоёв / RPC / памяти). Коммит `318e835`.

### 2026-12-10 11:35 (MSK) — NOTE
Пользователь дал ссылку на DayZ Modding Wiki: разобрать и записать правила в `docs` MD — **выполнено** (`dayz-modding-rules.md`).

### 2026-12-10 11:33 (MSK) — ACTION
По запросу «В ветке создай папку docs» создана `docs/` с `.gitkeep` (позже заменён реальными MD). Коммит `121662f`.

### 2026-12-10 11:32 (MSK) — ACTION / DECISION
По запросу «В основной ветке создай 2 папки, TLLD_SERVER и TLLD_MAIN»:
- ветка `cursor/add-tlld-folders-49d9` от `main`
- папки с `.gitkeep`
- PR #2 в `main` (не прямой push в main без апрува merge)

**DECISION:** `TLLD_MAIN` = мод; `TLLD_SERVER` = серверный/ops контур.

### 2026-12-10 11:31 (MSK) — NOTE
Пользователь спросил про закрытие PR #1 после отката — merge/close не выполнялись без явного «да». PR #1 оставался с пустым net-diff.

### 2026-12-10 11:30 (MSK) — CANCEL / CHANGE
Пользователь: «Убери все изменения».
- Удалены `mpmissions/**/Events` и `.gitkeep`
- Коммит `56c4eab` на ветке `cursor/add-events-folders-49d9`
- PR #1 обновлён: net-diff vs `main` пустой

**CANCEL:** подход с пустыми `Events` под CE для Chernarus/Livonia/Sakhal — снят с повестки.

### 2026-12-08 14:38 (MSK) — ACTION (отменено позже)
Созданы папки Events для трёх официальных миссий + PR #1.  
Коммит `e8ab166`. Источник идеи — CE custom events через `cfgeconomycore.xml`.

### 2026-12-08 14:36 (MSK) — NOTE
Первый запрос в агенте: «Создай папки Events». Репозиторий тогда содержал только `README.md` (Initial commit `012b936`).

---

## Решения (сводка)

| ID | Когда (MSK) | Решение | Статус |
|----|-------------|---------|--------|
| D-01 | 2026-12-10 | Разделение `TLLD_MAIN` / `TLLD_SERVER` | active |
| D-02 | 2026-12-10 | Нормы скриптов ← StarDZ wiki | active |
| D-03 | 2026-12-10 | Нормы сервера ← mr-guard manager | active |
| D-04 | 2026-12-10 | Префикс классов (черновик) `TLLD_` | draft → править в DESIGN |
| D-05 | 2026-12-10 | Работа через feature-branch + PR, не silent merge в main | active |
| D-06 | 2026-12-10 | Events/mpmissions scaffolding — отменён | cancelled |
| D-07 | 2026-12-10 | Три файла TASKS/MEMORY/DESIGN — полный регламент ведения | active |

Детали визуала/UX/токенов — только в [`DESIGN.md`](./DESIGN.md) (пользователь отредактирует под себя).

---

## Запомнили (REMEMBER)

1. **Слои Enforce:** нижний не ссылается на верхний; default → `3_Game`.
2. **`super` обязателен** в `modded` override.
3. **`GetGame().GetPlayer()`** на dedicated = `null`.
4. **RPC:** never trust client; permissions только server-side.
5. **SteamCMD validate** откатывает vanilla mission → своя `template`.
6. **Mobile SteamGuard** не кэшируется SteamCMD.
7. **Web UI менеджера** — HTTP basic; наружу только через TLS proxy.
8. **Секреты / `.biprivatekey`** не коммитить.
9. **Execution Location** server-manager = CWD с `server-manager.json`, не обязательно путь к exe.
10. Пользователь правит DESIGN сам после заполненного образца.
11. Merge / закрытие PR / деплой — только после явного «да» пользователя.

---

## Отмены и откаты

| Что | Почему | Итог |
|-----|--------|------|
| `mpmissions/*/Events` | Явный запрос убрать все изменения | Удалено; PR #1 пустой |
| Идея держать пустые Events «на будущее» | Не подтверждена пользователем после отката | Не возвращать без нового запроса |

---

## Внешние якоря

| URL | Зачем в памяти |
|-----|----------------|
| https://github.com/StarDZ-Team/DayZ-Modding-Wiki | Источник modding-rules |
| https://stardz-team.github.io/DayZ-Modding-Wiki/ | Онлайн-вики |
| https://github.com/mr-guard/dayz-server-manager | Источник server-manager-rules |
| https://github.com/sSamurai58/DayZ_Mods/pull/2 | Текущий рабочий PR |
| https://github.com/sSamurai58/DayZ_Mods/pull/1 | Откатанный Events PR |

---

## Открытые вопросы (пока без решения)

- Финальное имя продукта / Workshop title / tagline.
- Карта по умолчанию (Chernarus / иное).
- Один PBO `type=mod` vs split client/server.
- Нужны ли Discord/Web UI в первом проде.
- Финальная палитра и шрифты — пользователь правит в DESIGN.

---

## Шаблон новой записи (копировать)

```md
### YYYY-MM-DD HH:MM (MSK) — TYPE
Краткий заголовок.
Детали: что / где / зачем / следствие для TASKS или DESIGN.
```
