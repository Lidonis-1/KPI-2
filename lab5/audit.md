## Межі системи:

| перевірка                                   | результат                                             |
| ------------------------------------------- | ----------------------------------------------------- |
| зовнішні модулі поза рамкою platform system | +                                                     |
| чітко розділений backend, db та webUI       | - (треба було внести api gateway в компонент бекенду) |

## трасування компонентів

| компонент                  | вимоги | use case | ER                                                            | результат |
| -------------------------- | ------ | -------- | ------------------------------------------------------------- | --------- |
| webUI                      |        |          |                                                               |           |
| api gateway                |        |          |                                                               |           |
| auth & Profile controller  |        |          |                                                               |           |
| auth service               |        |          |                                                               |           |
| user repository            |        |          |                                                               |           |
| stream and chat controller |        |          |                                                               |           |
| stream and chat service    |        |          |                                                               |           |
| stream repository          |        |          |                                                               |           |
| billing controller         |        |          |                                                               |           |
| billing controller         |        |          |                                                               |           |
| billing service            |        |          |                                                               |           |
| billing repository         |        |          |                                                               |           |
| media controller           |        |          |                                                               |           |
| media service              |        |          |                                                               |           |
| media repository           |        |          |                                                               |           |
| auth provider              |        |          |                                                               |           |
| payment processor          |        |          |                                                               |           |
| media storage              |        |          |                                                               |           |
| user,stream,billing,media  |        |          | user, stream + chat + message, subscription, video відповідно | +         |

Інтерфейси і порти :

## інтерфейси і порти

| компонент                                    | порт\ інтерфейс | вимоги | результат |
| -------------------------------------------- | --------------- | ------ | --------- |
| auth api ,stream api, billing api, media api | інтерфейс       |        |           |
| auth                                         | інтерфейс       |        |           |
| role context                                 | інтерфейс       |        |           |
| substatus                                    | інтерфейс       |        |           |
| media ingest                                 | інтерфейс       |        |           |
| webhook                                      | інтерфейс       |        |           |
| payment API                                  | інтерфейс       |        |           |
| OIDC out                                     | порт            |        |           |
| http in                                      | порт            |        |           |
| webhook in                                   | порт            |        |           |
| PSP out                                      | порт            |        |           |
| media out                                    | порт            |        |           |
