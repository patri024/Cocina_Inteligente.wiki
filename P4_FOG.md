```
#include <WiFi.h>
#include <PubSubClient.h>
#include <ArduinoJson.h>

//wifi
const char* ssid = "Galaxy A22 5G31b2";
const char* password = "tbds6165";

//fog
const char* mqttFogServer = "10.247.169.155";
const int   mqttFogPort   = 1883;
const char* mqttUserFOG = "admin";
const char* mqttPasswordFOG = "12345678";

//cloud
const char* mqttCloudServer = "10.198.180.129";
const int   mqttCloudPort   = 1883;
const char* mqttUserCloud = "";
const char* mqttPasswordCloud = "";

const char* TOPIC_SENSOR_CLOUD = "NAPIoT/CLOUD/P3";
const char* TOPIC_SENSOR_FOG   = "NAPIoT/FOG/P3";
const char* TOPIC_RELE   = "devices/NAPIoT-P3/Relay-Control";
const char* TOPIC_BUZZER = "devices/NAPIoT-P3/Buzzer-Control";
const char* TOPIC_ACTUADORES = "devices/NAPIoT-P3/Actuadores";

//pin
const int pinFire   = 5;
const int pinMQ2    = 4;
const int pinPir    = 10;
const int pinTemp   = 3;

const int relayPin  = 38;
const int buzzerPin = 8;

WiFiClient espClient;
PubSubClient client(espClient);

bool usandoFog = false;

unsigned long lastPublish = 0;
const unsigned long publishInterval = 9000;

// Variables para mantener estado manual
bool estadoRelayManual = false;
bool estadoBuzzerManual = false;

void callback(char* topic, byte* payload, unsigned int length) {
  String message = "";
  for (unsigned int i = 0; i < length; i++) {
    message += (char)payload[i];
  }

  // 1) CONTROL MANUAL
  if (String(topic) == TOPIC_RELE) {
    estadoRelayManual = (message == "on" || message == "1" || message == "true");
    Serial.print("MANUAL - RELAY: ");
    Serial.println(estadoRelayManual ? "ON" : "OFF");
  }

  if (String(topic) == TOPIC_BUZZER) {
    estadoBuzzerManual = (message == "on" || message == "1" || message == "true");
    Serial.print("MANUAL - BUZZER: ");
    Serial.println(estadoBuzzerManual ? "ON" : "OFF");
  }

  // 2) CONTROL AUTOMÁTICO (JSON)
  if (String(topic) == TOPIC_ACTUADORES) {
    DynamicJsonDocument doc(1024);
    deserializeJson(doc, message);

    int buzzer = doc["buzzer"];
    int relay  = doc["relay"];

    Serial.print("AUTOMÁTICO - BUZZER: ");
    Serial.print(buzzer);
    Serial.print(" | RELAY: ");
    Serial.println(relay);

    // Prioridad automática (si auto manda ON, enciende siempre)
    if (buzzer == 1) estadoBuzzerManual = true;
    if (relay == 1)  estadoRelayManual  = true;
  }

  // Aplicar estados al hardware
  digitalWrite(relayPin, estadoRelayManual ? HIGH : LOW);
  digitalWrite(buzzerPin, estadoBuzzerManual ? HIGH : LOW);
}

bool conectarMQTT() {
  client.setServer(mqttFogServer, mqttFogPort);
  Serial.println("Intentando conectar a FOG...");

  if (client.connect("NodoNAPIoT_P3_FOG", mqttUserFOG, mqttPasswordFOG)) {
    Serial.println("Conectado a FOG");
    usandoFog = true;
    return true;
  }

  client.setServer(mqttCloudServer, mqttCloudPort);
  Serial.println("Intentando conectar a CLOUD...");

  if (client.connect("NodoNAPIoT_P3_CLOUD", mqttUserCloud, mqttPasswordCloud)) {
    Serial.println("Conectado a CLOUD");
    usandoFog = false;
    return true;
  }

  return false;
}

void setup() {
  Serial.begin(115200);

  pinMode(pinMQ2, INPUT);
  pinMode(pinFire, INPUT);
  pinMode(pinPir, INPUT);
  pinMode(pinTemp, INPUT);

  pinMode(relayPin, OUTPUT);
  pinMode(buzzerPin, OUTPUT);
  digitalWrite(relayPin, LOW);
  digitalWrite(buzzerPin, LOW);

  WiFi.begin(ssid, password);
  while (WiFi.status() != WL_CONNECTED) delay(500);

  client.setCallback(callback);

  while (!conectarMQTT()) {
    delay(3000);
  }

  client.subscribe(TOPIC_RELE);
  client.subscribe(TOPIC_BUZZER);
  client.subscribe(TOPIC_ACTUADORES);
}

void loop() {
  if (!client.connected()) {
    conectarMQTT();
  }
  client.loop();

  if (millis() - lastPublish >= publishInterval) {
    lastPublish = millis();

    int valorGas  = analogRead(pinMQ2);
    int valorFire = digitalRead(pinFire);
    int pir       = digitalRead(pinPir);

    int adc = analogRead(pinTemp);
    float volt = (adc * 3.3f) / 4095.0f;
    float tempC = volt * 100.0f;

    const char* estadoFire = (valorFire == 0) ? "No Fire detected !!!" : " Fire detected !!!";
    const char* msgOcup   = (pir == 0) ? "cuarto ocupado" : "cuarto libre";
    const char* msgTemp   = (tempC >= 30.0f) ? "alta temperatura" : "temperatura normal";

    char payload[512];
    snprintf(payload, sizeof(payload),
      "{\"pir\":%d,"
      "\"temp\":%.2f,"
      "\"estado\":\"%s\","
      "\"estadoTemp\":\"%s\","
      "\"gas\":%d,"
      "\"fire\":%d,"
      "\"estadoFire\":\"%s\"}",
      pir, tempC, msgOcup, msgTemp, valorGas, valorFire, estadoFire
    );

    const char* topic = usandoFog ? TOPIC_SENSOR_FOG : TOPIC_SENSOR_CLOUD;
    client.publish(topic, payload, true);

    Serial.print("Publicado en ");
    Serial.println(usandoFog ? "FOG" : "CLOUDLET");
    Serial.println(payload);

    delay(5000);
  }
}

```