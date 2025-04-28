# Configuración experimental
### Hardware utilizado

![image](https://github.com/user-attachments/assets/062d8f09-f01d-4978-bc02-2055840aad44)

### Software y protocolos

* ESP32: FreeRTOS + Arduino Core (PlatformIO).
* Raspberry Pi: Mosquitto (MQTT Broker) + Python 3.9.
* Comunicación: MQTT (local) y HTTP (nube).
* Dashboard: Ubidots (plan gratuito).

### Código ESP 32
`#include <WiFi.h>`

`#include <Wire.h>`

`#include <OneWire.h>`

`#include <DallasTemperature.h>`

`#include <freertos/FreeRTOS.h>`

`#include <freertos/task.h>`

`#include <freertos/semphr.h>`

`#include <PubSubClient.h>`

`// Definición de pines`

`#define ONE_WIRE_BUS 13`

`#define BUZZER_PIN 12`

`#define FLAME_SENSOR_PIN 32`

`#define GAS_SENSOR_PIN 34`

`#define RGB_RED_PIN 33`

`#define RGB_GREEN_PIN 25`

`#define RGB_BLUE_PIN 26`





`// Configuración de sensores`

`OneWire oneWire(ONE_WIRE_BUS);`

`DallasTemperature sensors(&oneWire);`



`// Datos WiFi y servidor`

`const char* ssid = ""Esteban-A55;`

`const char* password = "Esteban1234";`

`WiFiServer server(80);`



`// MQTT Configuration`

`const char* mqtt_server = "192.168.196.122";`

`WiFiClient espClient;`

`PubSubClient mqttClient(espClient);`

`// Estructura para datos compartidos protegidos por semáforo`

`typedef struct {`

`  float tempC;`

`  int gasValue;`

`  bool flameDetected;`

`  bool alertaMedia;`

`  bool alertaMediaAlta;`

`  bool incendio;`

`  String razonAlerta;`

`  float tempInicial;`

`  int gasInicial;`

`  bool lcdOn;`

`  bool buzzerGlobalOn;`

`  bool rgbOn;`

`} SharedData;`

`SharedData sharedData;`

`SemaphoreHandle_t xSemaphore;`

`// Registro de los últimos 10 datos`

`#define MAX_REGISTROS 10`

`String registros[MAX_REGISTROS];`

`int registroIndex = 0;`

`// Variables para patrón del buzzer`

`unsigned long lastBuzzerToggle = 0;`

`bool buzzerOnState = false;`

`// Variables para el temporizador de alertas`

`unsigned long tempAlertaStartTime = 0;`

`unsigned long gasAlertaStartTime = 0;`

`unsigned long flameAlertaStartTime = 0;`

`const unsigned long ALERTA_DURACION_INCENDIO = 5000;`

`// MQTT Callback function`

`void callback(char* topic, byte* payload, unsigned int length) {`

`  Serial.print("Mensaje recibido en el tópico: ");`

`  Serial.println(topic);`

`  String message;`

`  for (unsigned int i = 0; i < length; i++) {`

`    message += (char)payload[i];`

`  }`

`  Serial.print("Contenido: ");`

`  Serial.println(message);`

`  if (String(topic) == "esp32/alarma") {`

`    if (message == "ON") {`

`      if (xSemaphoreTake(xSemaphore, portMAX_DELAY) == pdTRUE) {`

`        sharedData.buzzerGlobalOn = true;`

`        xSemaphoreGive(xSemaphore);`

`      }`

`      Serial.println("Alarma activada por MQTT");`

`    } else if (message == "OFF") {`

`      if (xSemaphoreTake(xSemaphore, portMAX_DELAY) == pdTRUE) {`

`        sharedData.buzzerGlobalOn = false;`

`        xSemaphoreGive(xSemaphore);`

`      }`

`      Serial.println("Alarma desactivada por MQTT");`

`    }`

`  }`

`  if (String(topic) == "esp32/led") {`

`    if (message == "ON") {`

`      if (xSemaphoreTake(xSemaphore, portMAX_DELAY) == pdTRUE) {`

`        sharedData.rgbOn = true;`

`        xSemaphoreGive(xSemaphore);`

`        Serial.println("LED activada por MQTT");`

`      }`

`    } else if (message == "OFF") {`

`      if (xSemaphoreTake(xSemaphore, portMAX_DELAY) == pdTRUE) {`

`        sharedData.rgbOn = false;`

`        xSemaphoreGive(xSemaphore);`

`        Serial.println("LED desactivado por MQTT");`

`      }`

`    }`

`  }`

`}`



`// MQTT Reconnect function`

`void reconnectMQTT() {`

`  while (!mqttClient.connected()) {`

`    Serial.print("Intentando conexión MQTT...");`

`    if (mqttClient.connect("ESP32Publisher")) {`

`      Serial.println("Conectado al broker MQTT");`

`      mqttClient.subscribe("esp32/alarma");`

`      mqttClient.subscribe("esp32/led");`

`    } else {`

`      Serial.print("Fallo, rc=");`

`      Serial.print(mqttClient.state());`

`      Serial.println(" Reintentando en 5s...");`

`      delay(5000);`

`    }`

`  }`

`}`



`void actualizarEstado() {`

`  sensors.requestTemperatures();`

`  float currentTemp = sensors.getTempCByIndex(0);`

`  int currentGas = analogRead(GAS_SENSOR_PIN);`

`  bool currentFlame = (digitalRead(FLAME_SENSOR_PIN) == LOW);`

`  bool tempAltaAhora = (currentTemp >= sharedData.tempInicial + 5);`

`  bool gasAltoAhora = (currentGas >= sharedData.gasInicial + 100);`

`  bool llamaAhora = currentFlame;`

`  String currentRazon = "Normal";`

`  bool currentAlertaMedia = false;`

`  bool currentAlertaMediaAlta = false;`

`  bool currentIncendio = false;`

`  // Verificar condiciones sostenidas`

`  if (tempAltaAhora) {`

`    if (tempAlertaStartTime == 0) {`

`      tempAlertaStartTime = millis();`

`    } else if (millis() - tempAlertaStartTime >= ALERTA_DURACION_INCENDIO) {`

`      currentIncendio = true;`

`      currentRazon = "INCENDIO: Temp alta sostenida";`

`    }`

`  } else {`

`    tempAlertaStartTime = 0;`

`  }`

`  if (gasAltoAhora) {`

`    if (gasAlertaStartTime == 0) {`

`      gasAlertaStartTime = millis();`

`    } else if (millis() - gasAlertaStartTime >= ALERTA_DURACION_INCENDIO) {`

`      currentIncendio = true;`

`      currentRazon = "INCENDIO: Gas alto sostenido";`

`    }`

`  } else {`

`    gasAlertaStartTime = 0;`

`  }`

`  if (llamaAhora) {`


`    if (flameAlertaStartTime == 0) {`

`      flameAlertaStartTime = millis();`

`    } else if (millis() - flameAlertaStartTime >= ALERTA_DURACION_INCENDIO) {`

`      currentIncendio = true;`

`      currentRazon = "INCENDIO: Llama detectada sostenida";`

`    }`

`  } else {`

`    flameAlertaStartTime = 0;`

`  }`

`  // Si no hay incendio, evaluar alertas normales`

`  if (!currentIncendio) {`

`    if (tempAltaAhora || gasAltoAhora || llamaAhora) {`

`      currentAlertaMediaAlta = true;`

`      currentRazon = "Alerta alta: ";`

`      if (tempAltaAhora) currentRazon += "Temp alta ";`

`      if (gasAltoAhora) currentRazon += "Gas alto ";`

`      if (llamaAhora) currentRazon += "Llama detectada";`

`    } else if (currentTemp >= sharedData.tempInicial + 3 || currentGas >= sharedData.gasInicial + 50) {`

`      currentAlertaMedia = true;`

`      currentRazon = "Alerta media: ";`

`      if (currentTemp >= sharedData.tempInicial + 3) currentRazon += "Temp moderada ";`

`      if (currentGas >= sharedData.gasInicial + 50) currentRazon += "Gas moderado";`

`    }`

`  }`



`  // Actualizar datos compartidos de forma segura`

`  if (xSemaphoreTake(xSemaphore, portMAX_DELAY) == pdTRUE) {`

`    sharedData.tempC = currentTemp;`

`    sharedData.gasValue = currentGas;`

`    sharedData.flameDetected = currentFlame;`

`    sharedData.alertaMedia = currentAlertaMedia;`

`    sharedData.alertaMediaAlta = currentAlertaMediaAlta;`

`    sharedData.incendio = currentIncendio;`

`    sharedData.razonAlerta = currentRazon;`

`    xSemaphoreGive(xSemaphore);`

`  }`



`  // Almacenar registro (no necesita semáforo porque solo escribe una tarea)`

`  String reg = "Temp: " + String(currentTemp) + "C, Gas: " + String(currentGas) + `

`               ", Llama: " + (currentFlame ? "SI" : "NO") + ", Estado: " + currentRazon;`

`  registros[registroIndex] = reg;`

`  registroIndex = (registroIndex + 1) % MAX_REGISTROS;`



`  // Publicar datos por MQTT`

`  String payload = "{\"temperatura\":";`

`  payload += String(currentTemp, 1);`

`  payload += ",\"gas\":";`

`  payload += String(currentGas);`

`  payload += ",\"llama\":";`

`  payload += (currentFlame ? "true" : "false");`

`  payload += ",\"estado\":\"";`

`  payload += currentRazon;`

`  payload += "\"}";`



`  mqttClient.publish("fire/data", (char*) payload.c_str());`

`}`



`void actualizarRGB() {`

`  bool localRgbOn, localIncendio, localAlertaMediaAlta, localAlertaMedia;`

`  if (xSemaphoreTake(xSemaphore, portMAX_DELAY) == pdTRUE) {`

`    localRgbOn = sharedData.rgbOn;`

`    localIncendio = sharedData.incendio;`

`    localAlertaMediaAlta = sharedData.alertaMediaAlta;`

`    localAlertaMedia = sharedData.alertaMedia;`

`    xSemaphoreGive(xSemaphore);`

`  }`

`  if (localRgbOn) {`

`    if (localIncendio) {`

`      analogWrite(RGB_RED_PIN, 0);`

`      analogWrite(RGB_GREEN_PIN, 255);`

`      analogWrite(RGB_BLUE_PIN, 255);`

`    } else if (localAlertaMediaAlta) {`

`      analogWrite(RGB_RED_PIN, 0);`

`      analogWrite(RGB_GREEN_PIN, 90);`

`      analogWrite(RGB_BLUE_PIN, 255);`

`    } else if (localAlertaMedia) {`

`      analogWrite(RGB_RED_PIN, 0);`

`      analogWrite(RGB_GREEN_PIN, 0);`

`      analogWrite(RGB_BLUE_PIN, 255);`

`    } else {`

`      analogWrite(RGB_RED_PIN, 255);`

`      analogWrite(RGB_GREEN_PIN, 0);`

`      analogWrite(RGB_BLUE_PIN, 255);`

`    }`

`  } else {`

`    analogWrite(RGB_RED_PIN, 0);`

`    analogWrite(RGB_GREEN_PIN, 0);`

`    analogWrite(RGB_BLUE_PIN, 0);`

`  }`

`}`

`void actualizarBuzzer() {`

`  bool localBuzzerOn, localIncendio, localAlertaMediaAlta, localAlertaMedia;`

`  if (xSemaphoreTake(xSemaphore, portMAX_DELAY) == pdTRUE) {`

`    localBuzzerOn = sharedData.buzzerGlobalOn;`

`    localIncendio = sharedData.incendio;`

`    localAlertaMediaAlta = sharedData.alertaMediaAlta;`

`    localAlertaMedia = sharedData.alertaMedia;`

`    xSemaphoreGive(xSemaphore);`

`  }`

`  unsigned long currentMillis = millis();`

`  if (!localBuzzerOn || !(localIncendio || localAlertaMediaAlta || localAlertaMedia)) {`

`    digitalWrite(BUZZER_PIN, HIGH);`

`    return;`

`  }`

`  if (localIncendio) {`

`    digitalWrite(BUZZER_PIN, LOW);`

`  } else if (localAlertaMediaAlta) {`

`    if (currentMillis - lastBuzzerToggle >= 2000UL) {`

`      lastBuzzerToggle = currentMillis;`

`      buzzerOnState = !buzzerOnState;`

`    }`

`    digitalWrite(BUZZER_PIN, buzzerOnState ? LOW : HIGH);`

`  } else if (localAlertaMedia) {`

`    if (currentMillis - lastBuzzerToggle >= 4000UL) {`

`      lastBuzzerToggle = currentMillis;`

`      buzzerOnState = !buzzerOnState;`

`    }`

`    digitalWrite(BUZZER_PIN, buzzerOnState ? LOW : HIGH);`

`  }`

`}`



`void sensorTask(void* pvParameters) {`

`  if (xSemaphoreTake(xSemaphore, portMAX_DELAY) == pdTRUE) {`

`    sensors.requestTemperatures();`

`    sharedData.tempInicial = sensors.getTempCByIndex(0);`

`    sharedData.gasInicial = analogRead(GAS_SENSOR_PIN);`

`    xSemaphoreGive(xSemaphore);`

`  }`

`  while (1) {`

`    if (!mqttClient.connected()) {`

`      reconnectMQTT();`

`    }`

`    mqttClient.loop();`

`    actualizarEstado();`

`    actualizarRGB();`

`    actualizarBuzzer();`

`    Serial.print("Temp: ");`

`    Serial.print(sharedData.tempC);`

`    Serial.print("C, Gas: ");`

`    Serial.print(sharedData.gasValue);`

`    Serial.print(", Llama: ");`

`    Serial.print(sharedData.flameDetected ? "SI" : "NO");`

`    Serial.print(", Estado: ");`

`    Serial.println(sharedData.razonAlerta);`

`    vTaskDelay(pdMS_TO_TICKS(1000));`

`  }`

`}`



`void setup() {`

`  Serial.begin(115200);`

`  Wire.begin(21, 22);`

`  delay(2000);`

`  pinMode(BUZZER_PIN, OUTPUT);`

`  pinMode(RGB_RED_PIN, OUTPUT);`

`  pinMode(RGB_GREEN_PIN, OUTPUT);`

`  pinMode(RGB_BLUE_PIN, OUTPUT);`

`  pinMode(FLAME_SENSOR_PIN, INPUT);`

`  digitalWrite(BUZZER_PIN, HIGH);`

`  xSemaphore = xSemaphoreCreateMutex();`

`  if (xSemaphore == NULL) {`

`    Serial.println("Error al crear el semáforo");`

`    while(1);`

`  }`

`  sharedData.lcdOn = true;`

`  sharedData.buzzerGlobalOn = true;`

`  sharedData.rgbOn = true;`

`  WiFi.begin(ssid, password);`

`  while (WiFi.status() != WL_CONNECTED) {`

`    delay(500);`

`    Serial.print(".");`

`  }`

`  Serial.print(WiFi.localIP());`

`  server.begin();`

`  sensors.begin();`

`  mqttClient.setServer(mqtt_server, 1883);`

`  mqttClient.setCallback(callback);`

`  xTaskCreate(sensorTask, "SensorTask", 4096, NULL, 1, NULL);`

`}`

`void loop() {`

`  WiFiClient client = server.available();`

`  if (client) {`

`    String request = client.readStringUntil('\r');`

`    client.flush();`

`    if (request.indexOf("/offLCD") != -1) {`

`      if (xSemaphoreTake(xSemaphore, portMAX_DELAY) == pdTRUE) {`

`        sharedData.lcdOn = false;`

`        xSemaphoreGive(xSemaphore);`

`      }`

`    }`

`    if (request.indexOf("/onLCD") != -1) {`

`      if (xSemaphoreTake(xSemaphore, portMAX_DELAY) == pdTRUE) {`

`        sharedData.lcdOn = true;`

`        xSemaphoreGive(xSemaphore);`

`      }`

`    }`

`    if (request.indexOf("/offBuzzer") != -1) {`

`      if (xSemaphoreTake(xSemaphore, portMAX_DELAY) == pdTRUE) {`

`        sharedData.buzzerGlobalOn = false;`

`        xSemaphoreGive(xSemaphore);`

`      }`

`    }`

`    if (request.indexOf("/onBuzzer") != -1) {`

`      if (xSemaphoreTake(xSemaphore, portMAX_DELAY) == pdTRUE) {`

`        sharedData.buzzerGlobalOn = true;`

`        xSemaphoreGive(xSemaphore);`

`      }`

`    }`

`    if (request.indexOf("/offRGB") != -1) {`

`      if (xSemaphoreTake(xSemaphore, portMAX_DELAY) == pdTRUE) {`

`        sharedData.rgbOn = false;`

`        xSemaphoreGive(xSemaphore);`

`      }`

`    }`

`    if (request.indexOf("/onRGB") != -1) {`

`      if (xSemaphoreTake(xSemaphore, portMAX_DELAY) == pdTRUE) {`

`        sharedData.rgbOn = true;`

`        xSemaphoreGive(xSemaphore);`

`      }`

`    }`

`    float localTemp;`

`    int localGas;`

`    bool localFlame;`

`    String localRazon;`

`    if (xSemaphoreTake(xSemaphore, portMAX_DELAY) == pdTRUE) {`

`      localTemp = sharedData.tempC;`

`      localGas = sharedData.gasValue;`

`      localFlame = sharedData.flameDetected;`

`      localRazon = sharedData.razonAlerta;`

`      xSemaphoreGive(xSemaphore);`

`    }`

`    client.print(F("HTTP/1.1 200 OK\r\nContent-Type: text/html\r\n\r\n"));`

`    client.print(F("<!DOCTYPE html><html lang='es'><head>"`

`                   "<meta charset='UTF-8'><meta name='viewport' content='width=device-width, initial-scale=1.0'>"`

`                   "<title>ESP32 Sensor Data</title>"`

`                   "<style>"`

`                   "*{margin:0;padding:0;box-sizing:border-box;}" `

`                   "body{font-family:'Segoe UI',Arial,sans-serif;height:fit-content;width:100%;"`

`                   "background:linear-gradient(to bottom,#f8ffe8 0%,#e3f5ab 33%,#b7df2d 100%);color:white;text-align:center;}"`

`                   ".info-container{margin-top:20px;background:rgba(0,0,0,0.093);color:white;display:flex;"`

`                   "width:fit-content;flex-direction:column;justify-self:center;padding:10px;border-radius:10px;"`

`                   "text-shadow:1px 1px 1px rgba(0,0,0,0.192);}"`

`                   ".info-container h3{font-size:1.5em;margin:1px;}"`

`                   ".btn-container{display:flex;justify-content:center;margin-top:8px;}"`

`                   "h1{color:black;font-weight:800;}"`

`                   "h2{margin-top:20px;color:white;font-weight:800;text-shadow:1px 1px 1px rgba(0,0,0,0.274);}"`

`                   "p{font-size:1.2em;}"`

`                   ".elementOn{background:linear-gradient(to bottom,#b7deed 0%,#71ceef 50%,#21b4e2 51%,#b7deed 100%);border-radius:8px 0 0 8px;}"`

`                   ".elementOff{background:linear-gradient(to bottom,#f3c5bd 0%,#e86c57 50%,#ea2803 51%,#ff6600 75%,#c72200 100%);border-radius:0 8px 
8px 0;}"`

`                   ".btn{flex:1;max-width:180px;border:none;padding:10px 20px;color:white;font-size:1em;cursor:pointer;transition:all 200ms;"`

`                   "text-shadow:1px 1px 1px rgba(0,0,0,0.692);}"`

`                   ".btn:hover{filter:brightness(1.1);} .btn:active{filter:brightness(0.9);}"`

`                   "table{margin:20px auto;border-collapse:collapse;width:80%;max-width:600px;background:rgba(255,255,255,0.1);border-
radius:10px;overflow:hidden;}"`

`                   "th,td{padding:10px;border-bottom:1px solid rgba(255,255,255,0.275);text-shadow:1px 1px 1px rgba(0,0,0,0.338);}"`

`                   "th{background:linear-gradient(to bottom,#a9db80 0%,#96c56f 100%);color:white;text-shadow:1px 1px 1px rgba(0,0,0,0.692);}"`

`                   "</style></head><body>"));`



`    client.print(F("<h1>ESP32 Sensor Data</h1>"`

`                   "<article class='info-container'>"`

`                   "<h3>Datos Actuales</h3>"));`

`    client.print(F("<p><b>Temperatura:</b> "));`

`    client.print(localTemp);`

`    client.print(F(" C°</p>"));`

`    client.print(F("<p><b>Gas:</b> "));`

`    client.print(localGas);`

`    client.print(F("</p>"));`

`    client.print(F("<p><b>Llama:</b> "));`

`    client.print(localFlame ? "SI" : "NO");`

`    client.print(F("</p>"));`

`    client.print(F("<p><b>Estado: "));`

`    client.print(localRazon);`

`    client.print(F("</b></p></article>"));`



`    client.print(F("<div class='btn-container'>"`

`                   "<a href='/onLCD'><button class='elementOn btn'>Encender LCD</button></a>"`

`                   "<a href='/offLCD'><button class='btn elementOff'>Apagar LCD</button></a></div>"));`



`    client.print(F("<div class='btn-container'>"`

`                   "<a href='/onBuzzer'><button class='elementOn btn'>Encender Buzzer</button></a>"`

`                   "<a href='/offBuzzer'><button class='btn elementOff'>Apagar Buzzer</button></a></div>"));`



`    client.print(F("<div class='btn-container'>"`

`                   "<a href='/onRGB'><button class='elementOn btn'>Encender RGB</button></a>"`

`                   "<a href='/offRGB'><button class='btn elementOff'>Apagar RGB</button></a></div>"));`



`    client.print(F("<h2>Últimos Registros</h2><table><tr><th>Registro</th></tr>"));`

`    for (int i = 0; i < MAX_REGISTROS; i++) {`

`      int idx = (registroIndex - 1 - i + MAX_REGISTROS) % MAX_REGISTROS;`

`      if (registros[idx] != "") {`

`        client.print(F("<tr><td>"));`

`        client.print(registros[idx]);`

`        client.print(F("</td></tr>"));`

`      }`

`    }`

`    client.print(F("</table></body></html>"));`

`    client.print("<meta http-equiv='refresh' content='1'>");`

`    client.stop();`

`  }`
`}`

Explicación del Proyecto ESP32 IoT (Detección de Incendios)

1.  TOMA DE DATOS

La toma de datos ocurre en la función `actualizarEstado()`, que corre cada 1 segundo en la tarea `sensorTask()`.

Dentro de `actualizarEstado()`:
* Se lee la temperatura:
  `sensors.requestTemperatures();
   float currentTemp = sensors.getTempCByIndex(0);`
* Se lee el gas (ADC analógico):
  `int currentGas = analogRead(GAS_SENSOR_PIN);`
* Se detecta la llama (LOW significa llama detectada):
  `bool currentFlame = (digitalRead(FLAME_SENSOR_PIN) == LOW);`

Luego, compara esos valores con los valores iniciales `tempInicial` y `gasInicial` para detectar alerta media, alerta alta o incendio.

---

2.  SEMÁFOROS (MUTEX)

El semáforo `xSemaphore` protege el acceso a `sharedData`.

Antes de leer o modificar `sharedData`, se usa:
`if (xSemaphoreTake(xSemaphore, portMAX_DELAY) == pdTRUE) {
    // Acceso seguro
    ...
    xSemaphoreGive(xSemaphore);
}`

Esto asegura que solo un proceso acceda a los datos a la vez.

---

3.  SHARED DATA

`SharedData` es una estructura `struct` que almacena:
* `tempC`: Última temperatura leída.
* `gasValue`: Última lectura de gas.
* `flameDetected`: Si se detectó llama.
* `alertaMedia`, `alertaMediaAlta`, `incendio`: Estados de alerta.
* `razonAlerta`: Descripción textual del estado.
* `tempInicial`, `gasInicial`: Valores iniciales de referencia.
* `lcdOn`, `buzzerGlobalOn`, `rgbOn`: Estado de actuadores.

Toda la lógica del sistema se basa en `sharedData`.

---

4. PÁGINA LOCAL

Cuando un navegador se conecta al ESP32:
* El ESP32 procesa la petición.
* Si detecta comandos (`/onLCD`, `/offBuzzer`, etc.), cambia el estado en `sharedData`.
* Genera una página web HTML que muestra:
  * Temperatura actual
  * Nivel de gas
  * Estado de llama
  * Estado actual del sistema
  * Botones para controlar LCD, buzzer y RGB
  * Tabla con los últimos 10 registros

La página se refresca automáticamente cada segundo usando:
`<meta http-equiv='refresh' content='1'>`

---

5.  MQTT CALLBACKS

Cuando el ESP32 recibe mensajes MQTT, ejecuta la función `callback(char* topic, byte* payload, unsigned int length)`.

* Convierte `payload` a `String`.
* Dependiendo del `topic` recibido:
  * Si es `esp32/alarma`:
    * `ON`: Activa buzzer.
    * `OFF`: Apaga buzzer.
  * Si es `esp32/led`:
    * `ON`: Activa RGB.
    * `OFF`: Apaga RGB.

Siempre usando semáforos para proteger `sharedData`.

---

6.  TÓPICOS MQTT

Los tópicos que usa el sistema son:
* `esp32/alarma` → Recibir órdenes para encender/apagar el buzzer.
* `esp32/led` → Recibir órdenes para encender/apagar el RGB.
* `fire/data` → Publicar datos actuales de sensores en formato JSON.

---

7.  CONEXIÓN A MQTT

Se configura el broker MQTT en:
`mqttClient.setServer(mqtt_server, 1883);`

Si no está conectado, `reconnectMQTT()`:
* Intenta reconectar cada 5 segundos.
* Una vez conectado:
  * Se suscribe a `esp32/alarma`.
  * Se suscribe a `esp32/led`.

---

8.  FUNCIONAMIENTO DE LAS ALARMAS

El sistema de alertas funciona:
* Incendio:
  * Temperatura sube más de +5°C sostenido por 5 segundos.
  * Gas sube más de +100 unidades sostenido por 5 segundos.
  * Llama detectada sostenida por 5 segundos.
* Alerta alta:
  * Temperatura o gas moderadamente elevados (menor a los de incendio).
* Alerta media:
  * Pequeñas subidas en temperatura o gas.

Dependiendo del estado:
* Cambia el color del LED RGB.
* El buzzer suena de forma continua o intermitente.

---

9.  ENVÍO DE DATOS POR MQTT

Después de leer los sensores, se forma un JSON:
`String payload = "{\"temperatura\":";
payload += String(currentTemp, 1);
payload += ",\"gas\":";
payload += String(currentGas);
payload += ",\"llama\":";
payload += (currentFlame ? "true" : "false");
payload += ",\"estado\":\"";
payload += currentRazon;
payload += "\"}";`

Se publica en el tópico:
`mqttClient.publish("fire/data", (char*) payload.c_str());`

---

10.  SISTEMA DE CONTROL DE BUZZER Y RGB

Formas de control:

* Por página web:
  * Accediendo a rutas como `/onBuzzer`, `/offBuzzer`, `/onRGB`, `/offRGB`.
  * Modifica `sharedData` y actualiza actuadores.

* Por mensajes MQTT:
  * Enviar mensaje `ON` o `OFF` a:
    * `esp32/alarma` para el buzzer.
    * `esp32/led` para el LED RGB.

En ambos casos, se utiliza semáforo para evitar conflictos de concurrencia.

---

RESUMEN DEL FLUJO GENERAL

Sensores → Lee datos → Evalúa estado → Actualiza sharedData
        → Publica en MQTT ("fire/data")
        → Actualiza página web
        → Cambia RGB y buzzer según estado

MQTT → Recibe órdenes ("esp32/alarma", "esp32/led") → Actualiza sharedData

Servidor Web → Usuario controla actuadores → Actualiza sharedData

## Raspberry Pi

`import sqlite3`

`import json`

`import time`

`import threading`

`import requests`

`import paho.mqtt.client as mqtt`



`# ——— CONFIGURACIÓN —————————————————————————————————————————————`

`DB_PATH        = 'incendios.db'`

`TABLE_NAME     = 'mediciones'`

`BROKER_LOCAL   = 'localhost'`

`BROKER_PORT    = 1883`

`UBIDOTS_DEVICE_LABEL = "raspberry_gateway"`

`UBIDOTS_TOKEN  = 'BBUS-eh3GhwSHxcKQ8gUpFcNm5uw2BlNPL5'`

`UBIDOTS_TOPIC  = '/v1.6/devices/raspberry_gateway'`



`#--- CONSULTAS A VARIABLES DEL DASHBOARD —————————————————————————————————————————————`

`LED_VAR = "led"`

`ALARMA_VAR = "alarma"`

`UBIDOTS_BASE = f"https://industrial.api.ubidots.com/api/v1.6/devices/{UBIDOTS_DEVICE_LABEL}"`

`HEADERS = {"X-Auth-Token": UBIDOTS_TOKEN}`



`# Semáforo para evitar conflictos de concurrencia`

`db_sem = threading.Semaphore(1)`



`# ——— MQTT CALLBACKS —————————————————————————————————————————————`

`def on_connect(client, userdata, flags, rc):`

`    print(f"[MQTT] Conectado al broker local (rc={rc})")`

`    client.subscribe("fire/data")`



`def on_message(client, userdata, msg):`

`    """Guarda en la base y luego reenvía el dato desde la DB a Ubidots""" `

`    try:`

`        payload = json.loads(msg.payload.decode())`

`        timestamp = int(time.time())`

`        temperatura = payload.get("temperatura")`

`        gas = payload.get("gas")`

`        estado = payload.get("estado")`

`        llama = payload.get("llama")`

`    except Exception as e:`

`        print(f"[Error] Payload inválido: {e}")`

`        return`



`    # Insertar en la base de datos`

`    db_sem.acquire()`

`    try:`

`        conn = userdata['db_conn']`

`        cur  = conn.cursor()`

`        cur.execute(f'''`

`            INSERT INTO {TABLE_NAME} (timestamp, temperatura, gas, llama, estado)`

`            VALUES (?, ?, ?, ?, ?) `

`        ''', (timestamp, temperatura, gas, llama, estado))`

`        conn.commit()`

`        print(f"[DB] Guardado registro #{cur.lastrowid}: {payload}")`

`    finally:`

`        db_sem.release()`



`    # Leer el último dato guardado y enviarlo a Ubidots`

`    db_sem.acquire()`

`    try:`

`        conn = sqlite3.connect(DB_PATH)`

`        cur = conn.cursor()`

`        cur.execute(f'''`

`            SELECT timestamp, temperatura, gas, llama, estado`

`            FROM {TABLE_NAME}`

`            ORDER BY id DESC`

`            LIMIT 1`

`        ''')`

`        row = cur.fetchone()`

`        conn.close()`

`    finally:`

`        db_sem.release()`



`    if row:`

`        ts, temp, gas, llama, estado = row`

`        data = {`

`            "temperatura": temp,`

`            "gas": gas,`

`            "timestamp": ts,`

`            "llama": llama,`

`            "estado": estado,`

`            "incendio": 1.0 if "INCENDIO" in estado else 0.0`

`        }`



`        try:`

`            ub = mqtt.Client()`

`            ub.username_pw_set(UBIDOTS_TOKEN)`

`            ub.connect("industrial.api.ubidots.com", 1883, 60)`

`            ub.publish(UBIDOTS_TOPIC, json.dumps(data))`

`            ub.disconnect()`

`            print(f"[Ubidots] Enviado desde la DB: {data}")`

`        except Exception as e:`

`            print(f"[Error] Fallo al enviar a Ubidots: {e}")`

`    else:`

`        print("[Ubidots] No hay registros aún en la DB.")`



`def get_variable_state(variable):`

`    url = f"{UBIDOTS_BASE}/{variable}/lv"`

`    try:`

`        response = requests.get(url, headers=HEADERS, timeout=5)`

`        if response.status_code == 200:`

`            return float(response.text.strip())`

`        else:`

`            print(f"[Ubidots] Error consultando '{variable}': {response.status_code}")`

`            return None`

`    except Exception as e:`

`        print(f"[Ubidots] Error al consultar '{variable}': {e}")`

`        return None`



`def control_loop():`

`    print("Haciendo consultas a ubistots")`

`    client_control = mqtt.Client()`

`    client_control.connect(BROKER_LOCAL, BROKER_PORT, 60)`

`    client_control.loop_start()`



`    while True:`

`        estado_led = get_variable_state(LED_VAR)`

`        estado_alarma = get_variable_state(ALARMA_VAR)`



`        if estado_led is not None:`

`            estado_str = "ON" if estado_led == 1.0 else "OFF"`

`            client_control.publish("esp32/led", estado_str)`

`            print(f"[Control] LED => {estado_led}")`



`        if estado_alarma is not None:`

`            estado_str = "ON" if estado_alarma == 1.0 else "OFF"`

`            client_control.publish("esp32/alarma", estado_str)`

`            print(f"[Control] ALARMA => {estado_alarma}")`



`        time.sleep(1)`



`# ——— PROGRAMA PRINCIPAL ——————————————————————————————————————`

`def main():`

`    conn = sqlite3.connect(DB_PATH, check_same_thread=False)`



`    client = mqtt.Client(userdata={'db_conn': conn})`

`    client.on_connect = on_connect`

`    client.on_message = on_message`



`    control_thread = threading.Thread(target=control_loop, daemon=True)`

`    control_thread.start()`



`    client.connect(BROKER_LOCAL, BROKER_PORT, 60)`

`    client.loop_forever()`



`# ——— EJECUTAR ————————————————————————————————————————————`

`if __name__ == '__main__':`

`    main()`

Explicación de la Configuración Mosquitto MQTT para Gateway a Ubidots

1. ARCHIVO `mosquitto.conf`

Archivo ubicado en `/etc/mosquitto/mosquitto.conf`.

Contenido: `listener 1883 allow_anonymous true`


Significado:
* `listener 1883`: El servidor Mosquitto escuchará conexiones en el puerto 1883 (el puerto estándar de MQTT sin cifrado).
* `allow_anonymous true`: Permite conexiones sin autenticación (sin usuario ni contraseña) en el broker local. Útil para redes privadas de prueba o desarrollo.

---

2. ARCHIVO `ubidots_bridge.conf`

Archivo ubicado en `/etc/mosquitto/conf.d/ubidots_bridge.conf`.

* `topic /fire/data out 0`: Publica (modo `out`) automáticamente los mensajes locales del tópico `/fire/data` hacia el broker remoto (Ubidots). El `0` indica QoS nivel 0 (entrega sin confirmación).
* `remote_username YOUR_UBIDOTS_TOKEN`: Usa tu token de Ubidots como nombre de usuario para autenticarse en el broker remoto de Ubidots.
* `remote_password ""`: No se necesita contraseña adicional para Ubidots, solo el token como `username`.
* `clientid raspberry_gateway`: Identifica a este cliente de Mosquitto como `raspberry_gateway`.
* `start_type automatic`: Hace que el puente (bridge) inicie automáticamente cuando Mosquitto arranca.
* `cleansession true`: No guarda el estado previo entre sesiones (no almacena mensajes pendientes si se desconecta).
* `try_private false`: Evita intentar una conexión "privada" de bridge, forzando siempre una conexión pública tipo cliente.

---

3. ¿QUÉ HACE ESTA CONFIGURACIÓN?

Esta configuración logra que:
* El broker Mosquitto local acepte conexiones de dispositivos (como el ESP32) en la red local.
* Cuando recibe mensajes en el tópico `/fire/data`, automáticamente los envíe a Ubidots a través de un **puente MQTT** (`bridge`).
* La Raspberry Pi funcione como **pasarela** ("gateway") entre la red local y la nube de Ubidots.

Así, no se necesita que el ESP32 se conecte directamente a internet; la Raspberry Pi hace de intermediaria.

---

## Sqlite

`CREATE TABLE IF NOT EXISTS mediciones(`
   ` id INTEGER PRIMARY KEY AUTOINCREMENT,`
    `timestamp INTEGER NOT NULL,`
    `temperatura REAL NOT NULL,`
    `gas REAL NOT NULL,`
    `llama INTEGER NOT NULL DEFAULT 0,`
    `estado TEXT NOT NULL`
`);`


---

2. DESCRIPCIÓN GENERAL

Este comando crea una tabla llamada `mediciones` en una base de datos SQLite.  
La tabla almacena los datos de mediciones de sensores para un sistema de detección de incendios.

La cláusula `IF NOT EXISTS` significa que:
* Si la tabla `mediciones` ya existe, **no** se vuelve a crear ni genera error.
* Si no existe, la crea.

---

3. ESTRUCTURA DE LA TABLA

* `id INTEGER PRIMARY KEY AUTOINCREMENT`
  * Columna entera que funciona como **identificador único**.
  * Se incrementa automáticamente cada vez que se inserta un nuevo registro.

* `timestamp INTEGER NOT NULL`
  * Guarda el **momento** en que se registró la medición.
  * Se almacena como número de segundos desde el 1 de enero de 1970 (Formato UNIX Timestamp).
  * No puede ser `NULL`.

* `temperatura REAL NOT NULL`
  * Guarda el **valor de temperatura** medido.
  * Tipo `REAL` (número decimal).
  * No puede ser `NULL`.

* `gas REAL NOT NULL`
  * Guarda el **valor de gas** medido (nivel de concentración).
  * Tipo `REAL` (número decimal).
  * No puede ser `NULL`.

* `llama INTEGER NOT NULL DEFAULT 0`
  * Indica si se detectó una **llama**.
  * Valor `0` si **no** hay llama, `1` si **sí** hay llama.
  * Tipo `INTEGER` (entero).
  * Si no se especifica un valor, el valor por defecto es `0`.

* `estado TEXT NOT NULL`
  * Guarda el **estado descriptivo** del sistema en el momento de la medición.
  * Por ejemplo: `"Normal"`, `"Alerta media: Temp moderada"`, `"INCENDIO: Gas alto sostenido"`.
  * Tipo `TEXT` (cadena de caracteres).
  * No puede ser `NULL`.

---

4.  FINALIDAD DE LA TABLA

Esta tabla permite:
* Llevar un **historial** de las mediciones de sensores.
* Asociar cada registro con una **fecha y hora** específica (`timestamp`).
* Registrar si hubo **presencia de llama**.
* Describir el **estado de riesgo** en palabras (`estado`).
* Consultar posteriormente los datos para análisis, reportes o reenvío a plataformas como Ubidots.

---


# Resultados

Con la pruebas realizadas se logró demostrar el correcto funcionamiento de ecosistema completo permitiendo visualizar con precisión los valores tomados 
por el dispositivo Iot (ESP32) desde el dashboard creado en la plataforma Ubidots, sin dejar de lado la posibilidad de observarlos desde el servidor web embebido en caso de que se esté dentro de la red de la alcaldía.

![image](https://github.com/user-attachments/assets/48f1ac9c-db71-4ec4-9fff-b831ae743923)

Gracias a las funciones proveídas por la plataforma IoT ya mencionada se logró acceder al dashboard desde cualquier otra red a través de internet con un vínculo generado por la plataforma y el envío de alertas personalizadas en caso de que se detecte un incendio. En la siguiente imagen se logra observar cómo la plataforma envía mensajes a un número de teléfono previamente configurado cuando una variable supera un valor fijado y también cuando dicha variable regresa a la normalidad

<img src="https://github.com/user-attachments/assets/a9edfa13-2567-45cf-aad1-9956ccb1d576" width="200" />

Con respecto a la comunicación bidireccional: El sistema logró enviar los datos hacia la plataforma en su totalidad, sin embargo lo botones configurados en el dashboard y su implementación cumplió su objetivo en parcialidad, pues el tiempo de reacción del dispositivo IoT para desactivar o activar los actuadores resultó ser muy largo, afectando la inmediatez del sistema.


# Análisis

Teniendo en cuenta los requerimientos y objetivos impuestos y los resultados mencionado se puede observar que el sistema construido logra cumplir casi en su totalidad con las características implementadas y funcionalidades esperadas. No obstante, la funcionalidad de controles en el dashboard de la plataforma utilizada era retrasada y su funcionamiento no era fácilmente comprobable. La razón detrás del funcionamiento intermitente de esto se puede atribuir a la programación del ESP32, pues la tarea de manipular los actuadores se ejecutaba en el hilo principal del programa lo cual podría generar retrasos en observar el cambio realizado desde el tablero de control.

Una posible solución al problema mencionado es extraer la tarea encargada de controlar el funcionamiento de los actuadores a un hilo separado del proceso principal, simplificando la estructura de programa en componentes menos complejos y permitiendo controlar es estado de las variables asociadas a los actuadores en tiempo real.