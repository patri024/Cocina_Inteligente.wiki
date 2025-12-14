**Relé + Buzzer**

#include <WiFi.h>
#include <PubSubClient.h>

// --- CONFIGURACIÓN DE REDE E ACTUADORES ---

// 1. WiFi
const char* ssid = "iPhone de Javi";
const char* password = "12345678";

// 2. Broker MQTT
const char* mqtt_server = "test.mosquitto.org";

// 3. PINS DE HARDWARE (Adaptado ao ESP32-S3)
const int relayPin = 38;  // Control do Relé (Cortar Fogón). Conectado a GPIO 38.
const int buzzerPin = 18; // Control do Buzzer (Alarma). Conectado a GPIO 18.

// 4. TÓPICOS DE SUBSCRIPCIÓN
const char* RELAY_TOPIC = "devices/NAPIoT-P2-Rec-JGP";
const char* BUZZER_TOPIC = "devices/NAPIoT-P2-Rec-JGP";

// Inicialización de obxectos para a comunicación
WiFiClient espClient;
PubSubClient client(espClient);


// --- FUNCIÓNS AUXILIARES DE CONEXIÓN ---

// Conecta o ESP32 á rede WiFi
void setup_wifi() {
  delay(10);
  Serial.begin(115200);
  Serial.print("Conectando a ");
  Serial.println(ssid);
  WiFi.begin(ssid, password);

  while (WiFi.status() != WL_CONNECTED) {
    delay(1000);
    Serial.print(".");
  }

  Serial.println("\nWiFi conectada!");
  Serial.print("IP: ");
  Serial.println(WiFi.localIP());
}

// Reconecta ao broker MQTT se a conexión cae
void reconnect() {
  while (!client.connected()) {
    Serial.print("Intentando conectar a broker MQTT...");
    // O ID de cliente debe ser único na rede
    if (client.connect("NodoNAPIoT-S3-Actuadores")) { 
      Serial.println("conectado!");
      
      // SUBSCrición aos dous tópicos de control para recibir ordes
      client.subscribe(RELAY_TOPIC);
      Serial.print("Subscrito: "); Serial.println(RELAY_TOPIC);
      
      client.subscribe(BUZZER_TOPIC);
      Serial.print("Subscrito: "); Serial.println(BUZZER_TOPIC);
      
    } else {
      Serial.print("erro na conexión: ");
      Serial.print(client.state());
      Serial.println(" -> Proba en 5s");
      delay(5000);
    }
  }
}

// --- LÓXICA PRINCIPAL DO ACTUADOR (CALLBACK) ---

// Función executada cando se recibe unha mensaxe MQTT dende FlowFuse
void callback(char* topic, byte* payload, unsigned int length) {
  Serial.print("Mensaxe recibida [");
  Serial.print(topic);
  Serial.print("] ");
  
  // Converte a mensaxe ('1' ou '0') a texto
  String message;
  for (int i=0; i < length; i++) {
    message += (char) payload[i];
  }
  Serial.println(message);

  // 1. Control do Relé (GPIO 38)
  if (strcmp(topic, RELAY_TOPIC) == 0) {
    if (message == "1") {
      digitalWrite(relayPin, HIGH); 
      Serial.println("-> Orde: CORTAR FOGÓN (Relé ON)");
    } else if (message == "0") {
      digitalWrite(relayPin, LOW); 
      Serial.println("-> Orde: HABILITAR FOGÓN (Relé OFF)");
    }
  } 
  
  // 2. Control do Buzzer (GPIO 18)
  else if (strcmp(topic, BUZZER_TOPIC) == 0) {
    if (message == "1") {
      digitalWrite(buzzerPin, HIGH); // Acende o Buzzer
      Serial.println("-> Orde: ALARMA SONORA ON");
    } else if (message == "0") {
      digitalWrite(buzzerPin, LOW);  // Apaga o Buzzer
      Serial.println("-> Orde: ALARMA SONORA OFF");
    }
  }
}

// --- CONFIGURACIÓN INICIAL ---

void setup() {
  // Inicializa a comunicación serie e os pins
  Serial.begin(115200);
  pinMode(relayPin, OUTPUT);
  pinMode(buzzerPin, OUTPUT);
  digitalWrite(relayPin, LOW);  // Actuadores comezan apagados
  digitalWrite(buzzerPin, LOW); 

  // Inicia a conexión coa rede e co broker MQTT
  setup_wifi();
  client.setServer(mqtt_server, 1883);
  client.setCallback(callback);
}

// --- BUCLE PRINCIPAL ---

void loop() {
  // Asegura que a conexión MQTT se mantén activa e escoita mensaxes
  if (!client.connected()) {
    reconnect();
  }
  client.loop(); // Procesa as mensaxes MQTT entrantes
}