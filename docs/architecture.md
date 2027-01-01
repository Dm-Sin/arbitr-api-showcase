# Архитектура Arbitr API

## 1. Транспорт: CDP-мост → вкладка пользователя

Порталы arbitr.ru доступны только с подтверждённой учётной записью ЕСИА. Поэтому клиент не
хранит cookie и не логинится: он работает через **уже открытую вкладку Chrome пользователя**.

```
arbitr_api.py ──HTTP──▶ CDP-мост (127.0.0.1:9334) ──WS──▶ Chrome (127.0.0.1:9222)
      │                     /targets — список вкладок
      │                     /cdp     — любой CDP-метод (с sessionId вкладки)
      │                     /goto    — новая вкладка
      ▼
  TabSession: Target.attachToTarget → Runtime.evaluate(awaitPromise) → detach
```

- `ensure_tab(portal)` — находит вкладку по хосту (или открывает новую на главной странице).
- `new_tab(url)` — новая вкладка (`Target.createTarget`), для `my new` — на `/Claim#<раздел>`.
- `TabSession.eval(expr)` — `Runtime.evaluate` в контексте вкладки; `returnByValue`, `awaitPromise`.
- `TabSession.set_file(selector, [path])` — `DOM.getDocument → DOM.querySelector →
  DOM.setFileInputFiles` (загрузка файла штатным обработчиком страницы).
- Скрипты возвращают строку `'OK ' + JSON.stringify(…)` или `'ERR ' + e` — иначе исключение
  в промисе молча возвращает `{}`.

Долгие/падающие операции:

- `Runtime.evaluate` с `awaitPromise` на выражении, которое вызывает `location.reload()` —
  **вешает CDP-сессию** (ответа не будет, блокировка моста до 120 с). Для навигации —
  `Page.navigate`/`Page.reload` через `TabSession.navigate()/reload()`.
- Ответ `HTTP 500` от моста — см. `last_error` в `/status`; 403/`Pravocaptcha` от портала —
  это антибот, ждать и просить пользователя ввести код.

## 2. Формат запросов к порталам

Все вызовы — same-origin `fetch` из вкладки:

```js
fetch('/MyArbitr/GetUserRecourses', {
  method: 'POST', credentials: 'include',
  headers: {'Content-Type': 'application/json',
            'x-date-format': 'iso',         // даты в ответе — ISO, а не /Date(ms)/
            'X-Requested-With': 'XMLHttpRequest'},
  body: JSON.stringify({count: 5, page: 1, stateFilter: 'Ready,Accepted,Rejected',
                        typeFilter: null, orderBy: null})
})
```

- Ответ: `{"Result": …, "Success": true}` (кириллица как есть).
- **Пустое тело там, где сервер ждёт поля, даёт `HTTP 500` HTML «Ведутся технические работы»** —
  это не капча: смотреть в JS-бандле, какие поля шлёт UI.
- Имена JS-бандлов содержат версию (`common.202612251845.js`, `myarbitr.claim.202612251845.js`):
  брать актуальные из HTML страницы, не хардкодить.
- В SPA «Мой Арбитр» ответы кэшируются в `localStorage` (`__amplify__…`) — повторный заход
  может не делать запросов; для свежих данных — другой параметр или чистка ключа.

## 3. Карта порталов

| Портал | База API | Проверенные вызовы |
|---|---|---|
| **my.arbitr.ru** | `https://my.arbitr.ru/…` | `MyArbitr/*` (≈90 методов), `Guard/*`, `Warrant/*`, `Suggest/*`, `Account/*` |
| **guard.arbitr.ru** | свой origin, те же `Guard/*` | `Guard/Subscriptions` |
| **kad.arbitr.ru** | `https://kad.arbitr.ru/…` | `Kad/SearchInstances`, `Kad/CaseDocumentsPage`, `Kad/PdfDocument` (челлендж) |
| **ras.arbitr.ru** | `https://ras.arbitr.ru/…` | `Ras/Search`, `Ras/HtmlDocument/<id>` |
| **rad.arbitr.ru** | `https://rad.arbitr.ru/…` | `Rad/TimetableMonth`, `Rad/TimetableDay` |
| **recess.arbitr.ru** | `https://recess.arbitr.ru/…` | `Recess/GetSessionPauses?Court=<тег>` |

Полный перечень эндпоинтов — [`portal-map.md`](portal-map.md).

### 3.1 my.arbitr.ru — «Мои дела» (GetUserRecourses)

```json
{"count": 20, "page": 1, "stateFilter": "Ready,Accepted,Rejected", "typeFilter": null, "orderBy": null}
```

- `stateFilter`: `Draft` — черновики; `Ready,Accepted,Rejected` — поданные; `Ready`/`Accepted`/`Rejected` —
  по отдельности; `""` — все.
- Ответ `Result`: `TotalPages`, `Items[]`: `Id`, `State`, `CaseNumber`, `CaseId`, `CourtId`,
  `CourtName`, `RecourseTypeId`, `RecourseTypeTag`, `RecourseTypeName`, `SubtypeId`, `SubtypeName`,
  `CreationDate`, `ReceivedDate`, `AcceptDate`, `RejectDate`, `RejectReason`, `ApproveState`,
  `NextEventDate`, `Comment`, `InstanceNumber`, `NewNumber`.

### 3.2 my.arbitr.ru — виды обращений (GetRecourseTypes) и суды (Courts)

- `MyArbitr/GetRecourseTypes` (тело `{}`) → массив ≈111 видов: `Id`, `Name`, `Tag`, `Court`,
  `NeedES`, `PossibleAttachmentTypes[]`, `RequiredAttachmentTypes[]`, `SubTypes[]`, `IsHidden`,
  `AwarenessElForm`, `CrocTypeId`, `CustomFields`…
- `MyArbitr/Courts` (тело `{}`) → массив судов: `Level`, `Id`, `Name`, `Tag`, `IsVksAvailable`.
- Разделы `/Claim#<раздел>` фильтруют виды по префиксу `Tag`, который берётся из словаря
  `dictionaries.recourses` (например: `claim` → `Claim…`, `petition` → `Petition…`,
  `arbitrary` → `BankruptMore…`).

### 3.3 ras.arbitr.ru — поиск судебных актов

`POST /Ras/Search` (JSON):

```json
{"GroupByCase": false, "Count": 25, "Page": 1,
 "DateFrom": "2000-01-01T00:00:00", "DateTo": "2030-01-01T23:59:59",
 "Sides": [{"Name": "ООО «Ромашка»", "Type": -1, "ExactMatch": false}],
 "Judges": [], "Cases": ["А40-123456/2025"], "Courts": [], "Text": "неустойка",
 "DisputeTypes": [], "StatDisputeCategory": null}
```

- `Sides[].Type`: `-1` любой, `0` истец, `1` ответчик, `2` третье лицо, `3` иное.
- `Judges` — массив id (из саджеста судьи), `Cases` — номера дел, `Courts` — теги судов.
- Ответ `Result`: `TotalCount`, `PagesCount`, `Items[]`: `Id`, `CaseId`, `RegistrationDate`,
  `InstanceNumber`, `CaseNumber`, `FileName`, `InstanceLevel`, `Court`, `TypeId`, `Type`,
  `ContentTypes[]`, `Sides[]`, `SignatureInfo[]`.
- Текст акта: `POST /Ras/HtmlDocument/<Id>` (form-urlencoded, поле `hilightText`) → HTML;
  заголовок `RecaptchaToken` добавляется, если сайт просит капчу.

### 3.4 rad.arbitr.ru — календарь заседаний

`POST /Rad/TimetableMonth` и `POST /Rad/TimetableDay` (JSON):

```json
{"DateFrom": "2027-01-01T00:00:00", "DateTo": "2027-01-31T23:59:59",
 "Sides": [], "Cases": ["А40-123456/2025"], "Judges": [], "JudgesEx": [], "Courts": []}
```

`Result` — календарная сетка/список дней: `date`, `Time`, `weekDay`, `count`, `Items[]`.

### 3.5 recess.arbitr.ru — перерывы в заседаниях

`GET /Recess/GetSessionPauses?Court=<тег>` (например `MSK`, `VS`, `FASVVO`).

`Result` — массив групп по датам: `SessionCount`, `Date`, `Items[]` (`CaseId`, `CaseNumber`,
`InstanceNumber`, `DocumentDate`, `SessionDate`, `FlatDate`, `Judge`, `Sides[]`, `IsVks`).

### 3.6 guard.arbitr.ru — электронный страж

`POST /Guard/Subscriptions` `{"newFirst": true}` → `Result.UpdatesCount`, `Result.Items[]`:
`Id`, `Type`, `Filter` (номер дела), `AdditionalFields.CaseId`, `CreationDate`, `UpdatesCount`,
`ResultsCount`, `Comments`.

### 3.7 kad.arbitr.ru — картотека

- `POST /Kad/SearchInstances` (JSON: `Page`, `Count`, `CaseType`, `Courts[]`, `DateFrom/DateTo`,
  `Sides[{Name,Type,ExactMatch}]`, `Judges[]`, `CaseNumbers[]`, `WithVKSInstances`) — из вкладки
  отдаёт **HTML-таблицу строк** (ссылки вида `/Card/<uuid>`), а не JSON.
- `GET /Kad/CaseDocumentsPage?caseId=<uuid>&page=N&perPage=25` (`X-Requested-With`) — список
  документов электронного дела (JSON).
- Документы: `GET /Document/Pdf/<case>/<doc>/<file>?isAddStamp=True` → HTML-челлендж
  (`#token`, `#salto`, `MD5(token+salto)`) → POST `token=<token>&hash=<hash>` → PDF.
  См. скилл `kad-arbitr` (приватный).

## 4. Ограничения и антибот

- `Pravocaptcha` / `403 Forbidden`: после большого числа запросов портал включает проверку —
  она распространяется на сессию. Правило: остановиться, подождать ≥10 мин, дальше — попросить
  пользователя ввести код с картинки во вкладке.
- Лимиты: пауза 1–1,3 с между документами (каждые 12 документов — +2–3 с), не больше 40–50
  документов за запуск.
- Клиент не решает капчу и не подделывает токены: `RecaptchaToken` берётся только штатным
  механизмом самого сайта.

## 5. Файлы клиента (в рабочем окружении)

| Файл | Что делает |
|---|---|
| `arbitr_api.py` | CLI: `doctor`, `my …`, `ras …`, `guard …`, `kad …`, `rad …`, `recess` |
| `arbitr_mcp.py` | MCP-сервер (stdio, JSON-RPC 2.0) — 25 инструментов `arbitr_*` поверх того же CLI (v1.1.0) |
| `arbitr_mcp_smoke.py` | smoke-тест MCP: initialize → tools/list (эталон) → tools/call arbitr_doctor |
| `arbitr_watch.py` | сторож: эталон версий JS-бандлов и эндпоинтов, сравнение, cron-уведомления |
| `cdp.py` / `cdp_daemon.py` | постоянный CDP-мост к Chrome пользователя |
| `collect.py` | массовый сбор актов из КАД (по скиллу `kad-arbitr`) |

### 5.1 Сторож интерфейсов (`arbitr_watch.py`)

- Забирает HTML `/` и `/Claim` каждого портала через ту же вкладку (fetch с credentials),
  извлекает `<script src>` и скачивает бандлы; считает sha256 каждого и собирает множество
  эндпоинтов `MyArbitr/*`, `Kad/*`, `Ras/*`, `Rad/*`, `Guard/*`, `Recess/*`, `Warrant/*`, …
- Эталон — `arbitr_watch_state.json` (рядом со скриптом): `pages` (имя → список бандлов),
  `bundles` (имя → sha256), `endpoints` (отсортированный список).
- Сравнение сообщает: смена имён бандлов (новая версия `common.<ts>.js`), изменение содержимого
  одноимённого бандла, новые/исчезнувшие эндпоинты, ошибки сбора (403 и т. п.).
- `--update` — перезаписать эталон; `--quiet` (включается сам в cron, когда stdout не TTY) —
  молчать, если изменений нет; выход 1 при изменениях (сигнал для cron-алерта).
- В Hermes стоит cron: пн 11:30, `no_agent`, deliver origin → приходит сообщение только при
  изменениях.

### 5.2 MCP-сервер (`arbitr_mcp.py`)

- stdio-транспорт, построчный JSON-RPC 2.0: `initialize` (protocolVersion 2024-11-05),
  `tools/list`, `tools/call`, `ping`; нотификации без ответа.
- Описания инструментов и ответы — **UTF-8** (`sys.stdout.reconfigure(encoding="utf-8")`):
  без этого на Windows MCP-клиент получает кракозябры.
- Инструменты (25): `arbitr_doctor`, `arbitr_my_whoami/claims/claim/courts/types/new/fill/attach/
  add_doc/appendix/rm_doc/preflight/open/delete/warrants`, `arbitr_ras_search/doc`,
  `arbitr_kad_search/card/docs/doc`, `arbitr_guard_list`, `arbitr_rad_search`, `arbitr_recess`.
- Подключается в `config.yaml` (`mcp_servers.arbitr`: command — python, args — `arbitr_mcp.py`),
  в каталоге инструментов Hermes виден как `mcp__arbitr__<имя>`.
- Захват stdout: CLI-функции печатают, поэтому вызов обёрнут в `redirect_stdout(io.StringIO())`.
- **Guard черновика** (`_require_draft` в CLI): `fill/attach/add-doc/appendix/rm-doc` отказывают,
  если `State ≠ Draft` — правка отправленного запрещена и в CLI, и в MCP.
- `serverInfo.version` — 1.1.0 (поднимать при изменении состава инструментов).
- Smoke-тест — `arbitr_mcp_smoke.py`: `initialize` → `tools/list` (эталон `EXPECTED_TOOLS`) →
  `tools/call arbitr_doctor`; запускать после каждой правки; печатает PASS/FAIL.

## 6. Обработка ошибок

| Симптом | Что делать |
|---|---|
| `CDP-мост не отвечает` | `python cdp.py start` (одно подтверждение Chrome) |
| `HTTP 500 «Ведутся технические работы»` | не хватает полей в теле — см. формат выше |
| `403` / `Pravocaptcha` | пауза, пользователь вводит капчу; не повторять в цикле |
| `пустой ответ страницы` | вкладка не загружена / занята — открыть вкладку портала |
| `TS перерисовка после stepIndex` | вызвать `MyArbitr.router.tab(model.getTabViews())` |
