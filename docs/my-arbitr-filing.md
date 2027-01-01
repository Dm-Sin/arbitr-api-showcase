# Мой Арбитр: мастер подачи документов (Claim) изнутри

Страница подачи — `https://my.arbitr.ru/Claim#<раздел>`. Это Backbone-приложение: модель
`MyArbitr.get('Control').view.model` хранит черновик, вьюхи рисуют шаги, `saveClaim()` сохраняет
черновик на сервере.

## Разделы (`#hash`)

`claim` (иск), `appeal`, `cassation`, `supervisory`, `restatement`, `compensation`,
`counter`, `intervention`, `review` (отзыв), `petition` (заявления и ходатайства),
`petition_vs` (ВС РФ), `onlinesession`, `bankrupt`, `person_bankrupt`, `insolvency`,
`person_insolvency`, `creditors`, `person_creditors`, `commissioner`, `procedures`, `arbitrary`
(иные документы/банкротные).

Каждый раздел — своя ветка видов обращений: `dictionaries.recourses` даёт `name` (префикс `Tag`).
Например `claim` → `Claim…` (22 вида: `Claim` — исковое заявление ст. 125 АПК, `Claim1` — с
обеспечением, `Claim229` — судебный приказ, …), `petition` → `Petition…` (14 типов, у части
есть подтипы `SubTypes`), `arbitrary` → `BankruptMore…`.

## Шаги

| Раздел | tabs (модель) |
|---|---|
| `claim` | `subtype → plaintiffs → defendants → courts → attachments` |
| `appeal` / `cassation` | `subtype → plaintiffParticipants → documents → courts → attachments` |
| `review` | `subtype → plaintiffParticipants → primary_and_other_documents → attachments` |
| `petition` | `subtype → plaintiffParticipants → courts → attachments` |
| `arbitrary` | `subtype → plaintiffParticipants → courts → attachments` |

- Кнопки управления: `.js-control-button--next` (Далее), `--back`, `--save` (Сохранить),
  `.js-control-send_button` (Отправить — нажимает только пользователь).
- **Переключение шага:** `m.set('stepIndex', N)` меняет модель, но DOM сам не перерисуется —
  после этого звать `MyArbitr.router.tab(m.getTabViews())`.
- Тип обращения: либо клик по `.js-claim_subtype_list-item .ui-radio` / `.js-claim_subtype_list-subitem .ui-radio`
  (в `value` — JSON вида), либо напрямую `m.set({RecourseType: <объект>, RecourseSubtype: <объект>})`.
  Объект вида — из `m.claimTypes.toJSON()` без тяжёлых полей (`SubTypes`, `Attachments`,
  `*AttachmentTypes`, `CustomFields`, `Data`); для раздела `claim` добавляется `IsClaim: true`.
- Поиск дела: левая панель (`#claim_search`), поле `.js-textbox--number` → `m.getCaseInfo({number})`.

## Модель Claim (defaults)

```
Id, CaseId, CaseNumber, CourtTag, RecommendedCourtTag, CourtName,
FinalCourtTag, FinalCourtName, State: 'Draft',
RecourseType, RecourseSubtype, Sides[], CustomFields, Documents[], InstanceId,
DocumentsComment, Attachments[], FormVersion,
stepIndex, prevStepIndex, sideIndex, plaintiffIndex, defendantIndex,
creditorIndex, debtorIndex, inventorySectionIndex, attachmentIndex
```

`defaultSide()` — `{SideType: 0, Addresses: [AddressType 0/1/2, Country: 'Российская Федерация'],
PersonType: -1, DeclarerTypeId, OrgFormId, ParticipantCategoryId, IsSelected, IsDeclarer, WarrantId}`.

`saveClaim()` перед отправкой нормализует: `CustomFields` → JSON-строки; стороны —
`PersonType` (число), `Name` для физлиц из ФИО, `Addresses = union(Addresses, OtherAddresses)`
(пустые отбрасываются, `AddressType: 3`), `House` с литерой через `/`, `index` в `CustomFields`,
`PersDocumentTypeName`, `Gender`; `Documents` — только `IsSelected`; `Attachments[].CustomFields` →
JSON-строка; у `isMain`-вложения `IncomingNum` поднимается в корень.

## Создание черновика (что делает `my new`)

1. Новая вкладка `https://my.arbitr.ru/Claim#<раздел>`, ждём инициализацию: модель с `Id === null`,
   `stepIndex === 0`, загружен `claimTypes`.
2. Выбрать вид (`--type` — название/тег/Id; если у типа есть подтипы — обязателен подвид).
3. `m.addPlaintiff()` — истец по умолчанию (физлицо из профиля ЕСИА: ФИО, телефон, e-mail).
4. `m.saveClaim(cb)` → `POST MyArbitr/SaveClaim` → в ответе `Result.Id` (uuid) — черновик создан.

Тело `SaveClaim` (сокращённо): `Id: null, State: 'Draft', RecourseType: {…}, RecourseSubtype: null,
Sides: [{SideType: 0, IsDeclarer: true, FirstName, LastName, MiddleName, Phone, EMail, …}],
Attachments: [], FormVersion: 1, AwarenessElForm: false, CustomFields: null, Documents: []`.

## Заполнение (`my fill`)

| Что | Как | Подводные камни |
|---|---|---|
| **Дело** | `m.getCaseInfo({number})` → `POST MyArbitr/GetCaseInfo {number, recourseTypeTag, recourseSubType, withSides:false}` → `Result: {Id, Number, CourtTag, CourtId, Sides, Documents, Courts[], CaseType, AllNumbers}` | обработчик **сбрасывает** `Sides: []`, `CourtTag: null`, `CaseId`, `CaseCourtId` → после дела заново добавить истца (`addPlaintiff()`) и выбрать суд |
| **Суд** | `m.set({CourtTag: tag})` → `saveClaim()` (сервер вернёт `CourtName`) | тег из `MyArbitr/Courts` (`MSK`, `9AAS`, `VS`, …) или из `caseInfo.Courts` |
| **Ответчик** | `addDefendant()` → `GetSideInfoByInnOgrn {inn, formVersion, _PersonType: 7, _ParticipantCategoryId}` → перенести поля | `PersonType` в модели — категорийный: `0` физлицо, `1` ИП, `4` инорг, `7` юрлицо (не `2` из ответа ФНС); `ParticipantCategoryId` — из `m.sideCategories` («Ответчик»); при `IsFNSData` сервер сам добавляет вложение «Выписка ФНС …» |
| **Истец** | `addPlaintiff()` (по умолчанию — пользователь) или так же по ИНН | |
| **Сохранение** | `saveClaim(cb)` | после сохранения модель перечитывает `Result` (стороны, суд, документы) |

## Документы и файлы (`my attach`, `my appendix`, `my add-doc`)

- Шаг «Документы»: `m.set('stepIndex', tabs.indexOf('attachments')); MyArbitr.router.tab(m.getTabViews())`.
- На шаге — формы `<form data-type="0|1|2" data-sort="N">` с `input.js-file`:
  `0` — основной документ PDF (`js-file--pdf`), `1` — основной DOC (`js-file--doc`),
  `2` — приложение (`js-file--pdf js-file--appendix`). Скрытые поля `attId`/`recId` — id вложения и обращения.
- Загрузка: `DOM.setFileInputFiles` на нужный input → страница сама шлёт multipart
  `POST MyArbitr/SaveFileContent` (`attFileName`, `fileType`, `sortIndex` + файл) → `SaveAttachment`
  → вложение с `Files[]` появляется в модели (и на сервере — в `GetClaim`).
- **Приложение к документу** (кнопка «Добавить приложение» — сразу после блока «Текстовая копия
  документа»): это НЕ новое вложение, а файл к активному документу — форма `data-type="2"` с
  `input.js-file--pdf.js-file--appendix`, скрытое `attId` = активное вложение. Достаточно
  `DOM.setFileInputFiles` на `input.js-file--appendix`: файл попадает в `Attachments[].Files`
  того же вложения. Так прикладывают все приложения (доверенность, копии жалобы/ходатайств…),
  по одному файлу на приложение.
- **Отдельный документ** (кнопка «Добавить документ»): `m.saveAttachment({Id: <тип из PossibleAttachmentTypes>})`
  → `POST MyArbitr/SaveAttachment {RecourseId, Type:{Id}}` → новое вложение. **Между
  `saveAttachment` и загрузкой файла обязателен `saveClaim()`** — иначе `SaveFileContent` создаст
  второе вложение того же типа, а первое останется пустым (проверено). Затем форма загрузки
  нового вложения (скрытое `attId` = `attachmentIndex`).
- Удаление вложения: `m.deleteAttachment({Id}, cb)` (`MyArbitr/DeleteAttachment`); после — `saveClaim()`.
- Форматы (по официальному порядку): PDF/RTF/DOC/DOCX/XLS/XLSX/ODT — текстовые;
  PDF/JPEG/PNG/TIFF — графические; ≤30 МБ на файл; имя файла должно идентифицировать документ.

## Preflight (контроль перед «Отправить»)

`my preflight <id>` — только чтение: состояние (`Draft`), вид обращения, суд, дело + производство
(`InstanceNumber`), заявитель, обязательные документы (`RequiredAttachmentTypes`) и наличие в них
файлов, дубли вложений по типу, общее число файлов, есть ли среди файлов доверенность
(+ сколько доверенностей у пользователя в `Warrant/GetUserWarrants`), пометка о подписи КЭП.
Итог — «ГОТОВ К ОТПРАВКЕ» / «НЕ ГОТОВ: N проблем».

## Статусы и сроки

`Draft` (черновик, живёт 30 дней) → `Ready` («в обработке»: ждёт регистрации в суде) →
`Accepted` («зарегистрировано») / `Rejected` («отклонено», причина — `RejectReason`).
Даты — ISO (`x-date-format: iso`).

## Чего клиент НЕ делает

- Не нажимает «Отправить» и не подписывает КЭП: `my open` открывает черновик на шаге «Документы»,
  финальная кнопка — за пользователем. Финальный вызов `MyArbitr/AddFile` (sendSignedFile) не используется.
- Не обходит капчу: `403`/`Pravocaptcha` → остановиться и передать пользователю.
