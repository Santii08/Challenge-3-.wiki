# Configuración experimental
### Hardware utilizado

![image](https://github.com/user-attachments/assets/062d8f09-f01d-4978-bc02-2055840aad44)

### Software y protocolos

* ESP32: FreeRTOS + Arduino Core (PlatformIO).
* Raspberry Pi: Mosquitto (MQTT Broker) + Python 3.9.
* Comunicación: MQTT (local) y HTTP (nube).
* Dashboard: Ubidots (plan gratuito).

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