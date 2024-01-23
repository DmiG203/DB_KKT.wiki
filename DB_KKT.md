# Таблицы
## Adds
Адреса. Запрашивать ID адреса через процедуру [GetAddsID](https://github.com/DmiG203/DB_KKT/wiki/DB_KKT#GetAddsID)
* RID
* Adds - Адрес
## Commands
## CommandsRun
## Comments
Комментарии. Запрашивать ID адреса через процедуру [GetCommentID](https://github.com/DmiG203/DB_KKT/wiki/DB_KKT#GetCommentID)
* RID
* TableID    - ID таблицы:
  * 1 - Kkm
  * 2 - Fn
  * 3 - RepReg
  * 4 - PC_Info
  * 5 - BT'
* ItemID     - ID сущности, к которому относится комментарий
* Comment    - Комментарий
* AddDate    - Дата добавления
* UpdateDate - Дата изменения
## Computers
## Fn
* RID				- 
* SN				- Серийный номер
* ModelID			- Модель
* KktID				- ID ККМ
* Source			- Источник добавления/обвновления записи
* Status			- Статус ФН
	 * 0 - новая
	 * 1 - в работе
	 * 2 - архив закрыт
	 * 3 - сломан
	 * 4 - выведен из реестра ФН'
* DateExpired		- Срок действия ФН
* FreeReg			- Остаток регистраций
* LastDocNum		- Номер последнего документа (не обновляется) 
* LastDocDate		- Дата последнего документа (не обновляется) 
* UnconfirmedDoc	- Количество неотправленных документов  (не обновляется)
* Deleted			- Признак удаления записи
* AddDate			- Дата добавления
* UpdateDate		- Дата изменения
## FnDocs
## FnModel
## FNSData
## Kkm
## Kkm_Lic
## Kkm_Lic_Type
## KkmModel
## KkmNotUse
## KkmSettings
## LocKkm
## Logs
## Org
## Org_City
## RegCheck
## RepReg
## RepType
## TextTable

## BT_Detect
## BT_Driver_Info
## BT_Notes
## BT_Program_Info
## BT_Software_Info
## BT_Status
## Cinema_External_Run_Logs
## Info_CPU
## Kiosk_GUID_Devices
## PC_Baseboard_Info
## PC_Hardware_Info
## PC_Hdd_Info
## PC_Info
## PC_Manufacturer_Info
## PC_OS_Info
## Premiera_Config
## Premiera_Logging_Types
## Statuses
## WinSAT
## WinSAT_Params
## Xml_Files

# Вьюшки
## GetFnList
## GetKkmLic
## GetKkmList
## GetLocKKM
## View_Logs
## View_RepReg
## ViewCommandsRun
## ViewDocHistory
## ViewUnconfirmedDoc
## ViewUnconfirmedDocHistory

## GetBTCurrentInfo
## GetPCCurrentInfo
## view_external_logs
## ViewExternalLogLEvel
## ViewExternalLogsServerList
## ViewKiosDevicesOn
## ViewServersSN
## ViewWinSATResultParams
## ViewuUnusedTerminalsForMoreThan14Days

# Процедуры
## AddFn
## AddKKM
## AddRepReg
## GetAddsID
Возвращает ID (@addsID) адреса (@adds) из таблицы [Adds](https://github.com/DmiG203/DB_KKT/wiki/DB_KKT#adds). Добавляет адрес в таблицу, если такого не нашлось.
* @adds nvarchar(MAX)
* @addsID int output
## GetCashSettings
## GetCommandRun
## GetCommentID
Возвращает ID (@CommentID) комментария (@Comment) из таблицы [Comments](https://github.com/DmiG203/DB_KKT/wiki/DB_KKT#Comments). Добавляет комментарий в таблицу, если такого не нашлось.
* @Comment nvarchar(MAX)
* @CommentID int output
* @TableID int
## GetCompID
Возвращает ID (@CompID) компьютера (@CompName) из таблицы [Computers](https://github.com/DmiG203/DB_KKT/wiki/DB_KKT#Computers). Добавляет компьютер в таблицу, если такого не нашлось. @ShtrihDrvVer, @AtolDrvVer - если передано, и есть необходимость - запись будет обновлена.
* @Action nvarchar(MAX) output - текстовый ответ процедуры
* @CompID int output - id компьютера
* @CompName nvarchar(max) - Имя компьютера
* @OP int (по умолчанию: null) - Номер ОП
* @Source nvarchar(MAX) - Источник записи
* @ShtrihDrvVer nvarchar(max) (по умолчанию: null) - версия драйвера Штрих
* @AtolDrvVer nvarchar(max) (по умолчанию: null) - версия драйвера Атол
@Comment nvarchar(MAX)
@CommentID int output
@TableID int
## GetKKMOFDName
## GetKKMSettings
## GetRnmID
## GetTextID
## GetWorkMode
## SetStatusNotUseKkm
## UpdateRepReg

## AddBankTerminal
## AddDriverBankTerminal
## AddExternalRunLog
## AddHDD
## AddInfoCPU
## AddLogEvent
## AddManuallyBankTerminal
## AddPC
## AddPremieraConfig
## AddWinSAT
## AddXmlFile
## GetBTInstallationDate
## GetCorrectLoggingParams
## GetNeedOfChangePremieraConfig
## GetNeedOfDeleteDSIFiles
## GetNeedOfRunWinSAT
## MoveUnDoc
## SetSuccessOfTheChanges