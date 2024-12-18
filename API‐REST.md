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
Todos los códigos que comentaremos a partir de ahora están subidos en [este directorio](https://github.com/IvanCS-Chenfu/ESP32/blob/main/API-REST/Peticiones_GET_POST/Peticiones_GET_POST.ino)
Utilizaremos siempre estas dos librerías
```ino
#include <WiFi.h>
#include <HTTPClient.h>
```

### 2.1. Común
### 2.2. GET
### 2.3. POST