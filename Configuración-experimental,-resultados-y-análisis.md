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
Con la pruebas realizadas se logró demostrar el correcto funcionamiento de ecosistema completo permitiendo visualizar con precisión los valores tomados por el dispositivo Iot (ESP32) desde el dashboard creado en la plataforma Ubidots, sin dejar de lado la posibilidad de observarlos desde el servidor web embebido en caso de que se esté dentro de la red de la alcaldía.

![image](https://github.com/user-attachments/assets/48f1ac9c-db71-4ec4-9fff-b831ae743923)

Gracias a las funciones proveídas por la plataforma IoT ya mencionada se logró acceder al dashboard desde cualquier otra red a través de internet con un vínculo generado por la plataforma y el envío de alertas personalizadas en caso de que se detecte un incendio. En la siguiente imagen se logra observar cómo la plataforma envía mensajes a un número de teléfono previamente configurado cuando una variable supera un valor fijado y también cuando dicha variable regresa a la normalidad

<img src="https://github.com/user-attachments/assets/a9edfa13-2567-45cf-aad1-9956ccb1d576" width="200" />

Con respecto a la comunicación bidireccional: El sistema logró enviar los datos hacia la plataforma en su totalidad, sin embargo lo botones configurados en el dashboard y su implementación cumplió su objetivo en parcialidad, pues el tiempo de reacción del dispositivo IoT para desactivar o activar los actuadores resultó ser muy largo, afectando la inmediatez del sistema.


# Análisis

Teniendo en cuenta los requerimientos y objetivos impuestos y los resultados mencionado se puede observar que el sistema construido logra cumplir casi en su totalidad con las características implementadas y funcionalidades esperadas. No obstante, la funcionalidad de controles en el dashboard de la plataforma utilizada era retrasada y su funcionamiento no era fácilmente comprobable. La razón detrás del funcionamiento intermitente de esto se puede atribuir a la programación del ESP32, pues la tarea de manipular los actuadores se ejecutaba en el hilo principal del programa lo cual podría generar retrasos en observar el cambio realizado desde el tablero de control.

Una posible solución al problema mencionado es extraer la tarea encargada de controlar el funcionamiento de los actuadores a un hilo separado del proceso principal, simplificando la estructura de programa en componentes menos complejos y permitiendo controlar es estado de las variables asociadas a los actuadores en tiempo real.