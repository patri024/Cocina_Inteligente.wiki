
Se implementan inicialmente una primera prueba de una Raspberry Pi virtual que simula sensores con envio de datos de forma periódica

<img width="876" height="311" alt="image" src="https://github.com/user-attachments/assets/9eb26400-2a1c-4e27-aebd-e6f6211b1ad6" />


Posteriormente se implementa la arquitectura anteriormente mencionada, simulando dos de los sensores que se utilizarán en este proyecto, el de detección de gas y el de temperatura. En ambos casos se produce un envio de datos de periódico de 3 segundos, donde se simulan dichos sensores mediante el nodo function. Estos se conectarán a un nodo mqtt en un servidor específico y publicarán los datos en el tema NAPIoT2025-GJP. Otro nodo mqtt se suscribe a este tema y se conecta al debug para recibir los datos de los sensores. Esto se refleja en la imagen siguiente:

<img width="886" height="336" alt="image" src="https://github.com/user-attachments/assets/fbf84d4e-13e6-443c-9b46-cb723b1be152" />
