# DESIGN — TLLD

> Целевая архитектура. Менять осознанно и синхронизировать с [`TASKS.md`](./TASKS.md) / [`MEMORY.md`](./MEMORY.md).  
> Детали языка и ops — в справочниках норм, здесь только «как устроен проект».

---

## 1. Цель

**TLLD** — набор DayZ-мода и серверного контура:

| Пакет | Назначение |
|-------|------------|
| `TLLD_MAIN` | Игровой мод: скрипты, данные, UI |
| `TLLD_SERVER` | Эксплуатация: DayZ Server Manager, шаблоны, CE/ServerFiles |
| `docs/` | Стандарты, дизайн, задачи, память агента |

Принцип: **мод не знает паролей сервера; сервер не содержит исходников фич** — только ссылается на собранный/локальный мод.

---

## 2. Контекст и границы

```
                  ┌─────────────────┐
                  │  Steam / Players │
                  └────────┬────────┘
                           │
                  ┌────────▼────────┐
                  │  DayZ Dedicated │
                  │  + BattlEye     │
                  └────────┬────────┘
           ┌───────────────┼───────────────┐
           │               │               │
    ┌──────▼──────┐ ┌──────▼──────┐ ┌──────▼──────┐
    │ TLLD_MAIN   │ │ CE / mission│ │ RCon/Web/   │
    │ (scripts)   │ │ XML         │ │ Discord     │
    └──────▲──────┘ └──────▲──────┘ └──────▲──────┘
           │               │               │
           └───────────────┼───────────────┘
                  ┌────────▼────────┐
                  │  dayz-server-   │
                  │  manager        │
                  │  (TLLD_SERVER)  │
                  └─────────────────┘
```

**В скоупе:** Enforce Script мод, конфиги `$profile:TLLD/`, подключение через manager, CE-файлы для админов.  
**Вне скоупа (пока):** отдельный античит, кастомный нативный плагин, ARM-хостинг.

---

## 3. `TLLD_MAIN` — слои

Целевой каркас (по [`dayz-modding-rules.md`](./dayz-modding-rules.md)):

```
TLLD_MAIN/
  mod.cpp
  Scripts/
    config.cpp                 # CfgPatches TLLD_Scripts + CfgMods
    3_Game/TLLD/               # константы, RPC ids, config DTO
    4_World/TLLD/              # managers, PlayerBase hooks, entities
    5_Mission/TLLD/            # MissionServer / MissionGameplay, UI
  GUI/layouts/                 # по мере UI
  Data/                        # CfgVehicles при появлении предметов
  ServerFiles/                 # types.xml и т.п. → копируются на сервер
```

### Правила размещения

| Код | Слой |
|-----|------|
| Константы, RPC, JSON config class | `3_Game` |
| Entity / PlayerBase / world managers | `4_World` |
| Mission hooks, HUD, menus | `5_Mission` |
| По умолчанию при сомнении | `3_Game` |

### Именование

- Классы / файлы: `TLLD_*`
- `CfgPatches`: `TLLD_Scripts` (и далее `TLLD_Data` при отдельном PBO)
- Логи: `Print("[TLLD] ...")`
- RPC: числовые ID или string-routes с префиксом, без пересечения vanilla `ERPCs`

### Runtime-паттерны

1. Singleton manager в `4_World`, boot из `MissionServer` / `MissionGameplay`.
2. RPC: client request → server validate → response; never trust client.
3. Persistence: `$profile:TLLD/` + `JsonFileLoader.LoadFile/SaveFile`.
4. Всегда `super` в override; cleanup на `OnMissionFinish`.

Минимальный первый инкремент (Hello): только `5_Mission` + `mod.cpp` + `config.cpp` (`requiredAddons[] = { "DZ_Data" }`).

---

## 4. `TLLD_SERVER` — ops

Целевой каркас (по [`dayz-server-manager-rules.md`](./dayz-server-manager-rules.md)):

```
TLLD_SERVER/
  README.md
  server-manager.template.json   # без паролей; копировать в server-manager.json на хосте
  hooks/                         # beforeStart / afterStart скрипты
  ServerFiles/                   # CE overlays для копирования в mission
  notes/                         # порты, instanceId (без секретов)
```

### Интеграция с MAIN

- Dev: `localMods: ["path/to/@TLLD_MAIN"]` или unpacked + filePatching на test-only.
- Prod: PBO в `addons/` + Workshop ID в `steamWsMods` **или** local signed pack.
- `beforeStart`: синк `ServerFiles` → mission / CE.
- Events: message → kickAll → restart; отдельный `backup`.

### Безопасность (дизайн)

- Секреты только на хосте в `server-manager.json` (не в git).
- `verifySignatures: 2`, BattlEye on.
- Web UI: localhost или reverse proxy + TLS.
- Своя mission template (не править vanilla под Steam validate).

---

## 5. Потоки данных

### Конфиг мода

```
$profile:TLLD/config.json
        │
        ▼
  TLLD_Config (3_Game)
        │
        ▼
  TLLD_Manager (4_World) ──RPC──► Client UI (5_Mission)
```

### Админ-действие (пример)

```
Discord/Web/RCon  →  server-manager  →  DayZ RCon / process
Player UI action  →  ScriptRPC       →  MissionServer validate → world change → RPC reply
```

---

## 6. Нефункциональные требования

| Тема | Норма |
|------|--------|
| Совместимость | Не ломать цепочку `modded` (`super`); уникальные имена |
| Производительность | Без тяжёлого `OnUpdate`; batch / cache / registry |
| Наблюдаемость | Префикс логов `[TLLD]`; серверные RPT/Script в `profiles/` |
| Безопасность | Server authority; секреты вне репо |
| Тест | Dedicated, не только listen server |

---

## 7. Эволюция

1. **Skeleton** — Hello Mission + empty SERVER template.  
2. **Core** — Manager + config JSON + один RPC roundtrip.  
3. **Content** — фичи в `4_World` / UI.  
4. **Ops mature** — hooks, CRON, backups, signed release.

Любое изменение границ MAIN/SERVER или префикса — запись в [`MEMORY.md`](./MEMORY.md) и правка этого файла до массового рефакторинга.

---

## 8. Ссылки

- Задачи: [`TASKS.md`](./TASKS.md)
- Память: [`MEMORY.md`](./MEMORY.md)
- Enforce Script: [`dayz-modding-rules.md`](./dayz-modding-rules.md)
- Server Manager: [`dayz-server-manager-rules.md`](./dayz-server-manager-rules.md)
