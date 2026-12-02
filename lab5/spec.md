### Підхід:

Components diagram побудована за приницпом вертикольних модулів. напрям абстракції в середині packeges `Controller -> service -> Repository` зверху донизу.

## Перелік елементів діаграми з їх розташуванням в файлах і system boundery

### актори:

- user

### зовнішні модулі:

- auth provider
- payment processor
- media storage

### внутрішні модулі (in platform system):

- web UI - інтерфейс користувача
- api gateaway
- backend (boundery):
  - identety (package):
    - auth & Profile controller
    - auth service
    - user repository
  - stream and chat (package):
    - stream and chat controller
    - stream and chat service
    - stream repository
  - billing (package):
    - billing controller
    - webhook controller
    - billing service
    - billing repository
  - media (package):
    - media controller
    - media service
    - media repository
- db (boundery):
  - user (частина db)
  - stream (частина db)
  - billing (частина db)
  - media (частина db)

![alt text](<діаграма компонентів_.png>)
