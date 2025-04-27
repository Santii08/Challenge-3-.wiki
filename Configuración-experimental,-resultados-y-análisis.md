# Configuración experimental
### Hardware utilizado

![image](https://github.com/user-attachments/assets/062d8f09-f01d-4978-bc02-2055840aad44)

### Software y protocolos

* ESP32: FreeRTOS + Arduino Core (PlatformIO).
* Raspberry Pi: Mosquitto (MQTT Broker) + Python 3.9.
* Comunicación: MQTT (local) y HTTP (nube).
* Dashboard: Ubidots (plan gratuito).

### Alertas y Alarmas:

> Alerta Media: Activada cuando:
* Temperatura > 55°C o Gas > 600 ppm.
* Buzzer: Pitidos intermitentes (2s).
* LED RGB: Azul.

> Alerta Crítica (Incendio):
* Temperatura > 60°C + Llama detectada o Gas > 800 ppm.
* Buzzer: Continuo.
* LED RGB: Rojo.
* Notificación en Ubidots y servidor web.




# Resultados

# Analisis