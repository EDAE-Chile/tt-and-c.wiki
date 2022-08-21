El equipo de comunicaciones tiene como misión mantener un vínculo constante de información entre el cohete y la estación en tierra, permitiendo recibir telemetría del cohete proveniente de sensores e integración, y enviar comandos de control.

Establecer un protocolo de comunicación no es simple, porque la mayoría de los protocolos existentes no están diseñados para dispositivos en rápido movimiento a distancias sobre los 4 km. Así, existe varias restricciones a tener en mente:

* Distancia máxima entre la estación base y el cohete (> 4 km)
* Volumen de datos por paquete de telemetría o control
* Frecuencia de envío de información
* Tolerancia a errores de comunicación

Por esta razón, una de las primeras tareas es elaborar una especificación que determine los parámetros que deberá cumplir el sistema de comunicación a ser utilizado. Esto incluye, entre otras cosas, determinar el tamaño de cada paquete de comunicación, la frecuencia con la que se espera enviarlo, y la distancia sobre la que se espera poder mantener un enlace.

Actualmente, tenemos dos tarjetas [Sparkfun Pro RF](https://www.sparkfun.com/products/15836), que utilizan un módulo LoRa RFM95W para habilitar comunicación de alto rango. Si bien ya se creó un protocolo básico para poder operar estas radios, el protocolo nunca fue probado para determinar su estabilidad a distintas distancias, y asumía que ibamos a usar el Pro RF en el cohete como principal microcontrolador, mientras que ahora dependemos de un Raspberry Pi Pico.

![image](https://user-images.githubusercontent.com/4694408/185776193-81e48fc5-91ae-45e3-b515-290e5033f696.png)
