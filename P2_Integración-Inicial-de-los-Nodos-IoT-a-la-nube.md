APARTADO 3: Desenvolver o código necesario para controlar os actuadores IoT hardware do proxecto grupal a través do dashboard remoto de Node-RED. 

```markdown

//Configuracion del LM35 y PIR para que se comunique con el flow fuse

#include <WiFi.h>
#include <PubSubClient.h>
//inicio de pir
byte sensorPin = 3;
byte indicator = 13;


// Credenciais da rede Wifi
const char* ssid = "Livebox7-281A-WiFi7";
const char* password = "QmF4pW6xQQcN";

// Configuración do broker MQTT
const char* mqtt_server = "test.mosquitto.org";
const int mqtt_port = 1883;
const char* mqtt_topic = "Practica_2_devices_JGP";

// Led que se acenderá/apagará
const int ledPin = LED_BUILTIN;


WiFiClient espClient;
PubSubClient client(espClient);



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

// Controlamos o estado do LED en fucnión da mensaxe
  if (message == "0") {
    digitalWrite(ledPin, LOW); // Apaga o LED
    Serial.println("LED OFF");
  } else if (message == "1") {
    digitalWrite(ledPin, HIGH); // Acende o LED
    Serial.println("LED ON");
  } else {
    Serial.println("Comando descoñecido");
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
// Configuración do pin do LED
  pinMode(ledPin, OUTPUT);
  digitalWrite(ledPin, LOW);
  // Configuración do porto serie
  Serial.begin(9600);
  // Conexión coa WiFi
  setup_wifi();
  // Configuración de MQTT
  client.setServer(mqtt_server, mqtt_port);
  client.setCallback(callback);
  //lm35-pir
  pinMode(sensorPin,INPUT);
  pinMode(indicator,OUTPUT);
}

void loop() {
    int val;
    int dat;
    //se configura LM35
    for (int i = 0;i<i+1; i++) {
      if(i % 2 == 0){
          val=analogRead(4);//Connect LM35 on Analog 0
          dat=(500 * val) /4096;;

          Serial.print("Temp:"); //Display the temperature on Serial monitor
          Serial.print(dat);
          Serial.println("C");
          delay(500); 


      }else{ //se configura PIR
        byte state = digitalRead(sensorPin);
        digitalWrite(indicator,state);
        if(state == 1)
        Serial.println("Somebody is in this area!");
        else if(state == 0)Serial.println("No one!");
        Serial.print (i);
        delay(500);
        }
      }
    
    
    
  // Verifica se o cliente está conectado
  if (!client.connected()) {
    reconnect();
  }
  client.loop();
}
```
Al ejecutar se observa en consola

<img width="344" height="193" alt="image" src="https://github.com/user-attachments/assets/a2384038-ef94-4269-ade3-36d815717b02" />
<img width="604" height="314" alt="image" src="https://github.com/user-attachments/assets/cf20a450-370b-4e01-b3c8-cdd546ba81f9" />

-----------------------------------------------------------------------------------------------------------------------------------









