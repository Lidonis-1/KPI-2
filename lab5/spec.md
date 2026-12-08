### Підхід:

Components diagram побудована за приницпом вертикольних модулів. напрям абстракції в середині packeges `Controller -> service -> Repository` зверху донизу.
Така форма діаграми компонентів була обрана через кращу читабельність

## Перелік елементів діаграми з їх розташуванням в файлах і system boundery

### актори:

- user

### зовнішні модулі:

- auth provider - зовнішній модуль що відповідає за надання регестраційних данних для sign with google
- payment processor - зовнішній модуль що відповідаєє за надання банковіськийх послуг (банківська система)
- media storage - зовнішній модуль що усоблює систему надання потоку медіа файлів ззовні платформи

### внутрішні модулі (in platform system):

- web UI - інтерфейс користувача
- api gateaway - роутер api
- backend (component):
  - identety (package):
    - auth & Profile controller - валідація вхіднийх данних і відіслання далі до auth service для обробки запиту
    - auth service - логіка автентифікації залучаючи можливість авторизуватись за допомогою sign with google залучаюси identety provider
    - user repository - логіка збергіання данних в базі данних використовучи ORM
  - stream and chat (package):
    - stream and chat controller - валідація вхіднийх данних і відіслання далі до stream and chat service для обробки запиту
    - stream and chat service - логіка обробки отриманих данних від media servise , відсилання стріма в UI готового стріму, ініціації початку логіки оплати підписки в системі
    - stream repository - логіка збергіання данних в базі данних використовучи ORM
  - billing (package):
    - billing controller - валідація вхіднийх данних і відіслання далі до billing service для обробки запиту
    - billing controller - котроллер взаємодії з зовнішнім модулем payment processor що передбачає отримання та відсилання відповідних данних транзакцій користувача
    - billing service - логіка опрацювання білінгового запиту
    - billing repository - логіка збергіання данних в базі данних використовучи ORM
  - media (package):
    - media controller - валідація вхіднийх данних і відіслання далі до media service для обробки запиту
    - media service - опрацювання media стріму з подальшим перенаправленням до stream and chat service
    - media repository - логіка збергіання данних в базі данних використовучи ORM
- db (component):
  - user (частина db) - схема бд що відповідає за збереження персональних данних користувача включаючи параметри налаштувань
  - stream (частина db) - схема бд що відповідає за збереження параметрів стріма, історії чату
  - billing (частина db) - схема бд що відповідає за збереження параметрів транзакцій
  - media (частина db) - схема бд що відповідає за збереження медіа файлів на платформі

## декларативний опис в plantUML

@startuml
' Діаграма компонентів: стрімінгова платформа (варіант B, вертикальні модулі)
' За діаграмою v4.0. Одруківки виправлено, зміст не змінювався.
skinparam componentStyle uml2
skinparam linetype ortho
skinparam nodesep 40
skinparam ranksep 50
skinparam defaultTextAlignment center

actor "user" as User

rectangle "System" as SYS {

component "Web UI (браузер)\naccount page, checkout page" as UI

component "backend" as BE {
portin "http in" as pHttp
portout "web socket out" as pWs
portin "webhook in" as pWh
portout "PSP out" as pPsp
portout "OIDC out" as pOidc
portout "Media out" as pMedia
portout "SQL out" as pSqlI
portout "SQL out" as pSqlS
portout "SQL out" as pSqlB
portout "SQL out" as pSqlM

    component "api gateway" as GW

    package "identity" as PI {
      component "auth & profile Controller" as AC
      component "Auth service"              as AS
      component "user repository"           as UR
    }

    package "stream and chat" as PS {
      component "stream and chat Controller" as SC
      component "stream and chat service"    as SS
      component "stream/chat repository"     as SR
    }

    package "billing" as PB {
      component "billing Controller" as BC
      component "webhook Controller" as WC
      component "billing service"    as BS
      component "billing repository" as BR
    }

    package "media" as PM {
      component "media Controller" as MC
      component "media service"    as MS
      component "media repository" as MR
    }

}

package "db" as DB {
database "schema identity" as DBI
database "schema stream" as DBS
database "schema billing" as DBB
database "schema media" as DBM
}
}

component "identity provider" <<external>> as IdP
component "payment processor" <<external>> as PP
component "media provider" <<external>> as MP

' ---------- інтерфейси ----------
interface "Web api" as IWeb
interface "stream" as IStream
interface "auth api" as IAuthApi
interface "stream api" as IStreamApi
interface "billing api" as IBillingApi
interface "media api" as IMediaApi
interface "auth" as IAuth
interface "role context" as IRole
interface "substatus" as ISub
interface "media ingest" as IIngest
interface "media upload" as IUpload
interface "payment API" as IPay
interface "webhook" as IWh
interface "OIDC" as IOidc
interface "media stream api" as IMStream
interface "sql" as ISqlI
interface "sql" as ISqlS
interface "sql" as ISqlB
interface "sql" as ISqlM

' ---------- користувач і Web UI ----------
User --> UI

UI -down-( IWeb
pHttp -up-() IWeb
pHttp --> GW

UI -down-( IStream
pWs -up-() IStream
SS --> pWs

' ---------- api gateway -> модулі ----------
GW -down-( IAuthApi
AC -up-() IAuthApi
GW -down-( IStreamApi
SC -up-() IStreamApi
GW -down-( IBillingApi
BC -up-() IBillingApi
GW -down-( IMediaApi
MC -up-() IMediaApi

GW -down-( IAuth
AS -up-() IAuth

' ---------- залежності всередині модулів ----------
AC .down.> AS
AS .down.> UR
SC .down.> SS
SS .down.> SR
BC .down.> BS
WC .down.> BS
BS .down.> BR
MC .down.> MS
MS .down.> MR

' ---------- контракти між модулями ----------
' УВАГА: напрямок ball/socket для role context, media ingest і media upload
' виставлено за припущенням; звірте з вашою діаграмою
AS -right-() IRole
SS -left-( IRole

BS -left-() ISub
SS -right-( ISub

MS -left-() IIngest
SS -right-( IIngest

MS -left-() IUpload
SS -right-( IUpload

' ---------- зовнішні інтеграції ----------
pWh -up-() IWh
PP -down-( IWh
pWh --> WC

PP -down-() IPay
pPsp -up-( IPay
BS --> pPsp

IdP -right-() IOidc
pOidc -left-( IOidc
AS --> pOidc

MP -left-() IMStream
pMedia -right-( IMStream
MS --> pMedia

' ---------- доступ до даних ----------
UR --> pSqlI
SR --> pSqlS
BR --> pSqlB
MR --> pSqlM

pSqlI -down-( ISqlI
DBI -up-() ISqlI
pSqlS -down-( ISqlS
DBS -up-() ISqlS
pSqlB -down-( ISqlB
DBB -up-() ISqlB
pSqlM -down-( ISqlM
DBM -up-() ISqlM

' ---------- підказки розкладки ----------
PI -[hidden]right- PS
PS -[hidden]right- PB
PB -[hidden]right- PM
DBI -[hidden]right- DBS
DBS -[hidden]right- DBB
DBB -[hidden]right- DBM
IdP -[hidden]right- PI

@enduml

## рендер діаграми компонентів в draw.io

![alt text](Діаграма_компонентів_4.0.png)
