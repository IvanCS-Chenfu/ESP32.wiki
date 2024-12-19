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
```c
const char* topicPub1 = "topic/send1";
const char* topicPub2 = "topic/send2";
const char* topicSub1 = "topic/receive1";
const char* topicSub2 = "topic/receive2";
```

En la función "setup" elegiremos cual es el servidor y el puerto que vamos a utilzar, a parte del tamaño en bytes del buffer de los tópicos
```c
client.setServer(mqttServer, mqttPort);
mqtt_client.setBufferSize(512);    
```

Y finalmente llamaremos a la función ```conectarMQTT();``` la cual hará que nuestra ESP32 se conecte con el servidor MQTT para poder utilizar los tópicos.

```c
void conectarMQTT()
{
  while (!client.connected()) 
  {
    Serial.println("Conectando al servidor MQTT...");
    if (client.connect("ESP32Client", mqttUser, mqttPassword)) // ¿"ESP32Client" es el ID de la Placa? (se saca con ESP.getEfiseMac())
    {
      Serial.println("Conectado al servidor MQTT");
    }
    else
    {
      Serial.print("Error de conexión MQTT: ");
      int errorerrorCode Code = client.state();
      switch (errorCode)
      {
        case MQTT_CONNECTION_TIMEOUT:
          Serial.println("Timeout de conexión");
          break;
        case MQTT_CONNECTION_LOST:
          Serial.println("Conexión perdida");
          break;
        case MQTT_CONNECT_FAILED:
          Serial.println("Fallo en la conexión");
          break;
        case MQTT_DISCONNECTED:
          Serial.println("Desconectado del servidor");
          break;
        case MQTT_BAD_PROTOCOL:
          Serial.println("Protocolo no soportado");
          break;
        case MQTT_BAD_CLIENT_ID:
          Serial.println("ID de cliente no válido");
          break;
        case MQTT_BAD_CREDENTIALS:
          Serial.println("Credenciales incorrectas");
          break;
        case MQTT_UNAVAILABLE:
          Serial.println("Servidor no disponible");
          break;
        case MQTT_UNSUPPORTED_VERSION:
          Serial.println("Versión no soportada");
          break;
        case MQTT_PAYLOAD_TOO_LARGE:
          Serial.println("Payload demasiado grande");
          break;
        default:
          Serial.println("Error desconocido");
      }
      delay(5000); // Reintento tras 5 segundos
    }
  }
}
```

Aunque nos hayamos conectado a internet, es probable que puedan existir varios errores al intentar conectarnos con el servidor MQTT. Para ello crearemos la siguiente variable ```int errorCode = client.state();```, la cual nos dirá el tipo de error por el cual no se ha realizado la conexión con el servidor MQTT.
Al realizar la petición esta variable cambiará a otro valor, pero siempre será negativo cuando exista un error.
Con el comando ```client.connect("ESP32Client", mqttUser, mqttPassword)``` intentaremos conectarnos al servidor cada 5 segundos.

En la función "loop" será necesario poner ```client.loop();``` para que poder realizar la transmisión de datos mediante MQTT.

### 2.2. Publicador
Para publicar mensajes es común (pero no necesario) utilizar una función. Como se ha dicho anteriormente, la transmisión de datos por MQTT se suele hacer con datos tipo JSON. En nuestro código hemos llamado a la siguiente función ```publicarJSON(topicPub1, "mensaje1", 123);``` la cual realiza lo siguiente:

```c
void publicarJSON(const char* topic, const char* key, int value)
{
  JsonDocument doc;
  doc[key] = value;

  char jsonBuffer[200];       // Se puede poner un string
  serializeJson(doc, jsonBuffer);

  client.publish(topic, jsonBuffer);
  Serial.print("Publicado en ");
  Serial.print(topic);
  Serial.print(": ");
  Serial.println(jsonBuffer);
}
```

Con el comando ```client.publish(topic, jsonBuffer);``` publica el dato "jsonBuffer" en el tópico "topic".

### 2.3. Subscritpor
Para suscribirse a un tópico hay que hacer un par de cosas más.
En la función "setup" hay que añadir dos cosas:
- Elegiremos los tópicos a los que nos queremos suscribir
```c
client.subscribe(topicSub1);
client.subscribe(topicSub2);
```
- Elegiremos la función Callback, la cual se llamará siempre que haya algún dato nuevo en algún tópico
```c
client.setCallback(callbackMQTT);
```

Se utilizará la misma función Callback para todos los tópicos a los que estamos suscritos.
```c
void callbackMQTT(char* topic, byte* payload, unsigned int length)
{
  Serial.print("Mensaje recibido en tópico: ");
  Serial.println(topic);

  String mensaje=String(std::string((char*) payload,length).c_str());

  Serial.print("Mensaje JSON recibido: ");
  Serial.println(mensaje);

  // Procesar JSON
  JsonDocument doc;
  DeserializationError error = deserializeJson(doc, mensaje);

  if (error) 
  {
    Serial.print("Error al parsear JSON: ");
    Serial.println(error.c_str());
    return;
  }

  if (String(topic) == topicSub1)
  {
    int valor1 = doc["clave1"] | 0;
    Serial.print("Valor recibido en tópico 1: ");
    Serial.println(valor1);
  }
  else if (String(topic) == topicSub2)
  {
    int valor2 = doc["clave2"] | 0;
    Serial.print("Valor recibido en tópico 2: ");
    Serial.println(valor2);
  }
}
```

En esta función, la variable "mensaje" será un string con nuestros datos obtenidos, el cual habrá que deserializar para poder obtener los datos de forma adecuada.
Como se llama a la misma función para todos los tópicos, la forma que se utiliza para elegir que hacer con el dato obtenido dependiendo del tópico que nos haya dado el dato es la siguiente
```c
if (String(topic) == topicSub1)
  {
    int valor1 = doc["clave1"] | 0;
    Serial.print("Valor recibido en tópico 1: ");
    Serial.println(valor1);
  }
  else if (String(topic) == topicSub2)
  {
    int valor2 = doc["clave2"] | 0;
    Serial.print("Valor recibido en tópico 2: ");
    Serial.println(valor2);
  }
```
