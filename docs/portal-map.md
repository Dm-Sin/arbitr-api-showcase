# Карта внутреннего API arbitr.ru

Все пути — относительно `https://<портал>/`. Формат вызова: `POST` + JSON-тело + заголовки
`Content-Type: application/json`, `x-date-format: iso`, `X-Requested-With: XMLHttpRequest`
(иначе — как указано). Ответ: `{"Result": …, "Success": true}`.
Карта восстановлена из `common.js` (объекты `Config.MyArbitr.services`, `Config.Guard.services`,
`Config.Warrant.services` и т. д.) — имена методов клиента оставлены как в SPA.

## my.arbitr.ru — заявки и подача

| Метод SPA | Путь | Назначение |
|---|---|---|
| getClaims | `MyArbitr/GetUserRecourses` | «Мои дела»: список обращений (`count`, `page`, `stateFilter`, `typeFilter`, `orderBy`) |
| getClaim | `MyArbitr/GetClaim` | обращение целиком (`claimId`, `withCaseSides`) |
| saveClaim | `MyArbitr/SaveClaim` | создать/сохранить черновик |
| removeClaim / deleteClaim | `MyArbitr/DeleteClaim` | удалить обращение |
| getRecourseTypes | `MyArbitr/GetRecourseTypes` | виды обращений (≈111, с подтипами) |
| getCourts | `MyArbitr/Courts` | суды (уровень, тег, название) |
| getCaseInfo | `MyArbitr/GetCaseInfo` | дело по номеру (`number`, `recourseTypeTag`, `recourseSubType`, `withSides`) |
| getCaseNumbers | `Suggest/CaseNum` | саджест номеров дел |
| getClaimSidesSuggest | `Suggest/GetSidesByName` | саджест участников |
| getSidesInfo / getSideInfo | `MyArbitr/GetSidesInfo`, `MyArbitr/GetSideInfo` | участники |
| getSideInfoByInnOgrn | `MyArbitr/GetSideInfoByInnOgrn` | участник по ИНН/ОГРН (`inn`/`ogrn`, `_PersonType`, `_ParticipantCategoryId`, `formVersion`) |
| getSideCategories | `MyArbitr/GetParticipantCategories` | категории участников (Истец/Ответчик… и допустимые PersonType) |
| getOrganizationForms | `MyArbitr/GetOrganizationForms` | организационно-правовые формы |
| getDeclarerTypes / getBankruptRespondentTypes | `MyArbitr/GetDeclarerTypes`, `MyArbitr/GetBankruptRespondentTypes` | типы заявителей (банкротство) |
| getPersDocumentTypes | `MyArbitr/GetPersDocumentTypes` | виды документов физлица |
| getBaseRecoveryTypes | `MyArbitr/GetBaseRecoveryTypes` | основания (пересмотр) |
| getCaseIncomingNumbers | `MyArbitr/GetCaseIncomingNum` | входящие номера |
| getRecourseAttachmentTypes | `MyArbitr/GetRecourseAttachmentTypes` | типы приложений |
| saveAttachment / deleteAttachment | `MyArbitr/SaveAttachment`, `MyArbitr/DeleteAttachment` | добавить/удалить документ (вложение) в обращении |
| saveFile | `MyArbitr/SaveFileContent` | multipart-загрузка файла (`attFileName`, `fileType`, `sortIndex`) |
| removeFile | `MyArbitr/DeleteFile` | удалить файл |
| checkSignatureStatus | `MyArbitr/CheckSignatureStatus` | статус подписи |
| saveESign / saveBase64ESign | `MyArbitr/SaveESFile`, `MyArbitr/SaveBase64ESFile` | приложить файл подписи |
| sendSignedFile | `MyArbitr/AddFile` | финальная отправка (НЕ вызывать — кнопка пользователя) |
| sendClaimCopy | `MyArbitr/SendRecourseCopy` | копия обращения |
| setClaimState / setClaimStateAndNumber / setClaimStateReject | `MyArbitr/SetRecourseState` | статус обращения |
| setClaimNumber | `MyArbitr/SetNewNumber` | новый номер |
| changeClaimNumber | `MyArbitr/RenameCaseNum` | переименовать номер дела |
| cancelClaimRegistration | `MyArbitr/CancelRegistration` | отмена регистрации |
| checkCancelClaimRegistration | `MyArbitr/CheckCencelRecourse` | проверка отмены |
| checkClaimDuplicate | `MyArbitr/CheckDuplicate` | проверка дубля |
| getClaimDocuments | `MyArbitr/GetCaseAppealDocuments` | документы дела (для отзыва/жалобы) |
| getClaimSessions | `MyArbitr/GetCaseSessions` | заседания дела |
| getVksSessions | `MyArbitr/GetCaseJudgeAndSessionInfo` | данные для онлайн-заседания |
| approveClaim / refuseClaim | `MyArbitr/SetPetitionState` | решение по ходатайству |
| approveVksClaim / refuseVksClaim / getVksSessionDuplicates | `MyArbitr/SetVksPetitionState`, `MyArbitr/CheckVksPetitionState` | ВКС-ходатайства |
| getRegistryList / getRegistryListFile | `MyArbitr/GetRegistryList`, `MyArbitr/GetRegistryListFile` | реестры |
| getAdmins / setAdminRight / findUsers | `MyArbitr/GetAdmins`, `MyArbitr/SetAdminRight`, `MyArbitr/FindUsers` | администрирование |
| getWorkStaistics / recheckSignature | `MyArbitr/GetWorkStaistics`, `MyArbitr/RecheckSignature` | статистика/подписи |
| saveLiabilities / getLiabilities | `MyArbitr/SaveLiabilities`, `MyArbitr/GetLiabilities` | банкротные обязательства |
| getUserStatistics | `MyArbitr/GetUserStat` | статистика пользователя |
| getClaimsByCourt | `MyArbitr/GetAllRecourses` | все обращения (админ) |
| setPrintServicesInfo | `MyArbitr/SetPrintServicesInfo` | печатные сервисы |
| deleteAttachmentFile / restoreAttachmentFile | `MyArbitrAdmin/api/v1/Recourse/DeleteFileFromRecourse`, `…/RestoreFileFromRecourse` | файлы (админ) |

### Учётная запись / профиль

`Account/LogOn`, `Account/LogOff`, `Account/Profile`, `Account/UpdateProfileEx`, `Account/Register`,
`Account/SendValidationEmail`, `Account/SendValidationEmailAdditional`, `Account/SendRestorePasswordMail`,
`Account/SendRestoreAccount`, `Account/DeleteUser`, `/account/esiaauth`.

### Доверенности (Warrant)

`Warrant/GetShortULFNSInfo`, `Warrant/GetShortFLFNSInfo`, `Warrant/GetUserWarrants`,
`Warrant/GetWarrants`, `Warrant/SaveWarrant`, `Warrant/SaveWarrantFile`,
`Warrant/SaveRecallWarrantFile`, `Warrant/DeleteWarrant`, `Warrant/RecallWarrant`,
`Warrant/RecallWarrants`.

### КЛАДР и капча

`Kladr/GetRegions`, `Kladr/GetCities`, `Kladr/GetStreets`, `Kladr/GetHouses`,
`Kladr/GetRegionCode`, `Kladr/GetRegionsByCode`, `Kladr/GetCityByIndex`;
`Recaptcha/GetCaptchaId`, `Recaptcha/GetImage/<id>`, `Recaptcha/GetSound/<id>`,
`Recaptcha/CheckCaptcha`, `Recaptcha/IsNeedShowCaptcha`; `/Wasm/api/v1/wasm.js`, `wasm_bg.wasm`.

## guard.arbitr.ru (и те же пути на my.arbitr.ru)

| Путь | Назначение |
|---|---|
| `Guard/Subscriptions` | подписки (`{"newFirst": true}`) → `Result.UpdatesCount`, `Items[]` |
| `Guard/Subscribe`, `Guard/Unsubscribe` | подписаться/отписаться |
| `Guard/SideResults`, `Guard/CaseResults` | результаты по участнику / делу |
| `Guard/EditComments` | комментарий к подписке |
| `Guard/SubscribeToOriginalAct`, `Guard/AccessToOriginalActs`, `Guard/SigningActs`, `Guard/EditCommentsOriginalAct` | оригиналы судебных актов |
| `Guard/CaseMaterials` | материалы дела |
| `Guard/MigrateAccount`, `Guard/ChechMigratedStatus` | миграция аккаунта |

## kad.arbitr.ru

| Путь | Назначение |
|---|---|
| `Kad/SearchInstances` | поиск дел → HTML-таблица строк; **`Count < 25` → 200 и 0 дел** (нужно ≥ 25); `CaseType` не слать |
| `Kad/CaseDocumentsPage?caseId=&page=&perPage=` | документы электронного дела (JSON) |
| `Kad/Card/<uuid>`, `Kad/FullCard/<uuid>`, `PrintCard/<uuid>` | карточка дела (HTML) |
| `Kad/SideDocuments`, `Kad/InstanceDocuments`, `Kad/InstanceDocumentsPage`, `Kad/CaseSidesPage` | документы стороны/инстанции |
| `Kad/SessionProtocols` | протоколы/аудио заседаний |
| `Kad/DocumentChain`, `Kad/MissingCase`, `Kad/Pdf`, `Kad/GetCaseCourts`, `Kad/GetEProductionCourts` | связки, суды, PDF |
| `Kad/GetAppealReceivedFromTypes`, `Kad/GetAppealReceivedToTypes` | типы поступления жалоб |
| `/Document/Pdf/<case>/<doc>/<file>?isAddStamp=True`, `/Document/Original/…` | скачать судебный акт (челлендж) |

## ras.arbitr.ru

| Путь | Назначение |
|---|---|
| `Ras/Search` | поиск судебных актов (JSON, форматы — в `architecture.md`) |
| `Ras/HtmlDocument/<id>` | текст судебного акта (form-urlencoded, `hilightText`) |

## rad.arbitr.ru

| Путь | Назначение |
|---|---|
| `Rad/TimetableMonth`, `Rad/TimetableDay` | расписание заседаний (JSON) |
| `Rad/Calendar`, `Rad/CalendarCheck` | выгрузка календаря (ICS?) |
| `Rad/Search` | веб-страница поиска |

## recess.arbitr.ru

| Путь | Назначение |
|---|---|
| `Recess/GetSessionPauses?Court=<тег>` | перерывы в заседаниях (JSON) |

## Общие/служебные

`Service/ServiceStatus`, `Schedule/ResolutionTypes`, `Schedule/CaseSessions`, `Schedule/CancelSession`,
`Schedule/UpdateSession`, `Schedule/SetSessionsOrder`, `Schedule/ClearCache`, `Schedule/ConfirmSubscription`,
`Case/Finalacts`, `Case/SessionState`, `Presidium/*` (календарь ВАС-онлайн: `PresidiumMonths`,
`Sessions`, `CurrentState`, `GetSuggest`, `StartPause`, `FinishPause`, `RequestCode`, `ConfirmPhone`,
`Subscribe`, `Unsubscribe`, `CheckSubscription`, `ChangePresidingJudge`, `RenameSide`, `SendOrderOfDay`,
`DeleteSessionById`, `UpdatePlenarySession`, `UpdatePresidiumSession`),
`/ms/VksSession/Vks/api/v5/CreateServer|GetServer|DeleteServer` (ВКС),
`/PersonalArea/api/v1/PersonalDocs/GetUserPassport|SaveUserPassport|GetUserEducation|SaveUserEducation|DeleteUserPassport|DeleteUserEducation`.
