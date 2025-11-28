Se adjunta el diseño de la arquitectura propuesta para este proyecto:
<img width="938" height="852" alt="Diagrama_Arquitectura_Cloud drawio" src="https://github.com/user-attachments/assets/1756c679-7237-4b9c-abb5-d2a46c7c7e0f" />

Se puede ver que se tiene una capa de Sensores y Actuadores IoT, que se corresponden con los siguientes:

**Sensor PIR Motion** : Encargado de detectar el movimiento en la cocina cuando un usuario la está utilizando.

**Sensor Analog Gas**: Encargado de detectar la presencia de gases como CO2 o butano.

**Sensor Linear Temperature**: Encargado de medir la temperatura de la cocina.

**Buzzer Module** : Encargado de producir una alarma sonora cuando ocurre algún peligro.

**Sensor Flame Alarm**: Encargado de detectar fuego en la cocina.

**Relé**: Encargado de cortar la electricidad cuando hay algún peligro o cuando no hay nadie utilizando la cocina.

Todos estos sensores pertenecen a keystudio

Posteriormente se utiliza una pasarela (Gateway) con protocolo MQTT como punto central de recogida de datos. 
A continuación se tiene una capa de red, donde la pasarela envía los datos obtenidos por los sensores a través de internet. Posteriormente se procesan y almacenan los datos en la nube, donde se tienen elementos como FlowFuse, NODE-RED entre otros.
Por último se tiene la capa de aplicación de usuario, donde la información, una vez procesada en la capa de red, se muestra al usuario mediante distintos dispositivos como móviles u ordenadores.
