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

### 2.2. Receptor