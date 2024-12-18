# HABLANDO DE LA OBTENCIÓN DE LOS DATOS DE UNA ESP
## 1. Introducción
Durante la ejecución de nuestro código puede ser útil obtener ciertos datos de la ESP, ya sean datos internos como los que se pueden obtener usando ciertas librerías.

## 2. Programación
Todos los códigos que comentaremos a partir de ahora están subidos en [este directorio](https://github.com/IvanCS-Chenfu/ESP32/tree/main/Obtener_Datos_ESP)

### 2.1. Datos Internos
- Chip ID: ```uint32_t chipID = (uint32_t)ESP.getEfuseMac();```
- Frecuencia de la CPU: ```int cpuFreq = getCpuFrequencyMhz();```
- Memoria Flash: ``` size_t flashSize = ESP.getFlashChipSize() / (1024 * 1024);```
- Memoria Libre: ```size_t freeHeap = ESP.getFreeHeap();```
- Tiempo desde el inicio (segundos): ```uint32_t uptime = millis() / 1000;```
### 2.2. Datos WiFi
- IP: ```IPAddress ip = WiFi.localIP();```
- MAC: ```String mac = WiFi.macAddress();```
- Hostname: ```const char* hostname = WiFi.getHostname();```
- Gateway: ```IPAddress gateway = WiFi.gatewayIP();```
- Máscara Subred: ```IPAddress subnet = WiFi.subnetMask();```
- IP del DNS primario: ```IPAddress dns = WiFi.dnsIP();```
- Intensidad de la señal WiFi: ```int32_t rssi = WiFi.RSSI();```