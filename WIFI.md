# HABLANDO DE LA CONEXIÓN WIFI
## 1. ¿Que es?
La placa ESP32 es capaz de conectarse a un router WIFI con el fin de conectarse a internet. Esto es muy útil en muchísimas aplicaciones.

## 2. Conexión
El código que comentaremos es el obtenido al pulsar [este enlace](https://github.com/IvanCS-Chenfu/ESP32/blob/main/WiFi_Bluetooth/Conecta_Wifi/Conecta_Wifi.ino).
Siempre que nos queramos conectar a internet via WiFi utilizaremos la siguiente librería.
```c
#include <WiFi.h>
```

Una vez implementada la librería, lo primero que deberemos escribir es el usuario y la contraseña de la red WiFi a la que nos queremos conectar
```c
const char* ssid = "Usuario";
const char* password = "Contraseña";
```

Cuando intentamos conectarnos a internet utilizando ```WiFi.begin(ssid, password);``` tendremos dos opciones, o conectarnos con éxitio o tener un error.
Debido a esto, en la función "setup" tendremos el siguiente bucle, el cual hará que el programa no avance hasta que la conexión se haya realizado.
```c
int intentos = 0;

    while (WiFi.status() != WL_CONNECTED)
    {
        delay(1000);
        Serial.print(".");
        intentos++;

        // Manejo de errores de conexión
        if (WiFi.status() == WL_NO_SSID_AVAIL)
        {
            Serial.println("\nError: SSID no disponible.");
        }
        else if (WiFi.status() == WL_CONNECT_FAILED)
        {
            Serial.println("\nError: Fallo en la conexión. Verifica la contraseña.");
        }
        else if (WiFi.status() == WL_DISCONNECTED)
        {
            Serial.println("\nError: Desconectado. Reintentando...");
        }
        else if (WiFi.status() == WL_IDLE_STATUS
        {
            Serial.println("\nEstado inactivo. Intentando reconectar...");
        }

        // Si los intentos exceden un límite, reinicia la conexión
        if (intentos >= 10)
        {
            Serial.println("\nExceso de intentos. Reiniciando WiFi...");
            WiFi.disconnect();
            WiFi.begin(ssid, password);
            intentos = 0;
        }
    }
```

Dependiendo del tipo de error que obtengamos al intentar conectarnos nos mostrará en pantalla dicho error. El programa bucle tiene un contador el cual, si tarda más de 10 segundos en intentar conectarse, se desconecta y vuelve a intentar otra nueva conexión. 

Una vez conectado podremos utilizar nuestra conexión a internet para lo que queramos.

