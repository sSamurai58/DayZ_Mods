# TASKS — TLLD

> Живой бэклог. Статусы: `todo` · `doing` · `done` · `blocked`.  
> После закрытия задачи — короткая запись в [`MEMORY.md`](./MEMORY.md).  
> Стандарты: [`dayz-modding-rules.md`](./dayz-modding-rules.md), [`dayz-server-manager-rules.md`](./dayz-server-manager-rules.md).  
> Архитектура: [`DESIGN.md`](./DESIGN.md).

---

## Now

| ID | Статус | Задача | Где |
|----|--------|--------|-----|
| T-001 | done | Создать каркас репо: `TLLD_MAIN`, `TLLD_SERVER`, `docs/` | root |
| T-002 | done | Свод правил моддинга из StarDZ wiki | `docs/dayz-modding-rules.md` |
| T-003 | done | Свод ops-правил из dayz-server-manager | `docs/dayz-server-manager-rules.md` |
| T-004 | done | Завести `TASKS.md` / `MEMORY.md` / `DESIGN.md` | `docs/` |

---

## Next

| ID | Статус | Задача | Где |
|----|--------|--------|-----|
| T-010 | todo | Скелет мода `TLLD_MAIN` (mod.cpp + config.cpp + 5_Mission Hello) | `TLLD_MAIN/` |
| T-011 | todo | Префикс классов/`CfgPatches`/`Print`: согласовать `TLLD_` | `DESIGN.md` + код |
| T-012 | todo | Шаблон `server-manager.json` без секретов для `TLLD_SERVER` | `TLLD_SERVER/` |
| T-013 | todo | Подключить `TLLD_MAIN` как `localMods` в шаблоне сервера | `TLLD_SERVER/` |
| T-014 | todo | README репозитория: назначение MAIN/SERVER/docs | `README.md` |

---

## Later

| ID | Статус | Задача | Заметки |
|----|--------|--------|---------|
| T-020 | todo | Слои `3_Game` / `4_World` в MAIN | по мере фич |
| T-021 | todo | RPC router + permissions на сервере | см. modding-rules §7 |
| T-022 | todo | `$profile:TLLD/` JSON config load/save | LoadFile/SaveFile |
| T-023 | todo | Hooks `beforeStart` для CE/ServerFiles | server-manager-rules §8 |
| T-024 | todo | Events: restart + message + backup | CRON |
| T-025 | todo | Подпись PBO / `.bikey` (private key вне git) | release |
| T-026 | todo | Своя mission (не править vanilla `dayzOffline.*`) | validate SteamCMD |

---

## Blocked

| ID | Статус | Задача | Блокер |
|----|--------|--------|--------|
| — | — | — | — |

---

## Done (архив кратко)

- T-001…T-003 — каркас и справочники норм (ветка `cursor/add-tlld-folders-49d9`, PR #2).

---

## Правила ведения

1. Одна активная `doing` на человека/агента, если нет явного параллелизма.
2. Новые задачи — с ID `T-xxx`, без дублей смысла.
3. Секреты, пароли, Steam Guard, `.biprivatekey` в задачи не писать.
4. Крупный сдвиг дизайна → сначала правка [`DESIGN.md`](./DESIGN.md), потом код.
