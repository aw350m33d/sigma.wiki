## Цель

Данная страница определяет некоторые стандартизированные теги, которые могут быть использованы для категоризации Sigma-правил.

## Пространства имён

* attack: Категоризация согласно [MITRE ATT&CK](https://attack.mitre.org)
* car: Ссылка на соответствующий [MITRE Cyber Analytics Repository (CAR)](https://car.mitre.org/)

### Пространство имён: attack

* t*1234*: Ссылается на [техники](https://attack.mitre.org/wiki/All_Techniques)
* g*1234*: Ссылается на [группировки](https://attack.mitre.org/wiki/Groups)
* s*1234*: Ссылается на [приложения](https://attack.mitre.org/wiki/Software)

Тактики:
* initial_access: [Первоначальный Доступ](https://attack.mitre.org/tactics/TA0001/)
* execution: [Выполнение](https://attack.mitre.org/tactics/TA0002/)
* persistence: [Закрепление](https://attack.mitre.org/tactics/TA0003/)
* privilege_escalation: [Повышение привилегий](https://attack.mitre.org/tactics/TA0004/)
* defense_evasion: [Обход Защиты](https://attack.mitre.org/tactics/TA0005/)
* credential_access: [Получение Учётных Данных](https://attack.mitre.org/tactics/TA0006/)
* discovery: [Разведка](https://attack.mitre.org/tactics/TA0007/)
* lateral_movement: [Перемещение Внутри Периметра](https://attack.mitre.org/tactics/TA0008/)
* collection: [Сбор Данных](https://attack.mitre.org/tactics/TA0009/)
* exfiltration: [Эксфильтрация Данных](https://attack.mitre.org/tactics/TA0010/)
* c2: [Управление И Контроль](https://attack.mitre.org/tactics/TA0011/)
* impact: [Воздействие](https://attack.mitre.org/tactics/TA0040/)

### Пространство имён: car

Используйте CAR-теги из [аналитического репозитория](https://car.mitre.org/analytics/) без префикса `CAR-`. Пример тега: `car.2016-04-005`.
