# MEMORY — TLLD

> Долговременный контекст проекта для людей и агентов.  
> Сюда — решения, факты, ловушки. Не дублировать полные гайды: ссылаться на них.  
> Обновлять после важных задач из [`TASKS.md`](./TASKS.md).

---

## Snapshot

| Поле | Значение |
|------|----------|
| Репозиторий | `sSamurai58/DayZ_Mods` |
| Проект | TLLD (мод + серверный контур) |
| Префикс (черновик) | `TLLD_` |
| Ветка работ | `cursor/add-tlld-folders-49d9` → PR в `main` |
| Владелец | SamurAi |

---

## Layout

```
DayZ_Mods/
  TLLD_MAIN/      # исходники мода (Enforce Script, assets)
  TLLD_SERVER/    # ops: server-manager, шаблоны, ServerFiles
  docs/           # стандарты, дизайн, задачи, память
  README.md
```

- Скрипты и `modded class` → правила в [`dayz-modding-rules.md`](./dayz-modding-rules.md).
- Установка/моды/events/hooks сервера → [`dayz-server-manager-rules.md`](./dayz-server-manager-rules.md).
- Целевая архитектура → [`DESIGN.md`](./DESIGN.md).

---

## Решения (ADR-lite)

| Дата (Europe/Moscow) | Решение | Почему |
|----------------------|---------|--------|
| 2026-12-10 | Разделить `TLLD_MAIN` и `TLLD_SERVER` | Мод и ops не смешивать; разные циклы релиза |
| 2026-12-10 | Нормы моддинга взять из StarDZ wiki | Проверенный reverse-eng. стандарт Enforce Script |
| 2026-12-10 | Ops-нормы взять из mr-guard dayz-server-manager | Единый `server-manager.json`, events/hooks |
| 2026-12-10 | Пустые Events/mpmissions откатили | Пользователь попросил убрать; фокус на TLLD |
| 2026-12-10 | Живые `TASKS` / `MEMORY` / `DESIGN` в `docs/` | Единая точка контекста для агентов |

---

## Внешние источники

| Источник | Роль |
|----------|------|
| [StarDZ DayZ Modding Wiki](https://github.com/StarDZ-Team/DayZ-Modding-Wiki) | Язык, слои, GUI, RPC, паттерны |
| [mr-guard/dayz-server-manager](https://github.com/mr-guard/dayz-server-manager) | Установка сервера, Workshop, CRON, Web UI |
| Bohemia DayZ wiki / vanilla scripts | Истина по API при конфликте с гайдами |

---

## Ловушки (зафиксировано заранее)

1. Нижний script-слой не видит верхний (`PlayerBase` не из `3_Game`).
2. Всегда `super` в `modded` override — иначе ломается цепочка модов.
3. `GetGame().GetPlayer()` на dedicated = `null`.
4. Never trust client RPC; permissions только на сервере.
5. SteamCMD `validate` откатывает правки default mission → своя `template`.
6. Mobile SteamGuard не кэшируется SteamCMD.
7. Web UI менеджера — HTTP basic auth; в интернет только через TLS reverse proxy.
8. Секреты и `.biprivatekey` не в git.

---

## Открытые вопросы

- [ ] Финальный display name мода / Workshop title.
- [ ] Карта миссии по умолчанию (Chernarus / другая).
- [ ] Нужен ли сразу split client/server PBO или один `type=mod`.
- [ ] Discord bot / Web UI в первом проде или позже.

---

## Журнал (кратко)

| Когда (MSK) | Что |
|-------------|-----|
| 2026-12-08 | Старт репо; попытка Events-папок → откат по запросу |
| 2026-12-10 | Добавлены `TLLD_*`, docs со стандартами wiki + server-manager |
| 2026-12-10 | Созданы `TASKS.md`, `MEMORY.md`, `DESIGN.md` |
