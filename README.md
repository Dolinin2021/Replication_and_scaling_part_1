# Репликация и масштабирование. Часть 1
## Задание 1
**Главное отличие** между режимами репликации *Master-Slave* и *Master-Master* заключается в **распределении ролей:** в *Master-Slave* только один сервер принимает **изменения (запись)**, а остальные лишь копируют их и отдают на **чтение**, тогда как в *Master-Master* все участвующие серверы равноправны и могут одновременно принимать как запросы на **запись**, так и на **чтение**.

## Задание 2
Скриншот *конфигурации контейнеров*:

<img width="1919" height="1079" alt="изображение" src="https://github.com/user-attachments/assets/c05c0fb5-accc-43f5-9f18-f8546f2605b3" />

Проверка *статуса репликации* на Master:

<img width="1165" height="89" alt="изображение" src="https://github.com/user-attachments/assets/1eb325cc-458a-48d6-bab6-293f11dcd02a" />

 Проверка *режима работы* серверов:

 <img width="990" height="101" alt="изображение" src="https://github.com/user-attachments/assets/8db3f3a7-08f8-4aa8-846a-5feb1567dfe2" />

Проверка *передачи* данных и *запрета записи* на Slave:

<img width="1619" height="220" alt="изображение" src="https://github.com/user-attachments/assets/e51866d8-c9f1-46b5-94d9-34b2bc9e69fe" />
