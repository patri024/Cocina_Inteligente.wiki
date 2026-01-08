Para el caso de el PIR y detector de temperatura:
Primero se creo un archivo llamado mosquitto.conf con estas dos líneas tal como indica la guia: 
                          listener 1883 → indica el puerto donde el broker escuchará.
                          allow_anonymous true → permite conexiones sin autenticación (solo para pruebas).
luego se guardo en el escritorio y en el cmd se ejecuto el siguiente comando
C:\Program Files\mosquitto>mosquitto -c "C:\Users\Gian\Desktop\mosquitto.conf" -v
Tal como se muestra en la imagen:

<img width="873" height="310" alt="image" src="https://github.com/user-attachments/assets/dd45e888-0e0c-4f58-b7a7-588c35030ea3" />

Luego de instalar el node red como indica la guia 

se ejecuto por cmd node-red como se muestra en la imagen

<img width="1085" height="612" alt="image" src="https://github.com/user-attachments/assets/366d8b0b-aea4-4852-a930-59cee698a27f" />

una ves ejecutado se accedio a la ruta : http://localhost:1880/

En el cual se  realiza la siguiente configuracion:

se emplean los siguientes bloques

<img width="692" height="380" alt="image" src="https://github.com/user-attachments/assets/8f96fd0e-355f-4235-9179-3260a9e3eb81" />

para poder comunicarnos con el mosquito se realizo la configuracion en el bloque mqtt in.

<img width="621" height="550" alt="image" src="https://github.com/user-attachments/assets/c0ce363c-197a-47f3-972b-b849fe68a6e4" />

<img width="633" height="572" alt="image" src="https://github.com/user-attachments/assets/29239408-334b-414f-ac7b-1ca1ac02fc6c" />

Para el caso del ESP32 se configura en arduino con el siguiente codigo
```
#include <WiFi.h>
#include <PubSubClient.h>

// Credenciales de la red Wifi
const char* ssid     = "Livebox7-281A-WiFi7";
const char* password = "QmF4pW6xQQcN";

// Configuración del broker MQTT
const char* mqttServer   = "192.168.1.13";
const int   mqttPort     = 1883;
const char* mqttUser     = "";
const char* mqttPassword = "";

const int pinPir   = 10; // PIR digital
const int pinTemp  = 3;  // LM35 en ADC (si no lees bien, usa 4)

WiFiClient espClient;        
PubSubClient client(espClient);

void setup() {
  pinMode(pinPir, INPUT);
  pinMode(pinTemp, INPUT);
  pinMode(LED_BUILTIN, OUTPUT);

  Serial.begin(9600);
  Serial.println("Iniciando ESP32...");

  WiFi.begin(ssid, password);
  Serial.print("Conectando a WiFi");
  while (WiFi.status() != WL_CONNECTED) {
    delay(500);
    Serial.print(".");
  }
  Serial.println("\nConectado a la red WiFi!");

  client.setServer(mqttServer, mqttPort);

  while (!client.connected()) {
    Serial.println("Conectando al broker MQTT...");
    if (client.connect("NodoNAPIoT", mqttUser, mqttPassword)) {
      Serial.println("Conectado al broker MQTT del Cloudlet!");
      client.publish("NAPIoT/P3", "{\"status\":\"online\"}", true);
    } else {
      Serial.print("Error al conectar: ");
      Serial.println(client.state());
      delay(2000);
    }
  }
}

void loop() {
  client.loop();

  // Lecturas
  int   pir   = digitalRead(pinPir);         // en muchos PIR: 0=libre, 1=ocupado
  int   adc   = analogRead(pinTemp);         // 0..4095
  float volt  = (adc * 3.3f) / 4095.0f;      // V (referencia ~3.3V)
  float tempC = volt * 100.0f;               // °C (LM35: 10 mV/°C)

  // Mensajes de estado
  const char* msgOcup = (pir == 0) ? "cuarto ocupado" : "cuarto libre";
  const char* msgTemp = (tempC >= 30.0f) ? "alta temperatura" : "temperatura normal";

  // Publicación ÚNICA en NAPIoT/P3 (JSON)
  char payload[200];
  snprintf(payload, sizeof(payload),
           "{\"pir\":%d,\"temp\":%.2f,\"estado\":\"%s\",\"estadoTemp\":\"%s\"}",
           pir, tempC, msgOcup, msgTemp);
  client.publish("NAPIoT/P3", payload, true);
  Serial.println(payload);

  if (pir == 0) {
    digitalWrite(LED_BUILTIN, HIGH);
    delay(500);
    digitalWrite(LED_BUILTIN, LOW);
    delay(500);
  }

  delay(2000);
}

```

y una ves ejecutado se puede observar tanto en el serial como en el mqtt los valores obtenidos de los sensores asi mismo que accion va generar de acuerdo al diseño:

<img width="999" height="328" alt="image" src="https://github.com/user-attachments/assets/30f805e3-a26a-4edd-a92f-8b2651609a65" />
<img width="356" height="530" alt="image" src="https://github.com/user-attachments/assets/46b02df9-be81-4577-bde8-b179f95054a3" />

A continuación, también mostramos los actuadores de los sensores mq2 que mide la presencia de gas en el entorno y si se detecta o no llama en la cocina inteligente. 
```
#include <WiFi.h> 
#include <PubSubClient.h> 
const char* ssid = "Galaxy A22 5G31b2"; 
const char* password = "tbds6165";

//MQTT
const char* mqttServer = "10.198.180.129"; 
const int mqttPort = 1883; 
const char* mqttUser = ""; 
const char* mqttPassword = ""; 

//PIN
const int pinFire   = 5;    // Sensor fuego 
const int pinMQ2    = 4;    // MQ-2 

WiFiClient espClient; 
PubSubClient client(espClient); 


void setup() { 
  pinMode(pinMQ2, INPUT);
  pinMode(pinFire, INPUT);
  Serial.begin(115200); 
  WiFi.begin(ssid, password); 
  Serial.println("..................................."); 
  Serial.print("Conectando á WiFi."); 
  while (WiFi.status() != WL_CONNECTED)
        {  delay(500);           
        Serial.print(".") ;       
        }   
  Serial.println("Connectado á rede WiFi!");   
  Serial.print("IP ESP32: ");
  Serial.println(WiFi.localIP());

  client.setServer(mqttServer, mqttPort);   
  while (!client.connected())   {
      Serial.println("Conectando ao broker MQTT...");        
      if (client.connect("NodoNAPIoT", mqttUser, mqttPassword ))            
        Serial.println("Conectado ao broker MQTT do Cloudlet!");        
      else        
      {   Serial.print("Erro ao conectar co broker MQTT: ");            
          Serial.print(client.state());            
          delay(2000);        
          
      }   
    } 
}  

void loop() {   
  client.loop();   
  int valorGas  = analogRead(pinMQ2);   // MQ2
  int valorFire = digitalRead(pinFire); // Sensor de fuego (0 = fuego)

  // Estados en texto
  const char* estadoFire = (valorFire == 0) ? "Fire detected !!!" : "No Fire detected !!!";
  
  //Mensaje
  char payload[150];
  snprintf(payload, sizeof(payload),
           "{\"gas\":%d,\"fire\":%d,\"estadoFire\":\"%s\"}",
           valorGas, valorFire, estadoFire);   
  client.publish("NAPIoT/P3", payload);   
  Serial.println(payload);   
  delay(5000);  
} 
```
Se muestra la salida por pantalla en local y en cloudnet

<img width="572" height="248" alt="image" src="https://github.com/user-attachments/assets/18a22f92-daa7-459f-b0b5-ef69683e5c26" />
<img width="886" height="259" alt="image" src="https://github.com/user-attachments/assets/da9c8dae-2607-4c1c-9b85-4ea91a64d6c7" />




