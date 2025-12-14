APARTADO 3: Desenvolver o código necesario para controlar os actuadores IoT hardware do proxecto grupal a través do dashboard remoto de Node-RED. 

VISUALIZACIÓN DEL GASSENSOR

```markdown
#include <WiFi.h> 
#include <PubSubClient.h>  
const char* ssid = "Galaxy A22 5G31b2"; 
const char* password = "tbds6165"; 
const char* mqttServer = "test.mosquitto.org"; 
const int mqttPort = 1883; 
const char* mqttUser = ""; 
const char* mqttPassword = "";  
WiFiClient espClient; 
PubSubClient client(espClient); 

const int sensorPinMQ2 = 4;

void setup() {    
  pinMode(sensorPinMQ2, INPUT);
  Serial.begin(115200);
  WiFi.begin(ssid, password);   
  Serial.println("...................................");   
   Serial.print("Conectando á WiFi.");   
   while (WiFi.status() != WL_CONNECTED)        
   {  delay(500);           
   Serial.print(".") ;        
   }   
  Serial.println("Connectado á rede WiFi!"); 
  client.setServer(mqttServer, mqttPort);   
  while (!client.connected())   
    {      Serial.println("Conectando ao broker MQTT...");       
        // IMPORTANTE: O ID de cliente da seguinte línea (NodoNAPIoT) debe ser “único”!!        
        if (client.connect("NodoNAPIoT", mqttUser, mqttPassword ))           
        Serial.println("Conectado ao broker MQTT!");        
        else        
        {   Serial.print("Erro ao conectar co broker: ");            
            Serial.print(client.state());            
            delay(2000);        
        }  
    }  
  }  
  void loop() {   
    client.loop();
    char msg[50];  
    int valorMQ2 = (analogRead(sensorPinMQ2)); 
    Serial.println(valorMQ2);
    sprintf(msg, "VALOR GAS: %d", valorMQ2);
    client.publish("Practica_2_devices_JGP", msg); 
    Serial.println(msg);
    delay(10000);  
  } 
```

<img width="886" height="280" alt="image" src="https://github.com/user-attachments/assets/c2f261a4-5d22-412e-8f14-83174144096f" />

VISUALIZACIÓN DEL FLAME SENSOR 
``` markdown

#include <WiFi.h> 
#include <PubSubClient.h>  
const char* ssid = "Galaxy A22 5G31b2"; 
const char* password = "tbds6165"; 
const char* mqttServer = "test.mosquitto.org"; 
const int mqttPort = 1883; 
const char* mqttUser = ""; 
const char* mqttPassword = "";  
WiFiClient espClient; 
PubSubClient client(espClient); 

const int sensorPin = 5;

void setup() {    
  pinMode(sensorPin, INPUT);
  Serial.begin(115200);
  WiFi.begin(ssid, password);   
  Serial.println("...................................");   
   Serial.print("Conectando á WiFi.");   
   while (WiFi.status() != WL_CONNECTED)        
   {  delay(500);           
   Serial.print(".") ;        
   }   
  Serial.println("Connectado á rede WiFi!"); 
  client.setServer(mqttServer, mqttPort);   
  while (!client.connected())   
    {      Serial.println("Conectando ao broker MQTT...");       
        // IMPORTANTE: O ID de cliente da seguinte línea (NodoNAPIoT) debe ser “único”!!        
        if (client.connect("NodoNAPIoT", mqttUser, mqttPassword ))           
        Serial.println("Conectado ao broker MQTT!");        
        else        
        {   Serial.print("Erro ao conectar co broker: ");            
            Serial.print(client.state());            
            delay(2000);        
        }  
    }  
  }  
  void loop() {   
    client.loop();
    char msg[50];  
    int valor = digitalRead(sensorPin);
    Serial.println(valor);
    if (valor == 0){
      sprintf(msg, "Fire detected !!!");
      client.publish("Practica_2_devices_JGP", msg); 
      Serial.println(msg);
    }else{
      sprintf(msg," No Fire detected !!!");
      client.publish("Practica_2_devices_JGP", msg); 
      Serial.println(msg);
    } 
    delay(10000);  
  } 

```
<img width="886" height="439" alt="image" src="https://github.com/user-attachments/assets/0699d4e3-a6af-4e09-bd31-11b0276a9f05" />
 
VISUALIZACIÓN DEL PIR
```markdown
#include <WiFi.h> 
#include <PubSubClient.h>  
const char* ssid = "Livebox7-281A-WiFi7"; 
const char* password = "QmF4pW6xQQcN"; 
const char* mqttServer = "test.mosquitto.org"; 
const int mqttPort = 1883; 
const char* mqttUser = ""; 
const char* mqttPassword = "";  
WiFiClient espClient; 
PubSubClient client(espClient); 

const int sensorPin = 3;

void setup() {    
  pinMode(sensorPin, INPUT);
  Serial.begin(115200);
  WiFi.begin(ssid, password);   
  Serial.println("...................................");   
   Serial.print("Conectando á WiFi.");   
   while (WiFi.status() != WL_CONNECTED)        
   {  delay(500);           
   Serial.print(".") ;        
   }   
  Serial.println("Connectado á rede WiFi!"); 
  client.setServer(mqttServer, mqttPort);   
  while (!client.connected())   
    {      Serial.println("Conectando ao broker MQTT...");       
        // IMPORTANTE: O ID de cliente da seguinte línea (NodoNAPIoT) debe ser “único”!!        
        if (client.connect("NodoNAPIoT", mqttUser, mqttPassword ))           
        Serial.println("Conectado ao broker MQTT!");        
        else        
        {   Serial.print("Erro ao conectar co broker: ");            
            Serial.print(client.state());            
            delay(2000);        
        }  
    }  
  }  
  void loop() {   
    client.loop();
    char msg[50];  
    int valor = digitalRead(sensorPin);
    Serial.println(valor);
    if (valor == 0){
      sprintf(msg, "Somebody in this area !!!");
      client.publish("Practica_2_devices_JGP", msg); 
      Serial.println(msg);
    }else{
      sprintf(msg," No one !!!");
      client.publish("Practica_2_devices_JGP", msg); 
      Serial.println(msg);
    } 
    delay(10000);  
  }
```
![Imagen de WhatsApp 2025-12-14 a las 23 54 08_65edcfed](https://github.com/user-attachments/assets/5d0583dd-393a-4fa3-8dd2-b47a79fd6635)
LM35
#include <WiFi.h> 
#include <PubSubClient.h>  
const char* ssid = "Livebox7-281A-WiFi7"; 
const char* password = "QmF4pW6xQQcN"; 
const char* mqttServer = "test.mosquitto.org"; 
const int mqttPort = 1883; 
const char* mqttUser = ""; 
const char* mqttPassword = "";  
WiFiClient espClient; 
PubSubClient client(espClient); 

const int sensorPin = 4;

void setup() {    
  pinMode(sensorPin, INPUT);
  Serial.begin(115200);
  WiFi.begin(ssid, password);   
  Serial.println("...................................");   
   Serial.print("Conectando á WiFi.");   
   while (WiFi.status() != WL_CONNECTED)        
   {  delay(500);           
   Serial.print(".") ;        
   }   
  Serial.println("Connectado á rede WiFi!"); 
  client.setServer(mqttServer, mqttPort);   
  while (!client.connected())   
    {      Serial.println("Conectando ao broker MQTT...");       
        // IMPORTANTE: O ID de cliente da seguinte línea (NodoNAPIoT) debe ser “único”!!        
        if (client.connect("NodoNAPIoT", mqttUser, mqttPassword ))           
        Serial.println("Conectado ao broker MQTT!");        
        else        
        {   Serial.print("Erro ao conectar co broker: ");            
            Serial.print(client.state());            
            delay(2000);        
        }  
    }  
  }  
  void loop() {   
    client.loop();
    char msg[50];  
    int valor = (analogRead(sensorPin));
    int dat=(500 * valor) /4096;
    Serial.println(dat);
    sprintf(msg, "VALOR TEMP: %d", dat);
    client.publish("Practica_2_devices_JGP", msg); 
    Serial.println(msg);
    delay(10000);  
  } 

<img width="1663" height="665" alt="image" src="https://github.com/user-attachments/assets/3ce3fd5f-ab06-4092-8c31-1fd7a0417e3c" />

VISULAIZACIÓN DE LA TEMPERATURA
#include <WiFi.h> 
#include <PubSubClient.h>  
const char* ssid = "Livebox7-281A-WiFi7"; 
const char* password = "QmF4pW6xQQcN"; 
const char* mqttServer = "test.mosquitto.org"; 
const int mqttPort = 1883; 
const char* mqttUser = ""; 
const char* mqttPassword = "";  
WiFiClient espClient; 
PubSubClient client(espClient); 

const int sensorPin = 7;

void setup() {    
  pinMode(sensorPin, INPUT);
  Serial.begin(115200);
  WiFi.begin(ssid, password);   
  Serial.println("...................................");   
   Serial.print("Conectando á WiFi.");   
   while (WiFi.status() != WL_CONNECTED)        
   {  delay(500);           
   Serial.print(".") ;        
   }   
  Serial.println("Connectado á rede WiFi!"); 
  client.setServer(mqttServer, mqttPort);   
  while (!client.connected())   
    {      Serial.println("Conectando ao broker MQTT...");       
        // IMPORTANTE: O ID de cliente da seguinte línea (NodoNAPIoT) debe ser “único”!!        
        if (client.connect("NodoNAPIoT", mqttUser, mqttPassword ))           
        Serial.println("Conectado ao broker MQTT!");        
        else        
        {   Serial.print("Erro ao conectar co broker: ");            
            Serial.print(client.state());            
            delay(2000);        
        }  
    }  
  }  
  void loop() {   
    client.loop();
    char msg[50];  
    int valor = (analogRead(sensorPin));
    int dat=(500 * val) /4096;; 
    Serial.println(dat);
    sprintf(msg, "VALOR TEMP: %d", dat);
    client.publish("Practica_2_devices_JGP", msg); 
    Serial.println(msg);
    delay(10000);  
  }

<img width="1190" height="237" alt="image" src="https://github.com/user-attachments/assets/302890c5-9e10-4728-ae7e-6b4aa3c59d4a" />


