|Estado| Mensaje | Descripción |
| ------ | ------ | ------ |
|Limite de tiempo| "Emergencia&&LimiteDeTiempo&&0&&hora(hh:mm)&&Emisor" |El mensaje que se emite en caso de que la puerta se mantenga abierta mas alla del limite de tiempo. En el mensaje se utiliza de separador "&&" el cual determina prioridad, identificación y hora de emision|
|Presencia| "Información&&Presencia&&1&&hora(hh:mm)&&emisor" | Informa si hay presencia frente al dispositivo en horas no permitidas. En el mensaje se utiliza de separador "&&" el cual determina prioridad, identificación y hora de emision |
|Numero de intentos|"Información&&Intentos&&2&&hora(hh:mm)&&Emisor" | Informa si se excedio el limite de intentos de pertura, y bloquea temporalmente el sistema. En el mensaje se utiliza de separador "&&" el cual determina prioridad, identificación y hora de emision |
|Apertura Forzda| "Emergencia&&Forzada&&3&&hora(hh:mm)&&Emisor" | Alerta al propietario y a administración sobre la apertura forzda. En el mensaje se utiliza de separador "&&" el cual determina prioridad, identificación y hora de emision|
