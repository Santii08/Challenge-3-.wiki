# Conclusiones

Este proyecto demostró exitosamente la viabilidad de implementar un sistema IoT de bajo costo para la detección temprana de incendios forestales. A través de la integración de hardware accesible (ESP32, sensores industriales y Raspberry Pi) con protocolos estándar como MQTT y HTTP, logramos crear una solución robusta que cumple con los principales requerimientos de monitoreo ambiental en tiempo real.

Los resultados obtenidos validan que la arquitectura propuesta - dividida en tres capas (percepción, red y aplicación) - es efectiva para este tipo de aplicaciones. El sistema alcanzó un alto nivel de detección de condiciones de riesgo, con tiempos de respuesta positivos para alertas locales. La implementación de FreeRTOS en el ESP32 permitió gestionar eficientemente múltiples tareas concurrentes, mientras que el uso de MQTT garantizó comunicaciones confiables incluso en redes con intermitencias.

# Retos presentados durante el desarrollo del proyecto

### Configuración del Broker Mosquitto (MQTT)

Uno de los principales retos fue la configuración inicial del broker Mosquitto en la Raspberry Pi. El puerto predeterminado 1883 estaba bloqueado por otros servicios, lo que impedía la comunicación MQTT. Para resolverlo, modificamos el archivo de configuración /etc/mosquitto/mosquitto.conf para usar un puerto alternativo (1884) e implementamos autenticación con usuario y contraseña mediante mosquitto_passwd. Además, ajustamos los permisos y verificamos la conexión con comandos como netstat y pruebas de publicación/suscripción locales. Estos cambios aseguraron una comunicación estable y segura entre el ESP32 y el broker.

### Integración con Ubidots

La conexión con Ubidots presentó desafíos, especialmente con el formato de los datos y el token de API. Inicialmente, el script Python fallaba al enviar datos porque el payload no coincidía con la estructura esperada por la API de Ubidots. Solucionamos esto estandarizando el JSON, incluyendo campos como value y context, y verificamos el token para asegurar permisos adecuados. También usamos Postman para probar las solicitudes HTTP antes de implementarlas en el código. Estas correcciones garantizaron que los datos se visualizaran correctamente en el dashboard y que las alertas se activaran según los umbrales configurados.

### Implementación en el ESP32 con FreeRTOS

La transición a FreeRTOS en el ESP32 introdujo complejidades, como reinicios aleatorios y latencia en los controles bidireccionales. Identificamos que el problema principal era el desbordamiento de memoria en las tareas y la falta de sincronización en el acceso a recursos compartidos. Para resolverlo, aumentamos el tamaño del stack en tareas críticas (por ejemplo, de 2048 a 4096 bytes) y protegimos las variables compartidas con semáforos. Además, optimizamos el control de actuadores moviéndolo a una tarea independiente con alta prioridad. Estas mejoras redujeron los reinicios y mejoraron la capacidad de respuesta del sistema, cumpliendo con los requisitos de tiempo real.

# Trabajo Futuro

Para optimizar aún más el sistema y a partir de nuestras investigaciones adicionales, como grupo nos gustaria en un futuro poder implementar paneles solares con gestión de energía inteligente para aumentar la autonomía en zonas remotas, así como migrar a LoRaWAN para comunicaciones de largo alcance con menor consumo energético. La integración de algoritmos de Machine Learning (como regresión o redes neuronales) permitiría predecir incendios con datos históricos, reduciendo falsas alarmas. Además, se podría fortalecer la seguridad mediante TLS/SSL en MQTT y autenticación OAuth2.0 en Ubidots, junto con una interfaz más intuitiva que incluya mapas georreferenciados. Por último, adoptar Kubernetes para gestionar múltiples nodos en la nube mejoraría la escalabilidad, mientras que pruebas de estrés con más sensores simultáneos validarían el rendimiento en escenarios reales. Estas mejoras potenciarían la confiabilidad, eficiencia y alcance del sistema. 

# Referencias

“FreeRTOS documentation - FreeRTOSâ¢”. FreeRTOSâ¢ - FreeRTOSâ¢. Accedido el 28 de abril de 2025. [En línea]. Disponible: https://www.freertos.org/Documentation/00-Overview

“Ubidots Centro de Ayuda”. Ubidots Help Center. Accedido el 28 de abril de 2025. [En línea]. Disponible: https://help.ubidots.com/es/

“sqlite3 â DB-API 2.0 interface for SQLite databases”. Python documentation. Accedido el 28 de abril de 2025. [En línea]. Disponible: https://docs.python.org/3/library/sqlite3.html

“GitHub - knolleary/pubsubclient: A client library for the Arduino Ethernet Shield that provides support for MQTT.” GitHub. Accedido el 28 de abril de 2025. [En línea]. Disponible: https://github.com/knolleary/pubsubclient