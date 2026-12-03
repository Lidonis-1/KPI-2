# Activity diagram: керування станом стріма (початок,налаштування, завершення)

### Причина вибору такого типу діаграми

демонструє в повній мірі покрокові дії системи і актора в межах системи для використання одного з основних і складних функцій платформи - запуск стріму без зайвої логіки поза межами системи

### сутності які залучені в activity діаграмі:

- streamer
- stream service
- media service

### декларативний опис Activity diagram (plantUML):

@startuml
title stream setup

skinparam shadowing false
skinparam ConditionStyle InsideDiamond
skinparam ConditionEndStyle diamond
skinparam ArrowColor black
skinparam ActivityBackgroundColor white
skinparam ActivityBorderColor black
skinparam ActivityDiamondBackgroundColor white
skinparam ActivityDiamondBorderColor black
skinparam ActivityBarColor black
skinparam swimlaneBorderColor black
skinparam swimlaneBorderThickness 1

|Streamer|
start
:ініціація початку трансляції;

|stream service|
if (активна трансляція відсутня?) then (Ні)
:повідомити про наявну активну трансляцію;
stop
endif
:надання форми початкових налаштувань;

|stream service|
repeat
|Streamer|
:задання початкового налаштування;
|stream service|
:перевірка заданих параметрів;
if (дані відповідають можливому діапазону?) then (Ні)
:повернути повідомлення про помилку вхідних даних;
endif
repeat while (повторити задання налаштувань?) is (Так)

|stream service|
:перевести стрім у стан підготовки;
fork
:створити активну сесію;
fork again
|media service|
:ініціалізувати джерело медіа потоку та перевірити його;
end fork

|stream service|
if (потік готовий до ефіру?) then (Ні)
:закрити активну сесію;
:повідомити користувача про помилку;
stop
endif

:перевести стрім в стан "в ефірі";
:надання можливості користувачу керувати стрімом;

|stream service|
repeat
|Streamer|
:керування стрімом;
:запуск оновлення даних стріма;
|stream service|
if (були змінені налаштування стріма?) then (Так)
:валідувати введені параметри;
if (були змінені джерела медіа потоку?) then (Так)
|media service|
:застосувати нові параметри потоку;
|stream service|
endif
:оновити дані стріма згідно змінених параметрів;
endif
repeat while (продовжити керування стрімом?) is (Так)

|stream service|
:перевести в стан завершення;

|media service|
:зупинити прийом потоку з джерела медіа;

|stream service|
if (вказано потребу зберегти запис стріма?) then (Так)
|media service|
:сформувати VOD-запис;
|stream service|
:зберегти запис в профілі користувача;
endif

:закрити сесію та перевести трансляцію в стан "завершено";
:підтвердження завершення трансляції;

|Streamer|
:підтвердження завершення трансляції;
stop

@enduml

### Activity diagram рендер(draw.io):

![alt text](image-1.png)
