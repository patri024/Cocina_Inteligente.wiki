El objetivo de este guia es integrar datos procedentes de una API externa en Node-RED, utilizando el servicio OpenWeatherMap para obtener información meteorológica. 

1. Registro en OpenWeatherMap

Accedemos al sitio web: https://openweathermap.org, luego registramos nuestos datos siguiendo el proceso indicado en la plataforma.
<img width="1918" height="865" alt="Captura de pantalla 2025-11-30 221142" src="https://github.com/user-attachments/assets/50fe5fad-c91a-4813-ad56-5a94fee1b474" />

2. Obtención de la API Key

Una vez que completamos el registro, accedemos a la sección API Keys dentro del perfil de usuario. Anotamos la API Key, ya que son necesarias para realizar consultas remotas al servicio OpenWeatherMap.
<img width="1902" height="473" alt="image" src="https://github.com/user-attachments/assets/242d2447-ec76-49b9-a5d7-62cb49c110ad" />
OJO
Para que la API Key sea válida, es obligatorio confirmar la cuenta de correo electrónico mediante el enlace recibido en el email de activación.
Tras la confirmación, se debe esperar aproximadamente 15 minutos para que el sistema active la API Key y permita su uso.

<img width="1108" height="622" alt="image" src="https://github.com/user-attachments/assets/cc65c2cb-d017-431c-adde-8e3324f32fbc" />

3. Instalación del nodo OpenWeatherMap en Node-RED

Accedemos a la instancia de Node-RED en FlowFuse.  luego abrimos el menú Manage Palette (el mismo utilizado previamente para instalar el nodo de SenseHAT Simulator). finalmente buscamos e instalamos el nodo OpenWeatherMap.

<img width="877" height="365" alt="image" src="https://github.com/user-attachments/assets/4270cee5-f8cc-4b6e-a75e-7c0d244f2100" />
4. Configuración del flujo

Añadir el nodo “OpenWeatherMap in” al flujo. Conectar este nodo a un nodo debug para visualizar los datos obtenidos.

<img width="597" height="156" alt="image" src="https://github.com/user-attachments/assets/e71aedfc-4bbb-45fb-bd3b-99c9c083d86d" />

5. Configuración del nodo OpenWeatherMap

Abrimos la configuración del nodo OpenWeatherMap in. Se introduce la API Key obtenida en el paso 2. Se indica la ciudad de la cual se desea obtener la información meteorológica.

<img width="787" height="307" alt="image" src="https://github.com/user-attachments/assets/4d542728-838a-4449-b867-b44ce369f634" />


6. Despliegue y ejecución


Pulsamos el botón Deploy (1) para aplicar los cambios en el flujo. Luego presionamos Start (2) para iniciar la ejecución. 

<img width="458" height="574" alt="image" src="https://github.com/user-attachments/assets/0bc3c007-016b-4dac-83a7-9e458a4d6073" />



Finalmente verificamos en la consola de debugging el estado actual del tiempo proporcionado por OpenWeatherMap para la ciudad indicada.


<img width="401" height="783" alt="image" src="https://github.com/user-attachments/assets/0ed00038-ef46-4d3a-8736-517cef3bb1e9" />

