# Resumen General:

El proyecto consiste en un sistema IoT de detección temprana de incendios para los cerros orientales de Bogotá, basado en un nodo sensor con ESP32 que monitorea variables ambientales (temperatura, humo y gases) y transmite datos mediante MQTT a un Gateway (Raspberry Pi) y a la plataforma en la nube Ubidots.

### Funcionalidades Claves:
* Monitorización en tiempo real con alertas in situ (alarmas físicas) y remotas (notificaciones a autoridades).
* Tablero de control local (servidor web embebido en ESP32) y global (Ubidots).
* Almacenamiento local de datos en SQLite para resiliencia ante fallos de conexión.


# Motivación:

Es esencial entender el problema al cual nos enfrentamos, los incendios forestales en los cerros orientales causan daños ecológicos y económicos. La detección tardía es un limitante crítico que puede causar una tardada respuesta y consigo perdidas en Fauna y Flora de los cerros orientales de Bogotá. Por lo tanto es necesaria una solución que va en automatizar la detección con tecnología IoT de bajo costo, accesible para entidades públicas. Con el objetivo de educción de tiempos de respuesta y mitigación de riesgos.

# Justificación:

Tecnológico: Uso de protocolos estándar (MQTT, HTTP) y hardware abierto (ESP32) para garantizar interoperabilidad y escalabilidad.

# Estructura del documento:

La documentación del proyecto se ha organizado en secciones que detallan el diseño, implementación, validación y análisis de la solución, facilitando su comprensión y replicabilidad.
1.  Resumen General, Motivación, Justificación y Estructura de la Documentación
2. Solución Propuesta
3. Configuración Experimental, Resultados y Análisis
4.  Retos Presentados Durante el Desarrollo
5. Autoevaluación del Protocolo de Pruebas
6. Trabajo Futuro
7. Conclusiones
8. Anexos
