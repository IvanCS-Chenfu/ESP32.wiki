# HABLANDO DE ESP-NOW
## 1. ¿Que es?
ESP-NOW es un proceso para transferir datos entre dos ESP32 de forma inalámbrica. Para ello tendremos que diferenciar entre los emisores y los receptores.
Una misma ESP32 puede ser tanto emisor como receptor de mensajes al mismo tiempo. Por otro lado, una ESP32 puede envia más de un mensaje a distintas placas diferentes y puede recibir mensajes de distintas ESP32.

```mermaid
graph TD;
    ESP1-->ESP2;
    ESP1-->ESP3;
    ESP1-->ESP4;
    ESP3-->ESP2;
    ESP4-->ESP2;
```
## 2. Programación
Todos los códigos que comentaremos a partir de ahora están subidos en [este directorio](https://github.com/IvanCS-Chenfu/ESP32/tree/main/ESP-NOW)
Tanto en el código del emisor como el del receptor utilizarán estas tres librerías
```c
#include <esp_now.h>
#include <esp_wifi.h>
#include <WiFi.h>
```

### 2.1. Emisor
En este apartado hablaremos de como enviar un mensaje desde una ESP32 a otras 3 placas diferentes.
```mermaid
graph TD;
    MiESP-->ESP1;
    MiESP-->ESP2;
    MiESP-->ESP3;
```
El código completo que vamos a comentar se encuentra pinchando [este enlace](https://github.com/IvanCS-Chenfu/ESP32/blob/main/ESP-NOW/Emisor_Varios/Emisor_Varios.ino).

Una vez puesta las librerías, deberemos poner las direcciones MAC correspondientes a las placas a las que queremos enviar información. Para obtener la dirección MAC de tu ESP32 utiliza el [siguiente código]()
```c
uint8_t macESP1[] = {0x24, 0x6F, 0x28, 0x12, 0x34, 0x56};
uint8_t macESP2[] = {0x24, 0x6F, 0x28, 0x12, 0x34, 0x57};
uint8_t macESP3[] = {0x24, 0x6F, 0x28, 0x12, 0x34, 0x58}; 
```

Para enviar un mensaje necesitaremos una estructura de caracteres en la cual guardar nuestro mensaje.
```c
typedef struct
{
  char mensaje[32];
  int contador;
} mensaje_t;

mensaje_t datosEnviar;
```

En la función "setup", tras configurar el wifi con ```WiFi.mode(WIFI_STA);``` podremos utilizar ESP-NOW con nuestra placa de la siguiente forma:
- Inicializaremos ESP-NOW
```c
if (esp_now_init() != ESP_OK)
  {
    Serial.println("Error al inicializar ESP-NOW");
    return;
  }
```
- Configuraremos la comunicación Peer2Peer con cada una de las ESP32 con las que queremos comunicarnos utilizando las direcciones MAC escritas anteriormente. Para eso se ha creado la siguiente función fuera de la función "setup"
```c
void configurarPeer(const uint8_t *mac)
{
  esp_now_peer_info_t peerInfo;
  memcpy(peerInfo.peer_addr, mac, 6);
  
  peerInfo.channel = 0;
  peerInfo.encrypt = false;
  
  if (esp_now_add_peer(&peerInfo) != ESP_OK) 
  {
    Serial.println("Error al agregar el peer");
  }
}
```
- En el "setup" llamamos a la función 3 veces dandole las direcciones MAC como argumento.
```c
configurarPeer(macESP1);
configurarPeer(macESP2);
configurarPeer(macESP3);
```
- Cada vez que nuestra ESP32 envíe un mensaje, el receptor devolverá un mensaje diciendo si la transmisión de información ha sido buena o mala. La función Callback se llamará siempre que le receptor envíe dicho mensaje.
```c
void onDataSent(const uint8_t *mac_addr, esp_now_send_status_t status)
{
  Serial.print("Envío a ");
  for (int i = 0; i < 6; i++)
  {
    Serial.printf("%02X", mac_addr[i]);
    if (i < 5) Serial.print(":");
  }
  Serial.print(" --> Estado: ");
  Serial.println(status == ESP_NOW_SEND_SUCCESS ? "Éxito" : "Fallo");
}
```
- En el "setup" eligiremos cual va a ser la función Callback.
```c
esp_now_register_send_cb(onDataSent);
```

Finalmente enviaremos nuestro mensaje a la placa elegida utilizando la siguiente función:
```c
void enviarDatos(const uint8_t *mac)
{
  esp_err_t result = esp_now_send(mac, (uint8_t *)&datosEnviar, sizeof(datosEnviar));
  if (result == ESP_OK)
  {
    Serial.println("Mensaje enviado correctamente");
  } 
  else
  {
    Serial.println("Error al enviar el mensaje");
  }
}
```
- La función es llamada de esta manera
```c
strcpy(datosEnviar.mensaje, "Hola ESP-NOW!");
contador++;
datosEnviar.contador = contador;

enviarDatos(macESP1);
enviarDatos(macESP2);
enviarDatos(macESP3);
```

### 2.2. Receptor
En este apartado hablaremos de como recibir un mensaje por ESP-NOW
```mermaid
graph TD;
    ESP1-->MiESP;
    ESP[...]-->MiESP;
    ESPn-->MiESP;
```
El código completo que vamos a comentar se encuentra pinchando [este enlace](https://github.com/IvanCS-Chenfu/ESP32/blob/main/ESP-NOW/Receptor/Receptor_Uno.ino).

Una vez puesta las librerías, para obtener el mensaje que nos han enviado necesitaremos una estructura igual a la del emisor en la cual guardar nuestro mensaje.
```c
typedef struct
{
  char mensaje[32];
  int contador;
} mensaje_t;

mensaje_t datosRecibidos;
```

En la función "setup", tras configurar el wifi con ```WiFi.mode(WIFI_STA);``` podremos inicializar ESP-NOW de la siguiente forma:
```c
if (esp_now_init() != ESP_OK)
  {
    Serial.println("Error al inicializar ESP-NOW");
    return;
  }
```

No hay que realizar la conexión Peer2Peer en el receptor. Quitando lo anterior solo es necesario elegir la función Callback. Esta función se llamará siempre que alguna de las ESP32 nos envíe un mensaje por ESP-NOW.
```c
esp_now_register_recv_cb(onDataRecv);
```

La función Callback es la siguiente:
```c
void onDataRecv(const uint8_t *mac_addr, const uint8_t *data, int len)
{
  memcpy(&datosRecibidos, data, sizeof(datosRecibidos));

  Serial.print("Mensaje recibido: ");
  Serial.println(datosRecibidos.mensaje);

  Serial.print("Desde la MAC: ");
  for (int i = 0; i < 6; i++)
  {
    Serial.printf("%02X", mac_addr[i]);
    if (i < 5) Serial.print(":");
  }
  Serial.println();
}
```