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
El código que comentaremos es el obtenido al pulsar [este enlace](https://github.com/IvanCS-Chenfu/ESP32/blob/main/API-REST/Peticiones_GET_POST/Peticiones_GET_POST.ino).
Utilizaremos siempre estas dos librerías
```c
#include <WiFi.h>
#include <HTTPClient.h>
```

### 2.1. Común
Para el uso de API-REST y acceder a un servidor web, lo primero que deberemos hacer es conectarnos a internet. Para conseguirlo está la explicación completa en [este enlace](https://github.com/IvanCS-Chenfu/ESP32/wiki/WIFI).

Hablaremos de como realizar la conexión en los siguientes apartados. En dicho apartado hablaremos de los casos que existen cuando hay un error en la conexión.
Aunque nos hayamos conectado a internet, es probable que puedan existir varios errores al intentar realizar una petición a una URL dada. Para ello crearemos la siguiente variable ```int httpResponseCode = -1;```, la cual tendrá un valor positivo si la conexión se ha realizado correctamente.

Al realizar la petición esta variable cambiará a otro valor, pero siempre será negativo cuando exista un error.

```c
  if (http.begin(url))
  { 
    // Las peticiones se hacen aqui

    if (httpResponseCode > 0)
    {
      // Esto ocurre cuando la petición ha sido exitosa
    }
    else
    {
      switch (httpResponseCode)
      {
        case HTTPC_ERROR_CONNECTION_REFUSED:
          Serial.println("Error: Conexión rechazada.");
          break;
        case HTTPC_ERROR_SEND_HEADER_FAILED:
          Serial.println("Error: Fallo al enviar cabeceras.");
          break;
        case HTTPC_ERROR_SEND_PAYLOAD_FAILED:
          Serial.println("Error: Fallo al enviar datos.");
          break;
        case HTTPC_ERROR_NOT_CONNECTED:
          Serial.println("Error: No conectado al servidor.");
          break;
        case HTTPC_ERROR_READ_TIMEOUT:
          Serial.println("Error: Tiempo de espera agotado.");
          break;
        default:
          Serial.println("Error: Código desconocido.");
          break;
      }
    }
  }
  else
  {
    Serial.println("Error: No se pudo conectar a la URL proporcionada.");
    return -3; // Código de error para fallo de conexión
  }
  http.end(); 
```

Pueden existir gran tipo de errores, ya sea por no encontrar la URL pedida o una vez encontrada otro tipo de errores.

### 2.2. GET
Para realizar una petición de tipo GET deberemos encontrar el servidor web mediante la URL dada ```http.begin(url)```
Una vez encontrada, haremos la petición GET con ```httpResponseCode = http.GET();``` y obtendremos nuestro dato con ```payload = http.getString();```

Si todo ha funcionado correctamente, ```httpResponseCode``` será positivo.
### 2.3. POST
Para realizar una petición de tipo POST deberemos encontrar el servidor web mediante la URL dada ```http.begin(url)```
Una vez encontrada, deberemos decir al servidor el tipo de dato que vamos a subir.
Con la siguiente cabecera diremos que el mensaje enviado es de tipo JSON ```http.addHeader("Content-Type", "application/json");```

Haremos la petición POST con ```httpResponseCode = http.POST(mensaje_a_enviar);```.
A veces al realizar una petición POST, el servidor envía un dato de respuesta. Obtendremos nuestro dato con ```payload = http.getString();```

Si todo ha funcionado correctamente, ```httpResponseCode``` será positivo.