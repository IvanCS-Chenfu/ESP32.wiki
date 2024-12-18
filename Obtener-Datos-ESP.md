# HABLANDO DE LA OBTENCIÓN DE LOS DATOS DE UNA ESP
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