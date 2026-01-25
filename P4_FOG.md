En esta última práctica del proyecto, vamos a adjuntar todo el código realizado para controlar los actuadores y obtener datos de los sensores. Además incluimos la conexión mediante con una Raspberry Pi 5. A continuación adjuntamos todo el código completo.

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
**FOG**

**Apartado 1: Conexión con FOG**. Implementamos la conexión con la Raspberry Pi 5 y mostramos los datos obtenidos por los sensores como podemos apreciar a continuación: 

![WhatsApp Image 2026-01-25 at 17 04 34](https://github.com/user-attachments/assets/ff71ec13-cea4-4a39-92dd-ac4b626b59a9)
Esta es la salida por monitor serie de la conexión fog y la muestra de los mensajes:

<img width="1212" height="201" alt="Captura de pantalla 2026-01-15 175802" src="https://github.com/user-attachments/assets/6402e65f-4b96-4cb5-9042-5dfc786be801" />

**Apartado 2:**
Incluir un dashboard que permita controlar los actuadores desde FOG. Para ello hemos implementado el control manual y automático de los actuadores, además de visualizar los datos por pantalla: 
Esto es todo lo que se ha implementado en node-red:
<img width="857" height="457" alt="image" src="https://github.com/user-attachments/assets/bd44aba9-003e-4d6d-ac8d-cd8f090bb4f3" />
Vemos que tenemos la visualización de los datos de los sensores obtenidos por pantalla, como se aprecia en la gráficas:
<img width="910" height="475" alt="image" src="https://github.com/user-attachments/assets/c573fef9-c0eb-4dbf-9fa9-eda2b6171e28" />
<img width="907" height="521" alt="image" src="https://github.com/user-attachments/assets/9e084e99-c85a-4a86-98c0-79825f8d1b60" />
<img width="904" height="437" alt="image" src="https://github.com/user-attachments/assets/3cd5b9ae-bf6f-4c44-84be-a6d2e94eea7e" />
<img width="917" height="488" alt="image" src="https://github.com/user-attachments/assets/89b49029-c9e4-403b-b208-cbf9321fec31" />

También se tiene un control manual de los actuadores, como en la anterior práctica P3 donde podemos encender y apagar tanto el buzzer como el relé. 
<img width="1897" height="282" alt="image" src="https://github.com/user-attachments/assets/6bdb1df6-0e03-4529-994a-965b7d26613b" />
Además se han incluido una configuración automática de una función en node-red, en las que se cambiarán los estados del relé y buzzer en función de los datos obtenidos por los sensores de forma automática. También hemos añadido funciones para controlar el ultimo valor de los actuadores, tanto si es manual como automático, para modificar los actuadores de forma correcta.
```
let p = msg.payload;

let estadoRelay  = context.get("estadoRelay")  || 1;
let estadoBuzzer = context.get("estadoBuzzer") || 0;

let tsRelay  = context.get("tsRelay")  || 0;
let tsBuzzer = context.get("tsBuzzer") || 0;

let temp = Number(p.temp);
let gas  = Number(p.gas);
let fire = Number(p.fire);
let pir  = Number(p.pir);

// Reglas automáticas
let autoRelay  = estadoRelay;
let autoBuzzer = estadoBuzzer;

if (fire === 1) {
  autoRelay = 0;
  autoBuzzer = 1;
}

if (gas > 4000) {
  autoRelay = 0;
  autoBuzzer = 1;
}

if (temp > 50) {
  autoBuzzer = 1;
}

const TIEMPO_MAX_INACTIVO = 10 * 60 * 1000;
let ahora = Date.now();
let ultimoMovimiento = context.get("ultimoMovimiento") || ahora;

if (pir === 1) {
  context.set("ultimoMovimiento", ahora);
  ultimoMovimiento = ahora;
}

if ((ahora - ultimoMovimiento) > TIEMPO_MAX_INACTIVO) {
  autoRelay = 0;
}

// SOLO actualizar si CAMBIA el estado
if (autoRelay !== estadoRelay) {
  estadoRelay = autoRelay;
  tsRelay = Date.now();
}

if (autoBuzzer !== estadoBuzzer) {
  estadoBuzzer = autoBuzzer;
  tsBuzzer = Date.now();
}

// guardar estado y timestamp
context.set("estadoRelay", estadoRelay);
context.set("estadoBuzzer", estadoBuzzer);
context.set("tsRelay", tsRelay);
context.set("tsBuzzer", tsBuzzer);

// salida
msg.payload = {
  relay: estadoRelay,
  buzzer: estadoBuzzer
};

return msg;
```

Ejemplo del control de estados de los actuadores :
<img width="1373" height="299" alt="image" src="https://github.com/user-attachments/assets/5a54d9d6-8d60-4caa-a855-d1df4a914d51" />

**Apartado 3:** Se añade al código de la práctica anterior un apartado que primero intente conexión con FOG y si esta no se consigue se continúa con Cloudnet. Esta es la parte del código de arriba al cual hace referencia esto:
```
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
```

Esto lo que hace es que al inicar la conexión se intente primero con fog y si esto no ocurre, lo intenta con cloudnet: 
<img width="1383" height="158" alt="image" src="https://github.com/user-attachments/assets/57c5c575-c071-4318-b42a-770793f65c18" />


