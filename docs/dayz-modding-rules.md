# Правила и нормы разработки DayZ-модов

> Рабочий справочник для разработки модов в этом репозитории.
> Источник: [StarDZ-Team/DayZ-Modding-Wiki](https://github.com/StarDZ-Team/DayZ-Modding-Wiki)
> (английский `en/` — source of truth; контент reverse-engineered из 10+ профессиональных модов,
> 2800+ vanilla-скриптов и 15 официальных семплов Bohemia).
>
> Код и идентификаторы **не переводятся**. Термины движка остаются на английском.
>
> Ops / серверный контур (установка, моды, events, hooks, Web UI):  
> [`dayz-server-manager-rules.md`](./dayz-server-manager-rules.md)
> ([mr-guard/dayz-server-manager](https://github.com/mr-guard/dayz-server-manager)).

---

## 1. Жёсткие архитектурные правила

### 1.1 Пять слоёв скриптов

```
Scripts/
  1_Core/      → engineScriptModule   (редко)
  2_GameLib/   → gameLibScriptModule  (почти никогда)
  3_Game/      → gameScriptModule     (по умолчанию)
  4_World/     → worldScriptModule    (сущности, мир)
  5_Mission/   → missionScriptModule  (UI, миссия)
```

**Критическое правило:** нижний слой **не может** ссылаться на типы верхнего слоя.
Нарушение → `SCRIPT (E): Undefined type '...'` на этапе компиляции.

| Вопрос | Слой |
|--------|------|
| Расширяет `EntityAI` / `ItemBase` / `PlayerBase` / `Building`? | `4_World` |
| UI / HUD / `MissionServer` / `MissionGameplay`? | `5_Mission` |
| Конфиг, enum, RPC ID, DTO без сущностей? | `3_Game` |
| Утилита без игровых типов? | `1_Core` |
| Неясно? | **`3_Game`** |

**Load order** задаёт только `requiredAddons[]` в `CfgPatches`. Не `-mod=` порядок, не имена папок.

### 1.2 Минимальный мод = 3 файла

```
HelloMod/
  mod.cpp
  Scripts/
    config.cpp
    5_Mission/HelloMod/HelloMission.c
```

```cpp
// Scripts/config.cpp
class CfgPatches
{
    class HelloMod_Scripts
    {
        units[] = {};
        weapons[] = {};
        requiredVersion = 0.1;
        requiredAddons[] = { "DZ_Data" };
    };
};

class CfgMods
{
    class HelloMod
    {
        dir = "HelloMod";
        name = "Hello Mod";
        author = "YourName";
        type = "mod";
        dependencies[] = { "Mission" };

        class defs
        {
            class missionScriptModule
            {
                value = "";
                files[] = { "HelloMod/Scripts/5_Mission" };
            };
        };
    };
};
```

```c
// 5_Mission/HelloMod/HelloMission.c
modded class MissionServer
{
    override void OnInit()
    {
        super.OnInit();
        Print("[HelloMod] Mission started! Server is running.");
    }
};

modded class MissionGameplay
{
    override void OnInit()
    {
        super.OnInit();
        Print("[HelloMod] Mission started! Client is running.");
    }
};
```

### 1.3 Каноническая структура проекта

```
MyMod/
  mod.cpp
  Scripts/
    config.cpp
    Inputs.xml
    3_Game/MyMod/          # конфиги, RPC, константы
    4_World/MyMod/         # сущности, менеджеры, actions
      Entities/
      Managers/
      Actions/
    5_Mission/MyMod/       # Mission hooks + GUI scripts
      GUI/
  GUI/
    layouts/
    imagesets/
    looknfeel/
  Data/
    config.cpp             # CfgVehicles / CfgWeapons
    Models/
    Textures/
    Materials/
  Sounds/                  # только .ogg
  ServerFiles/             # types.xml и т.п. для админов
  Keys/                    # .bikey
```

После упаковки:

```
@MyMod/
  mod.cpp
  addons/
    MyMod_Scripts.pbo
  keys/
    MyMod.bikey
```

---

## 2. Именование

| Что | Норма | Пример |
|-----|-------|--------|
| Префикс классов | 2–4 символа + `_` | `TLLD_`, `LNT_`, `NP_` |
| Классы | `Prefix_Purpose` | `TLLD_Config`, `TLLD_Manager` |
| Файлы | 1 основной класс на файл | `TLLD_Config.c` |
| `CfgPatches` | уникально глобально | `TLLD_Scripts` |
| RPC ID / route | уникально, не пересекать `ERPCs` | `const int RPC_TLLD_SYNC = 12000;` |
| Логи | префикс в `Print` | `Print("[TLLD] ...");` |
| Поля | `m_` + PascalCase | `m_KillStreak` |
| Константы | `UPPER_SNAKE` или `static const` | `MOD_VERSION` |

**Нет namespaces** → префикс обязателен, иначе коллизии с другими модами.

---

## 3. Enforce Script: язык и ограничения

### 3.1 Типы

| Тип | Default | Пример |
|-----|---------|--------|
| `int` | `0` | `int x = 42;` |
| `float` | `0.0` | `float f = 3.14;` |
| `bool` | `false` | `bool b = true;` |
| `string` | `""` | `string s = "hello";` |
| `vector` | `"0 0 0"` | `vector v = "1 2 3";` |
| `typename` | `null` | `typename t = PlayerBase;` |
| `void` | — | — |

### 3.2 Чего нет в языке

| Нет | Обход |
|-----|-------|
| Тернарный `? :` | `if/else` |
| `do...while` | `while (true) { ... break; }` |
| `try/catch/throw` | guard clauses + `ErrorEx()` |
| Multiple inheritance | single + composition |
| Lambdas | именованные методы |
| `nullptr` | `null` / `NULL` |
| Variadic params | `string.Format` (до 9) или `array<T>` |
| `#include` | `config.cpp` → `files[]` |
| Namespaces | префиксы |
| `#define VALUE` | только флаги для `#ifdef`; значения → `const` |
| Interfaces / abstract | пустой base class |
| Generic `where` | runtime `Class.CastTo` |
| Nested classes | top-level + префикс |
| Operator overload (кроме `[]`) | named methods |

**Есть, но не в стиле vanilla:** method overloading (по типу и arity). Предпочитать разные имена / суффикс `Ex()` / default params.

### 3.3 Парсер и runtime-ловушки (gotchas)

1. **Вызовы функций — в одну строку.** Multiline `string.Format(...)` парсер ломает.
2. Sibling `if/else if` делят scope → нельзя дважды объявить одно имя.
3. `!array[i]` не компилируется → `array[i] == 0`.
4. Сложное выражение в `arr[i] = ...` → сначала в локальную переменную.
5. `foreach` по временному return → сохранить в локальную переменную.
6. Пустой `#ifdef` (только комментарий) → риск segfault компилятора.
7. `switch` **падает через** case без `break` (как C/C++).
8. `array.Remove(i)` **не упорядочен** (swap с последним) → `RemoveOrdered` / `RemoveItem`.
9. `ToUpper()` / `ToLower()` / `TrimInPlace()` **мутируют in-place** и возвращают `int` (длину).
10. `GetGame().GetPlayer()` на dedicated server = **`null`**.
11. `IsClient()` во время client loading может быть `false`; для ранних side-check → `IsDedicatedServer()`.
12. Максимум **16 параметров** у метода.
13. `sealed` классы/методы нельзя наследовать/override.
14. Пути ресурсов — с `/` (convention).
15. Bitwise: всегда скобки — `(flags & mask) == mask`.
16. `int.MIN` — только как equality-sentinel, не в `<` / `>`.

### 3.4 Классовый каркас

```c
class TLLD_Example extends Managed
{
    protected int m_Value;
    private ref array<string> m_List;

    void TLLD_Example()
    {
        m_List = new array<string>;
    }

    void ~TLLD_Example()
    {
    }

    override void OnInit()
    {
        super.OnInit();
    }

    static int GetCount()
    {
        return 0;
    }
};
```

Access: `private` | `protected` | public по умолчанию.  
Modifiers: `static` | `override` | `ref` | `const` | `out` | `notnull`.

### 3.5 Безопасный cast

```c
PlayerBase player;
if (Class.CastTo(player, obj))
{
    player.DoSomething();
}

// или
PlayerBase player = PlayerBase.Cast(obj);
if (player)
    player.DoSomething();
```

### 3.6 Null-guard

```c
if (!player) return;
if (!player.GetIdentity()) return;
string name = player.GetIdentity().GetName();
```

---

## 4. `modded class` — главный механизм

```c
modded class PlayerBase
{
    protected int m_TLLD_KillStreak;

    override void Init()
    {
        super.Init();  // ОБЯЗАТЕЛЬНО
        m_TLLD_KillStreak = 0;
    }
};
```

### Правила цепочки

1. **Всегда вызывать `super`** в override. Пропуск ломает vanilla и все последующие моды.
2. Несколько модов на один класс **чейнятся** по load order (`requiredAddons`).
3. Можно добавлять поля, override методов, новые методы.
4. Имена новых полей/методов — с префиксом мода (`m_TLLD_...`), чтобы не столниться с другими модами.
5. Опциональные зависимости — через `#ifdef OTHER_MOD`.

```c
#ifdef CF_MODSTORAGE
modded class PlayerBase
{
    override void CF_OnStoreSave(CF_ModStorageMap storage)
    {
        super.CF_OnStoreSave(storage);
        // ...
    }
};
#endif
```

---

## 5. Память (`ref` / ARC)

| Тип | Keyword | Держит объект? | Обнуляется при delete? |
|-----|---------|----------------|------------------------|
| Weak / raw | (нет) | Нет | Да, если класс `: Managed` |
| Strong | `ref` | Да | Да |
| Auto | `autoptr` | Да (legacy) | Да → предпочитать `ref` |

### Нормы

1. Собственные script-only классы → **`extends Managed`**.
2. Владеемые члены/коллекции → `ref` (и `ref` на элементах: `array<ref T>`, `map<K, ref V>`).
3. Обратные ссылки (child → parent) → **без** `ref` (иначе cycle → вечная утечка).
4. Weak refs **всегда** null-check.
5. Entity-классы уже Managed через цепочку движка — не писать `: Managed` на `PlayerBase` и т.п.
6. `FileHandle` — не Managed: всегда `CloseFile()`.
7. Деструктор **не гарантирован** на shutdown сервера → сохранять на lifecycle-событиях и по таймеру.

```c
class TLLD_Manager : Managed
{
    protected ref array<ref TLLD_Mission> m_Active;
    // child держит weak на manager:
};

class TLLD_Mission : Managed
{
    TLLD_Manager m_Owner;  // без ref
};
```

---

## 6. Server / Client

### Контексты

| | Dedicated | Client | Listen |
|--|:---------:|:------:|:------:|
| `IsServer()` | true | false | true |
| `IsClient()` | false | true | true |
| `IsDedicatedServer()` | true | false | false |
| `GetPlayer()` | **null** | PlayerBase | PlayerBase |
| Mission | `MissionServer` | `MissionGameplay` | оба |

### Золотые правила

1. Сервер — авторитет. Клиент только **запрашивает**.
2. Не создавать UI / widgets на dedicated server.
3. Не спавнить сущности / применять damage / писать persistence на клиенте как источник истины.
4. Тестировать на **dedicated**, не только на listen (listen маскирует баги).
5. `#ifdef SERVER` / `#ifndef SERVER` — compile-time (только dedicated / не dedicated).  
   Runtime-ветки — `GetGame().IsServer()` / `IsClient()`.
6. `mod =` vs `servermod =` определяют, что едет клиентам; `type` в metadata должен совпадать с реальностью.

```c
void SpawnLoot(vector position)
{
    if (!GetGame().IsServer())
        return;

    EntityAI item = EntityAI.Cast(GetGame().CreateObjectEx("AK101", position, ECE_PLACE_ON_SURFACE));
}

void ShowNotification(string text)
{
    if (!GetGame().IsClient())
        return;

    NotificationSystem.AddNotificationExtended(5, text, "", "set:dayz_gui image:icon_pin");
}
```

Итерация игроков на сервере:

```c
array<Man> players = new array<Man>;
GetGame().GetPlayers(players);
foreach (Man man : players)
{
    PlayerBase player;
    if (Class.CastTo(player, man))
    {
        Print(player.GetPosition().ToString());
    }
}
```

---

## 7. RPC: нормы и паттерн

### Контракт Read/Write

Порядок `Write` **строго равен** порядку `Read`. Любое расхождение → silent fail / crash.

```c
const int RPC_TLLD_SYNC = 12000;

// Send
ScriptRPC rpc = new ScriptRPC();
rpc.Write(itemName);
rpc.Write(quantity);
rpc.Send(target, RPC_TLLD_SYNC, true, identity);  // guaranteed=true для важных данных

// Receive
override void OnRPC(PlayerIdentity sender, int rpc_type, ParamsReadContext ctx)
{
    super.OnRPC(sender, rpc_type, ctx);

    if (rpc_type == RPC_TLLD_SYNC)
    {
        string itemName;
        int quantity;
        if (!ctx.Read(itemName)) return;
        if (!ctx.Read(quantity)) return;
        // process
    }
}
```

### Request → Validate → Respond

```
CLIENT                         SERVER
  |  1. Request -------------->  |
  |                              | 2. permission check
  |                              | 3. validate data
  |                              | 4. execute
  |  <------------- 5. Response  |
  |  6. Update UI                |
```

### Правила безопасности RPC

1. **Never trust the client.**
2. Permissions проверять **только на сервере** (UI-hide на клиенте — convenience).
3. Не читать «я админ» из payload — lookup по `sender.GetPlainId()`.
4. `guaranteed = true` для конфигов, телепортов, банов; `false` только для fire-and-forget (эффекты).
5. Client → server: `recipient = null`. Server → one client: конкретный `PlayerIdentity`. Server → all: `null`.
6. Центральный dispatch (`modded OnRPC` / router), не размазанные обработчики.
7. Уникальные RPC ID / string routes.

---

## 8. Файлы и persistence

### Пути

| Prefix | Назначение |
|--------|------------|
| `$profile:` | конфиги мода, JSON, логи мода (**основной**) |
| `$saves:` | сейвы |
| `$mission:` | mission folder |
| `$CurrentDir:` | текущая директория |

**Всегда** `$profile:MyMod/...`. Никогда абсолютные/относительные пути.

```c
MakeDirectory("$profile:TLLD");
TLLD_Config cfg = new TLLD_Config();
string err;
bool ok = JsonFileLoader<TLLD_Config>.LoadFile("$profile:TLLD/config.json", cfg, err);
JsonFileLoader<TLLD_Config>.SaveFile("$profile:TLLD/config.json", cfg, err);
```

`JsonLoadFile` / `JsonSaveFile` — **deprecated**, возвращают `void`, ошибки тихие. Предпочитать `LoadFile`/`SaveFile` с `bool` + `errorMessage`.

### Серверная админка (если трогаем mission/economy)

- Не редактировать vanilla PBO — только `modded` / CE XML overrides.
- Не трогать `storage_1/` и `players/` при запущенном сервере.
- Events: `db/events.xml` + `cfgeventspawns.xml` + `cfgeventgroups.xml`; регистрация через `cfgeconomycore.xml` (`type="events"`).
- Не перепаковывать чужие PBO (ломает подпись → BattlEye kicks).

---

## 9. GUI

```c
WorkspaceWidget ws = GetGame().GetWorkspace();
Widget root = ws.CreateWidgets("MyMod/gui/layouts/MyPanel.layout");
TextWidget title = TextWidget.Cast(root.FindAnyWidget("TitleText"));
if (title)
    title.SetText("Hello");
root.Show(true);
```

### Нормы UI

1. Layouts + scripts в `5_Mission` (и GUI PBO).
2. Имена виджетов в `.layout` **должны** совпадать с `FindAnyWidget("...")`.
3. Всегда cleanup при закрытии миссии / меню (unlink / null refs) — иначе утечки виджетов.
4. Списки: **widget pooling**, не create/destroy на каждый refresh.
5. Search/input: debounce.
6. Отрицательные sizes в layout не использовать — alignment + position.

---

## 10. Performance

1. Не делать тяжёлую работу в каждом `OnUpdate`.
2. Batch: N элементов за кадр (старт с ~50).
3. Lazy load данных.
4. Кэшировать результаты дорогих запросов (`CfgVehicles` — один раз).
5. Не `GetObjectsAtPosition3D` с картой целиком каждый кадр → registry (`EEInit` / `EEDelete`).
6. Не спавнить десятки entity в одном кадре.
7. Rate-limit UI/state updates.
8. Не вызывать `Tick()` у `ScriptCallQueue` вручную.

---

## 11. Создание объектов

```c
Object obj = GetGame().CreateObject("AK101", pos, false, false, true);
Object obj2 = GetGame().CreateObjectEx("Barrel_Green", pos, ECE_PLACE_ON_SURFACE);
player.GetIdentity(); // null-check!
player.GetInventory().CreateInInventory("BandageDressing");
weapon.GetInventory().CreateAttachment("ACOGOptic");
GetGame().ObjectDelete(obj);
```

---

## 12. Таймеры и события

```c
GetGame().GetCallQueue(CALL_CATEGORY_GAMEPLAY).CallLater(this.SayHello, 1000, false);

class TLLD_Alarm : Managed
{
    ref ScriptInvoker m_OnAlarm;

    void TLLD_Alarm()
    {
        m_OnAlarm = new ScriptInvoker();
        m_OnAlarm.Insert(FlashLights);
    }

    void Trigger()
    {
        m_OnAlarm.Invoke();
    }

    void FlashLights()
    {
        Print("[TLLD] flash");
    }
};
```

- Callbacks — **именованные методы**, не anonymous (нельзя отписаться).
- На shutdown снимать `CallLater` / очищать invokers.

---

## 13. Ошибки и логи

```c
ErrorEx("message");
ErrorEx("info", ErrorExSeverity.INFO);
ErrorEx("warning", ErrorExSeverity.WARNING);
Print("[TLLD] debug");
string stack;
DumpStackString(stack);
```

Логи:

- Client: `%LOCALAPPDATA%\DayZ\` → `script_*.log`, `DayZ_*.RPT`
- Server: каталог `-profiles=` → туда же script/RPT/crash

`crash_*.log` — runtime **script exceptions**, не engine crash (engine → `.mdmp`).

Compile error может указывать на **не тот файл** (последний успешно распарсенный) — смотреть следующий файл в порядке компиляции.

---

## 14. Preprocessor

```c
#ifdef SERVER
    // только dedicated server binary
#endif

#ifndef SERVER
    // client (+ listen host)
#endif

#ifdef TLLD_DEBUG
    Print("[TLLD] debug path");
#endif
```

`#define` создаёт **флаг существования**, не макрос-значение.

---

## 15. Совместимость с другими модами

1. Всегда `super` в override.
2. Уникальные имена классов / RPC / `CfgPatches`.
3. Не оверрайдить без нужды широкий `PlayerBase`/`ItemBase` API.
4. Опциональные зависимости через `#ifdef`.
5. Тестировать с популярными наборами (CF, Expansion и т.д.).
6. `requiredAddons[]` — точные имена `CfgPatches` зависимостей.

---

## 16. Сборка, подпись, Workshop

1. Dev: `-filePatching` + `DayZDiag_x64.exe` для быстрой итерации скриптов.
2. Release: PBO через Addon Builder; `config.cpp` в корне PBO; пути с `/`.
3. Подпись: `.biprivatekey` + `.bikey`; **никогда не шарить private key**.
4. Server `keys/` получает только `.bikey`.
5. Semantic version в `mod.cpp` / `version`.
6. Не перепаковывать чужие моды.

Минимальный `mod.cpp`:

```cpp
name = "TLLD Mod";
author = "SamurAi";
version = "1.0.0";
overview = "Short description.";
```

---

## 17. Чеклист перед коммитом / релизом

### Архитектура

- [ ] Файлы лежат в правильном слое (3/4/5)
- [ ] Нет ссылок нижнего слоя на верхний
- [ ] `CfgPatches` уникален, `requiredAddons` полные
- [ ] `files[]` совпадают с реальными путями

### Код

- [ ] Все `override` вызывают `super`
- [ ] Префикс `TLLD_` (или выбранный) на классах/полях/логах
- [ ] Null-checks на weak refs и `GetIdentity()`
- [ ] Collections владеют через `ref` / cycles разорваны
- [ ] Нет multiline function calls, нет пустых `#ifdef`
- [ ] ≤ 16 параметров у методов

### Сеть и безопасность

- [ ] Server validates все RPC
- [ ] Permissions только server-side
- [ ] Read/Write order совпадает
- [ ] UI/input не выполняется на dedicated

### Данные

- [ ] Пути через `$profile:`
- [ ] JSON через `LoadFile`/`SaveFile` с проверкой `bool`
- [ ] Save на lifecycle + периодически, не только в destructor

### Проверка

- [ ] Прогон на dedicated (не только listen)
- [ ] Поиск `[TLLD]` / `SCRIPT (E):` в script log
- [ ] Cleanup UI / CallLater на `OnMissionFinish`

---

## 18. Быстрые глобалы

```c
GetGame()
GetGame().GetPlayer()          // CLIENT only
GetGame().GetPlayers(out arr)  // server
GetGame().GetWorld()
GetGame().GetTickTime()
GetGame().GetWorkspace()
GetGame().SurfaceY(x, z)
GetGame().IsServer()
GetGame().IsClient()
GetGame().IsDedicatedServer()
GetGame().IsMultiplayer()
```

Math: `Math.RandomInt(min,max)` — max exclusive; `RandomIntInclusive`; `Clamp`; `Lerp`; `PI`, `DEG2RAD`.  
Vector: `Distance`, `DistanceSq`, `Direction`, `Dot`, `Normalized`.

---

## 19. Карта глав вики (куда углубляться)

| Часть | Тема |
|-------|------|
| `01-enforce-script/` | язык, gotchas, память, modded |
| `02-mod-structure/` | слои, config.cpp, client/server |
| `03-gui-system/` | widgets, layouts, events |
| `04-file-formats/` | текстуры, модели, PBO, Workbench |
| `05-config-files/` | stringtable, inputs, CE |
| `06-engine-api/` | entity, RPC, actions, AI, … |
| `07-patterns/` | singleton, RPC, permissions, perf |
| `08-tutorials/` | first mod → trading / professional template |
| `09-server-admin/` | сервер, economy, persistence |
| `cheatsheet.md` / `troubleshooting.md` / `faq.md` | шпаргалки |

Онлайн: https://stardz-team.github.io/DayZ-Modding-Wiki/

---

## 20. Политика использования в этом репозитории

При разработке модов в `DayZ_Mods` / `TLLD_*` агент и разработчик обязаны:

1. Следовать правилам этого файла как **обязательному стандарту**.
2. При сомнении сверяться с английской главой вики StarDZ (не выдумывать API).
3. Предпочитать паттерны из Part 7 (singleton manager, центральный RPC, `$profile:` JSON, permissions на сервере).
4. Новые классы/RPC/патчи — с префиксом проекта (`TLLD_` или согласованный).
5. Любой override vanilla — с `super` и минимальным вмешательством.
6. Не коммитить `.biprivatekey`, секреты, перепакованные чужие PBO.
7. Серверную установку, Workshop/local моды, рестарты и CE-правки через менеджер вести по [`dayz-server-manager-rules.md`](./dayz-server-manager-rules.md).

*Документ составлен по материалам StarDZ DayZ Modding Wiki. При расхождении с актуальной версией вики приоритет у проверенного поведения движка / vanilla scripts.*
