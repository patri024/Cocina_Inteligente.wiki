Se utilizó Node-RED como motor de lógica y visualización. Se instaló la librería node-red-dashboard para crear una interfaz web gráfica (/ui) accesible desde el navegador.

Se crearon dos nodos de tipo Switch en la interfaz gráfica. Estos nodos se configuraron para enviar un payload de texto "on" o "off" según el estado del interruptor. 

Cada Switch se conecta a un nodo MQTT Out que publica el estado en un topic específico:
Relé: devices/NAPIoT-P2/Relay-Control
Buzzer: devices/NAPIoT-P2/Buzzer-Control

El microcontrolador se suscribe a estos topics. Mediante una función callback, analiza el mensaje recibido y actúa sobre los pines GPIO correspondientes (Pin 38 para el Relé y Pin 8 para el Buzzer), cerrando o abriendo el circuito.

<img width="511" height="347" alt="image" src="https://github.com/user-attachments/assets/1919cdc9-aff0-4ea6-9673-8132a44e2cc8" />


<img width="689" height="230" alt="image" src="https://github.com/user-attachments/assets/d461cc1e-8c4f-4481-aada-41a5adf43142" />
