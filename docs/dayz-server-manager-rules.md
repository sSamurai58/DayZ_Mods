# Правила и нормы: DayZ Server Manager (mr-guard)

> Рабочий справочник по администрированию и эксплуатации DayZ-сервера через
> [mr-guard/dayz-server-manager](https://github.com/mr-guard/dayz-server-manager).
>
> Источники: `README.md`, `src/config/config.ts` (схема/`server-manager.json`),
> `src/services/events.ts`, `src/services/hooks.ts`, `docker-compose.yml`.
>
> Идентификаторы конфига, порты, пути и типы событий **не переводятся**.
> Связанный стандарт скриптов модов: [`dayz-modding-rules.md`](./dayz-modding-rules.md).

---

## 1. Что это и когда применять

DayZ Server Manager — self-contained Node/TypeScript-приложение (упаковано в exe / linux binary / Docker), которое:

- ставит SteamCMD + DayZ Server (включая experimental);
- качает/обновляет Workshop-моды и линкует/копирует их в сервер;
- стартует сервер, мониторит процесс, перезапускает при падении;
- даёт Web UI + REST API (basic auth), Discord-бот, RCon, CRON-события, hooks, бэкапы;
- поддерживает несколько инстансов через разные CWD + свой `server-manager.json`.

**Требования к хосту**

| Требование | Норма |
|------------|-------|
| ОС | Windows Server / Linux (проверено Ubuntu 22; debian-like) |
| Доступ | RDP или shell; **не** подходит Nitrado-like хостинг без запуска произвольных программ |
| Архитектура | **x86_64 only** (ARM не поддерживается) |
| Steam | Аккаунт с DayZ; SteamGuard = EMAIL или OFF (Mobile Authenticator не кэшируется) |
| Права | Не запускать elevated/root без нужды; на Linux — отдельный системный пользователь |

---

## 2. Обязательный workflow установки

1. Скачать [latest release](https://github.com/mr-guard/dayz-server-manager/releases/latest).
2. Распаковать туда, где должны жить server files.
3. Запустить менеджер **один раз** → создаётся конфиг с дефолтами.
4. Переименовать/править `server-manager.json` (из template).
5. **Сразу сменить** `admins[].password`, `rconPassword`, `serverCfg.passwordAdmin`.
6. Запускать менеджер из каталога, где лежит конфиг (**Execution Location = CWD**, не обязательно путь к exe).
7. Опционально: Windows/Linux Service / Docker.

### Linux (бинарник) — нормы

```sh
apt-get install libcap-dev lib32gcc-s1 libcurl4 libcurl4-openssl-dev

useradd --system -m -d /dayz -s /bin/bash dayz
chown dayz:dayz /dayz

# скопировать dayz-server-manager + server-manager.json в /dayz
chown dayz:dayz dayz-server-manager
chmod +x dayz-server-manager
su dayz
./dayz-server-manager
```

systemd (кратко): `WorkingDirectory=/dayz/`, `User=dayz`, `Restart=on-failure`, `LimitNOFILE=100000`.

### Docker

- Image: `ghcr.io/mr-guard/dayz-server-manager:latest`
- Volume: `./:/dayz` (там же `server-manager.json`)
- Порты compose: `2302-2312`, `8766`, `27016`, Web `80:8080` (webPort в конфиге = 8080)
- **Ограничение:** если менеджер падает/останавливается — падает и DayZ в том же контейнере.

---

## 3. Конфиг: единый источник правды

Всё управление — через **`server-manager.json`**.

| Правило | Деталь |
|---------|--------|
| Один файл | Не размазывать настройки по скриптам без hooks |
| JSONC ок для редактирования | VS Code → «JSON with Comments»; шаблон с JSDoc-комментариями |
| Обновление менеджера | Взять **новый** template и перенести старые значения — иначе легко пропустить новые required-поля |
| Ручной `serverDZ.cfg` | Только если `"serverCfg": null`, иначе менеджер **перезапишет** cfg из JSON |

### Обязательные / критичные поля

| Поле | Зачем |
|------|-------|
| `instanceId` | Уникальное имя инстанса (`"main-server"`) |
| `admins` | Web/API/Discord ACL |
| `rconPassword` | RCon; **сменить с дефолта** |
| `steamUsername` | Скачивание сервера/модов |
| `serverCfg.hostname` | Имя в браузере |
| `serverCfg.passwordAdmin` | In-game admin; **сменить** |
| `serverCfg.maxPlayers` | Лимит слотов |
| `serverCfg.verifySignatures` | Должен быть `2` |
| `serverCfg.Missions.DayZ.template` | Миссия (`dayzOffline.chernarusplus` и т.д.) |
| `serverCfg.instanceId` | Числовой instance для persistence folders |

`steamPassword` / `steamGuardCode` — опциональны, если сессия SteamCMD уже закэширована; пароль в логах скрывается, но лучше отдельный аккаунт только с DayZ.

---

## 4. Роли пользователей (Web / Discord / API)

`UserLevelEnum` из `config.ts`:

| Level | Права |
|-------|-------|
| `admin` | Всё |
| `manage` | Рестарты, апдейты + всё ниже |
| `moderate` | Сообщения, кики, баны + view |
| `view` | Статус, игроки, объекты (read-only ops) |

```json
"admins": [
  { "userId": "admin", "userLevel": "admin", "password": "CHANGE_ME" },
  { "userId": "discord-username-not-display", "userLevel": "manage", "password": "..." },
  { "userId": "InternDude", "userLevel": "moderate", "password": "..." }
]
```

**Нормы**

1. `userId` для Discord = **username** (Settings → My Account), не display name.
2. Discord security model: уникальность gamer tag; фактический Discord account id не проверяется.
3. Пароль нужен для Web UI / REST basic auth.
4. Дефолт `admin`/`admin` — менять до публикации сети.

---

## 5. Сеть, порты, firewall

| Параметр | Дефолт / формула |
|----------|------------------|
| `serverPort` | `2302` |
| `serverCfg.steamQueryPort` | обычно `serverPort + 3` → `2305` |
| `rconPort` | `2306` (после DayZ 1.13) |
| `webPort` | `0`/`-1` → `serverPort + 11` (2302 → 2313) |
| `ingameApiPort` | `0`/`-1` → `serverPort + 10` |

Мульти-инстанс на одной машине:

1. Разные CWD + свои `server-manager.json`.
2. Разные `serverPort` / `steamQueryPort` / `rconPort` / `webPort`.
3. Firewall: один admin-командный блок (Windows `netsh` / linux firewall) по инструкции менеджера.

### Web / REST security

1. Basic auth — «достаточно для LAN/admin», **не** шифрует трафик (HTTP).
2. `publishWebServer: false` по умолчанию (bind localhost). На `true` host = `0.0.0.0` — риск.
3. Публичный доступ → **reverse proxy + TLS** (nginx и т.п.); менеджер сам HTTPS не даёт.
4. То же для `publishIngameApi` / `ingameApiKey` (ключ сменить; допустимы `A-Za-z0-9-`).

---

## 6. Моды: workshop vs local vs server

### Workshop (`steamWsMods` / `steamWsServerMods`)

Два синтаксиса (можно смешивать):

```json
"steamWsMods": [
  "1559212036",
  { "workshopId": "1565871491", "name": "BuilderItems", "disabled": false }
]
```

- В списке — **Workshop ID**, не `@Name`.
- `name` только для читаемости конфига.
- `disabled: true` — временно выключить без удаления записи.
- Client mods → `steamWsMods`; server-only → `steamWsServerMods`.
- Ручные моды (не из Steam) → `localMods` / `serverMods` (`"@MyAwesomeMod"` или относительный путь).

### Нормы обновления

| Флаг | Смысл |
|------|--------|
| `updateModsBeforeServerStart` | Проверка модов перед стартом (дефолт true) |
| `updateModsOnStartup` | При старте менеджера |
| `updateServerBeforeServerStart` / `OnStartup` | Аналогично для серверных файлов |
| `validateModsAfterUpdate` | Может **сбросить** ручные правки внутри папки мода |
| `validateServerAfterUpdate` | Может сбросить default mission / `serverDZ.cfg` |
| `linkModDirs` | Hardlink вместо copy; copy — чтобы SteamCMD мог обновлять моды при живом сервере |
| `updateModsMaxBatchSize` | Дефолт `5` (баланс timeout vs rate limit) |
| `updateModsMaxBatchFileSize` | ~1GB суммарно на батч |

**SteamCMD pitfalls (обязательно учитывать)**

1. Mobile SteamGuard → код каждый раз; использовать EMAIL/OFF или ручной login + кэш.
2. Таймаут SteamCMD ≤ 300s; большие моды → retry менеджером.
3. Rate limit (status 5) при массовой первой закачке — ждать и повторять.
4. `validate` дефолтной миссии `dayzOffline.chernarusplus` откатывает правки → **скопировать миссию** (`dayz.chernarusplus`) и прописать в `serverCfg.Missions.DayZ.template`.
5. Опциональный файл `STEAM_GUARD_CODE` (одноразовый, удаляется после использования).

---

## 7. Event Scheduler (CRON)

Типы `EventTypeEnum`:

| type | Действие |
|------|----------|
| `restart` | Плановый рестарт (через monitor kill; Discord notification) |
| `message` | Global message через RCon (`params[0]` обязателен) |
| `kickAll` | Кик всех |
| `lock` / `unlock` | Лок сервера (в README: probably not working) |
| `backup` | Бэкап `mpmissions` |

События `restart`/`message`/`kick*` выполняются **только если** server state = `STARTED`.  
`backup` может идти и вне STARTED.

```json
"events": [
  {
    "name": "Restart every 4 hours",
    "type": "restart",
    "cron": "0 0/4 * * *"
  },
  {
    "name": "Discord promo",
    "type": "message",
    "cron": "0/15 * * * *",
    "params": ["Join our Discord: ..."]
  }
]
```

Рекомендуемый паттерн рестарта (из шаблона конфига): warning messages → lock → kickAll → restart с отступами по минутам.

CLI: `--skip-events` пропускает все scheduled tasks.

Генераторы CRON: crontab.guru, cronjob.xyz.

---

## 8. Hooks

`HookTypeEnum` (код + README):

| type | Когда |
|------|--------|
| `beforeStart` | Прямо перед стартом сервера |
| `afterStart` | После перехода STARTED (из STARTING) |
| `missionChanged` | После изменения mission files (например save types editor) |

```json
"hooks": [
  {
    "type": "beforeStart",
    "program": "path/to/script.bat",
    "params": []
  },
  {
    "type": "beforeStart",
    "program": "cmd.exe",
    "params": ["/c", "path/to/script.bat"]
  }
]
```

Провал hook (non-zero exit) → ERROR в лог + Discord `admin` message. Не бросает исключение наружу (`dontThrow: true`), но считается failed.

**Норма для TLLD:** prep CE XML / копирование ServerFiles / генерация конфигов — через `beforeStart`; пост-валидация — `afterStart`.

---

## 9. Layout каталогов (дефолт)

```
-- server-manager.json
-- DayZServer/
----- profiles/          # RPT, ADM, script logs, BattlEye
----- serverDZ.cfg
----- @Mods...           # linked/copied workshop mods
-- SteamCMD/
-- Workshop/             # steamapps/workshop/content/221100
-- SteamMeta/            # meta last updates / sizes
-- backups/
-- STEAM_GUARD_CODE      # optional, one-shot
-- SERVER_LOCK           # optional: если файл есть — рестарты пропускаются
```

Пути (`serverPath`, `steamCmdPath`, `steamWorkshopPath`, `backupPath`, `profilesPath`) настраиваются.

**Бэкапы**

- Тип события `backup` → копия `mpmissions`.
- `backupMaxAge` дефолт 7 дней.
- Restore: остановить сервер → удалить/заменить `mpmissions` из `mpmissions_{date}` → переименовать обратно.

**Lock рестартов**

- Файл `SERVER_LOCK`, или `lockServerRestart: true`, или lock из Web UI.
- `disableServerLockLogs` — если лог спамит.

---

## 10. Мониторинг процесса и эксплуатация

| Параметр | Норма |
|----------|--------|
| `serverProcessPollIntervall` | Дефолт 30000 ms (WMIC тяжёлый — не крутить слишком часто) |
| `useRconToRestart` | true предпочтительно; false + Windows Service может ломать restart |
| `disableStuckCheck` | На низком онлайне CE idle ≈ «stuck» — можно отключить |
| `disableServerMonitoring` | Если старт/стоп делает другой супервизор, а UI/events нужны |
| Windows Error Reporting | **Отключить** — иначе crash popup держит процесс «живым» |
| VCRedist / DirectX | Менеджер подскажет; `prerequisitesMandatory` |

Игровой процесс после старта detach'ится → PID ищется по пути exe через process list, не через child process tree.

---

## 11. Discord

1. Создать Application → Bot → включить **MESSAGE CONTENT INTENT**.
2. Вставить token в `discordBotToken` (пусто = бот выключен).
3. Каналы:

```json
"discordChannels": [
  { "channel": "main-server-commands", "mode": "admin" },
  { "channel": "main-server-rcon", "mode": "rcon" },
  { "channel": "main-server-public", "mode": "notification" }
]
```

| mode | Назначение |
|------|------------|
| `admin` | Команды админов + private/public notifications |
| `rcon` | RCon relay |
| `notification` | Рестарты, апдейты сервера/модов |

`mode` может быть массивом: `["rcon","notification"]`.  
Бот должен иметь доступ к каналам.

---

## 12. serverCfg — нормы безопасности и перформанса

Минимум для продакшена (из схемы `ServerCfg`):

```json
"serverCfg": {
  "hostname": "TLLD Server",
  "maxPlayers": 60,
  "password": "",
  "passwordAdmin": "CHANGE_ME",
  "BattlEye": 1,
  "verifySignatures": 2,
  "forceSameBuild": 1,
  "allowFilePatching": 0,
  "steamQueryPort": 2305,
  "instanceId": 1,
  "storageAutoFix": 1,
  "multithreadedReplication": 1,
  "Missions": { "DayZ": { "template": "dayz.chernarusplus" } }
}
```

Дополнительно:

- `enableDebugMonitor: 0` на проде.
- `allowFilePatching: 1` — только для dev.
- Не править default mission на месте — своя копия template.
- Логи: `doLogs` / `adminLog` / `freezeCheck` обычно true; `netLog` по необходимости.

---

## 13. Ingame report / watcher_mod

В репозитории менеджера есть `watcher_mod/` (DayZServerManager + Expansion/Syberia compat).

| Флаг | Смысл |
|------|--------|
| `ingameReportEnabled` | Встроенный report-мод |
| `ingameReportExpansionCompat` | Совместимость Expansion |
| `syberiaCompat` | Syberia |
| `ingameReportViaRest` | Только если понимаешь последствия |
| `ingameReportIntervall` | Секунды (float) |

Если report ломает сборку модов — выключить `ingameReportEnabled`.

---

## 14. Web UI возможности (что можно автоматизировать через API)

- Dashboard: игроки, CPU/RAM
- System status
- Types.xml editor (browser)
- Logs: RPT / ADM / Script
- Map: игроки и техника
- Settings / RCon actions

Всё это доступно и через REST с basic auth — те же ACL, что у Web UI.

---

## 15. Multi-instance чеклист

- [ ] Отдельная папка на инстанс + свой `server-manager.json`
- [ ] Уникальные `instanceId` (string) и `serverCfg.instanceId` (int)
- [ ] Уникальные `serverPort`, `steamQueryPort`, `rconPort`, `webPort`
- [ ] Свои `profilesPath` / persistence
- [ ] Свои Discord-каналы / admin lists при необходимости
- [ ] Service unit / shortcut с правильным `WorkingDirectory`

---

## 16. Связь с разработкой модов (TLLD)

| Задача моддинга | Как через менеджер |
|-----------------|--------------------|
| Dev с `-filePatching` | `filePatching: true` + `serverCfg.allowFilePatching: 1` (только test) |
| Локальный мод без Workshop | `localMods` / `serverMods` |
| CE `types.xml` правки | Web Types Editor → hook `missionChanged` |
| Prep перед стартом | hook `beforeStart` |
| Плановые вайпы/рестарты | events `message` → `kickAll` → `restart` + `backup` |
| Логи скриптов мода | `DayZServer/profiles/` → Script / RPT |
| Не дать Steam validate снести миссию | Своя mission folder в `template` |

Секреты (`steamPassword`, `rconPassword`, admin passwords, `discordBotToken`, `ingameApiKey`) **не коммитить** в `DayZ_Mods` / публичные репо.

---

## 17. Чеклист перед продом

### Безопасность

- [ ] Сменены admin / RCon / passwordAdmin / ingameApiKey
- [ ] `verifySignatures: 2`, BattlEye on
- [ ] `publishWebServer` / `publishIngameApi` осознанно; иначе reverse proxy + TLS
- [ ] Linux: отдельный user, не root
- [ ] Discord bot с минимальными правами каналов

### Стабильность

- [ ] Своя mission (не править vanilla `dayzOffline.*` под validate)
- [ ] Windows Error Reporting выключен
- [ ] Firewall порты открыты
- [ ] Events: предупреждения игрокам до рестарта
- [ ] Backup event + проверка restore-процедуры
- [ ] `SERVER_LOCK` / maintenance процедура известна админам

### Моды

- [ ] Workshop ID верные; server vs client списки разделены
- [ ] Batch size адекватен каналу
- [ ] После апдейта менеджера — merge нового template

### Наблюдаемость

- [ ] Discord notification channel
- [ ] Знают, где RPT/ADM/Script logs
- [ ] Метрики (`metricPollIntervall`) не перегружают диск (`metricMaxAge`)

---

## 18. Известные ограничения (не чинить «магией»)

1. SteamCMD Mobile Guard / timeouts / rate limits — см. §6.
2. Validate откатывает default mission и иногда cfg.
3. Copy mods по умолчанию → больше диска, зато update при running server.
4. Process detection через OS tools (WMIC/proc) — дорогой poll.
5. Crash popup без отключённого WER = «сервер жив» для монитора.
6. Antivirus может блокировать netsh/wmic.
7. `lock`/`unlock` events — сомнительная работоспособность.
8. Нет гарантий от авторов (см. Disclaimer upstream).

---

## 19. Политика использования в этом репозитории

При работе с `TLLD_SERVER` / серверным контуром:

1. Считать этот файл **обязательным** ops-стандартом рядом с `dayz-modding-rules.md`.
2. Конфиг инстанса хранить вне git или в private secrets; в git — только шаблоны без секретов.
3. Workshop/local моды из `TLLD_*` подключать через `localMods`/`steamWsMods` явно.
4. Любые автодействия (вайп CE, копирование ServerFiles) — только через documented hooks/events.
5. Не публиковать Web UI в интернет без TLS reverse proxy.
6. При апдейте upstream менеджера — сверять diff template с этим документом и обновлять нормы при breaking changes.

*Upstream: https://github.com/mr-guard/dayz-server-manager — при расхождении с кодом приоритет у актуального `src/config/config.ts` и release notes.*
