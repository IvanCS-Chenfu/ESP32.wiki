# HABLANDO DE API-REST
## 1. ¿Que es?
API-REST es un proceso para realizar peticiones a un servidor web y obtener y/o subir datos a él. En este tutorial veremos las peticiones tipo GET (obtener datos del servidor) y peticiones tipo POST (subir datos al servidor).

```mermaid
flowchart LR
   ESP1 -- Petición POST--> Servidor
   ESP2 -- Petición GET--> Servidor
   Servidor-- Respuesta--> ESP2
```

## 2. Programación
El código que comentaremos es el obtenido al pulsar [este enlace](https://github.com/IvanCS-Chenfu/ESP32/blob/main/API-REST/Peticiones_GET_POST/Peticiones_GET_POST.ino)
Utilizaremos siempre estas dos librerías
```c
#include <WiFi.h>
#include <HTTPClient.h>
```

### 2.1. Común
Para el uso de API-REST y acceder a un servidor web, lo primero que deberemos hacer es conectarnos a internet. Para conseguirlo está la explicación completa en [este enlace](https://github.com/IvanCS-Chenfu/ESP32/wiki/WIFI).

### 2.2. GET
### 2.3. POST