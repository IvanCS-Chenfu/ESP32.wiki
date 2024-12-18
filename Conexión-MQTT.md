# HABLANDO DE MQTT
## 1. ¿Que es?
MQTT es un proceso de comunicación muy parecido a ROS. Un programa publica en un tópico un tipo de dato. Todo programa que esté suscrito a ese tópico podrá obtener dicho dato y trabajar con él.

```mermaid
flowchart LR
   ESP_Publicador -- Tópico1--> ESP_Suscriptor_Publicador -- Tópico2--> ESP_Suscriptor
```

## 2. Programación
Todos los códigos que comentaremos a partir de ahora están subidos en [este directorio](https://github.com/IvanCS-Chenfu/ESP32/tree/main/MQTT).
Utilizaremos siempre estas dos librerías (la librería ```<ArduinoJson.h>``` no es obligatoria, pero los mensajes JSON son muy utilizados)
```c
#include <WiFi.h>
#include <PubSubClient.h>
#include <ArduinoJson.h>
```

### 2.1. Común
Para el uso de la comunicación MQTT lo primero que deberemos hacer es conectarnos a internet. Para conseguirlo está la explicación completa en [este enlace](https://github.com/IvanCS-Chenfu/ESP32/wiki/WIFI).

Hablaremos de  la publicación y subscripción de datos en los siguientes apartados. En dicho apartado hablaremos de la configuración inicial antes de poder usar MQTT. 
Antes de nada necesitaremos un servidor MQTT por el cual se estén transmitiendo los datos.
```c
const char* mqttServer = "broker.hivemq.com"; // Cambia el servidor si es necesario
const int mqttPort = 1883;
const char* mqttUser = ""; // No se necesita usuario para brokers públicos
const char* mqttPassword = "";
```

También será necesario crear un objeto para controlar las acciones de nuestra ESP32 como cliente del servidor MQTT
```c
WiFiClient espClient;
PubSubClient client(espClient);   // "client" es el objeto que controla las acciones del cliente (Mi ESP32) MQTT
```

Ahora escribiremos los nombres de los tópicos a los que queremos suscribirlos y en los que queremos publicar
````c
const char* topicPub1 = "topic/send1";
const char* topicPub2 = "topic/send2";
const char* topicSub1 = "topic/receive1";
const char* topicSub2 = "topic/receive2";
```

En la función "setup" elegiremos cual es el 
Y finalmente llamaremos a la función ```conectarMQTT();``` la cual hará que nuestra ESP32 se conecte con el servidor MQTT para poder utilizar los tópicos.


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