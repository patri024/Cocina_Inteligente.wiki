APARTADO 4: Desenvolver o código necesario para controlar os actuadores IoT hardware do proxecto grupal a través do dashboard remoto de Node-RED.  
CODIGO DE CONTROL PARA LOS SENSORES DE LLAMA Y GAS :
```markdown

#include <WiFi.h> 
#include <PubSubClient.h> 
// Credenciais da rede Wifi 
const char* ssid = "Galaxy A22 5G31b2";
const char* password = "tbds6165"; 
// Configuración do broker MQTT 
const char* mqtt_server = "test.mosquitto.org"; 
const int mqtt_port = 1883; 
const char* mqtt_topic = "devices/NAPIoT-P2-Rec-JGP2"; 


//PIN
const int pinFire   = 5;    // Sensor fuego 
const int pinMQ2    = 4;    // MQ-2 
const int pinRelay  = 1;    // Relé
const int pinBuzzer = 42;   // Buzzer

//UMBRAL
const int gasThreshold = 300;

WiFiClient espClient; 
PubSubClient client(espClient);  

// Función para conectar á WiFi 
void setup_wifi() {   
  delay(10);   
  Serial.println();   
  Serial.print("Conectando a ");   
  Serial.println(ssid);    
  
  WiFi.begin(ssid, password);    
  
  while (WiFi.status() != WL_CONNECTED) {     
    delay(1000);     
    Serial.print(".");   
  }    
  
  Serial.println("");   
  Serial.println("WiFi conectada!");   
  Serial.println("IP: ");   
  Serial.println(WiFi.localIP()); 
}  
// Función de callback que procesa as mensaxes MQTT recibidas 
void callback(char* topic, byte* payload, unsigned int length) {   
  Serial.print("Mensaxe recibida[");   
  Serial.print(topic);   
  Serial.print("] ");    
  
  // Imprimese o payload da mensaxe   
  String message;   
  for (int i = 0; i < length; i++) {     
    message += (char)payload[i];   
  }   
  
  Serial.println(message);
      
// TODO CORRECTO
  if (message == "0") {
    Serial.println("ALL IS OKEY");
  }
  // Comando combinado: apagar relé + buzzer
  else if (message == "1") {
    digitalWrite(pinRelay, LOW);
    digitalWrite(pinBuzzer, LOW);
    Serial.println("RELE + BUZZER OFF");
  }
  // Comando individual BUZZER
  else if (message ==  "2") {
    Serial.println("BUZZER ON");
  }

}

// Reconecta co broker MQTT se se perde a conexión 
void reconnect() {   
  while (!client.connected()) {     
    Serial.print("Intentando conectar a broker MQTT...");          
    
    // Inténtase conectar indicando o ID do dispositivo     
    //IMPORTANTE: este ID debe ser único!     
    if (client.connect("NAPIoT-P2-Rec")) {       
      Serial.println("conectado!");              
      
      // Subscripción ao topic       
      client.subscribe(mqtt_topic);       
      Serial.println("Subscrito ao topic");     
    } else {       
      Serial.print("erro na conexión, erro=");       
      Serial.print(client.state());       
      Serial.println(" probando de novo en 5 segundos");       
      delay(5000);     
    }   
  } 
}  

void setup() {   

  // Configuración do pin 
  pinMode(pinFire, INPUT);
  pinMode(pinMQ2, INPUT);
  pinMode(pinRelay, OUTPUT);
  pinMode(pinBuzzer, OUTPUT);

  digitalWrite(pinRelay, LOW);
  digitalWrite(pinBuzzer, LOW);
  
  
  // Configuración do porto serie   
  Serial.begin(115200);    
  
  // Conexión coa WiFi   
  setup_wifi();    
  
  // Configuración de MQTT   
  client.setServer(mqtt_server, mqtt_port);   
  client.setCallback(callback); 
}  

void loop() {   
    
  if (!client.connected()) {     
    reconnect();   
  }   
  client.loop(); 

  int fire = digitalRead(pinFire);        
  int gas  = analogRead(pinMQ2);   

  String command = "0"; // default: todo OK

  if (fire == 0) {
    command = "1"; // apagar relé + buzzer
  } else if (gas > gasThreshold) {
    command = "2"; //buzzer
  }

  // Publicar comando en MQTT
  client.publish(mqtt_topic, command.c_str());

  // Debug
  Serial.print("Fuego: "); Serial.print(fire == 0 ? "DETECTADO" : "NO");
  Serial.print(" | Gas: "); Serial.println(gas);
  delay(5000); // cada 5 segundos
} 
```

CUANDO ESTA TODO OKEY:

<img width="886" height="633" alt="image" src="https://github.com/user-attachments/assets/252971ff-7de9-41da-ba82-ba778d497d23" />

CUANDO SE DETECTA LA PRESENSCIA DE FUEGO:

<img width="886" height="743" alt="image" src="https://github.com/user-attachments/assets/10ad33db-da48-4e8c-8a44-5d56e3d1899e" />

CUANDO SE DETECTA LA PRESENSCIA DE GAS:

<img width="886" height="746" alt="image" src="https://github.com/user-attachments/assets/3a6431c6-a80f-4f31-85bd-b2d951deb28b" />

```markdown

//Configuracion del LM35 y PIR arduino

 #include <WiFi.h> 
#include <PubSubClient.h> 
// Credenciais da rede Wifi 
const char* ssid = "Livebox7-281A-WiFi7";
const char* password = "QmF4pW6xQQcN"; 
// Configuración do broker MQTT 
const char* mqtt_server = "test.mosquitto.org"; 
const int mqtt_port = 1883; 
const char* mqtt_topic = "devices/NAPIoT-P2-Rec-JGP2"; 


//PIN
byte sensorPin = 3;
byte indicator = 13;
const int pintemp   = 7;    // Lm35 
const int pinRelay  = 1;    // Relé
const int pinBuzzer = 42;   // Buzzer

//UMBRAL
const int tempThreshold = 50;

WiFiClient espClient; 
PubSubClient client(espClient);  

// Función para conectar á WiFi 
void setup_wifi() {   
  delay(10);   
  Serial.println();   
  Serial.print("Conectando a ");   
  Serial.println(ssid);    
  
  WiFi.begin(ssid, password);    
  
  while (WiFi.status() != WL_CONNECTED) {     
    delay(1000);     
    Serial.print(".");   
  }    
  
  Serial.println("");   
  Serial.println("WiFi conectada!");   
  Serial.println("IP: ");   
  Serial.println(WiFi.localIP()); 
}  
// Función de callback que procesa as mensaxes MQTT recibidas 
void callback(char* topic, byte* payload, unsigned int length) {   
  Serial.print("Mensaxe recibida[");   
  Serial.print(topic);   
  Serial.print("] ");    
  
  // Imprimese o payload da mensaxe   
  String message;   
  for (int i = 0; i < length; i++) {     
    message += (char)payload[i];   
  }   
  
  Serial.println(message);
      
// TODO CORRECTO
  if (message == "0") {
    Serial.println("ALL IS OKEY");
  }
  // Comando combinado: apagar relé 
  else if (message == "1") {
    digitalWrite(pinRelay, LOW);
    Serial.println("RELE + BUZZER OFF");
  }
  // Comando individual BUZZER
  else if (message ==  "2") {
    Serial.println("BUZZER ON");
  }

}

// Reconecta co broker MQTT se se perde a conexión 
void reconnect() {   
  while (!client.connected()) {     
    Serial.print("Intentando conectar a broker MQTT...");          
    
    // Inténtase conectar indicando o ID do dispositivo     
    //IMPORTANTE: este ID debe ser único!     
    if (client.connect("NAPIoT-P2-Rec")) {       
      Serial.println("conectado!");              
      
      // Subscripción ao topic       
      client.subscribe(mqtt_topic);       
      Serial.println("Subscrito ao topic");     
    } else {       
      Serial.print("erro na conexión, erro=");       
      Serial.print(client.state());       
      Serial.println(" probando de novo en 5 segundos");       
      delay(5000);     
    }   
  } 
}  

void setup() {   

  // Configuración do pin 
  pinMode(sensorPin, INPUT);
  pinMode(pintemp, INPUT);
  pinMode(pinRelay, OUTPUT);
  pinMode(pinBuzzer, OUTPUT);

  digitalWrite(pinRelay, LOW);
  digitalWrite(pinBuzzer, LOW);
  
  
  // Configuración do porto serie   
  Serial.begin(9600);    
  
  // Conexión coa WiFi   
  setup_wifi();    
  
  // Configuración de MQTT   
  client.setServer(mqtt_server, mqtt_port);   
  client.setCallback(callback); 
}  

void loop() {   
    
  if (!client.connected()) {     
    reconnect();   
  }   
  client.loop(); 

  int pir = digitalRead(sensorPin);        
  int temp  = analogRead(sensortemp);   

  String command = "0"; // default: todo OK

  if (pir == 0) {
    command = "1"; // apagar relé 
  } else if (temp > tempThreshold) {
    command = "2"; //buzzer
  }

  // Publicar comando en MQTT
  client.publish(mqtt_topic, command.c_str());

  // Debug
  Serial.print("pir: "); Serial.print(pir == 0 ? "DETECTADO" : "NO");
  Serial.print(" | temp: "); Serial.println(temp);
  delay(5000); // cada 5 segundos
} 
```
Al ejecutar se observa en consola

<img width="1181" height="355" alt="image" src="https://github.com/user-attachments/assets/2991747a-0221-4bf0-b901-38027a3bd330" />


