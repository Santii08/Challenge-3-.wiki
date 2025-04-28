# Restricciones de diseño identificados

El desarrollo del sistema de detección de incendios IoT enfrentó importantes limitaciones técnicas que condicionaron su arquitectura final. En cuanto a hardware, las capacidades limitadas del microcontrolador principal exigieron una cuidadosa optimización de recursos, implementando estrategias de gestión de memoria y priorización de tareas críticas. El subsistema de comunicaciones inalámbricas, al depender de conexiones móviles, presentó desafíos significativos de latencia y estabilidad, lo que llevó al desarrollo de mecanismos sofisticados de buffering y reconexión automática.

El sistema de detección y alarmas tuvo que equilibrar sensibilidad y confiabilidad, implementando lógica de múltiples capas para reducir falsos positivos mientras mantenía tiempos de respuesta adecuados. Las limitaciones energéticas impusieron restricciones adicionales en el diseño de los protocolos de comunicación y los ciclos de muestreo. La integración con plataformas en la nube presentó sus propios desafíos, particularmente en lo referente a la sincronización de estados y la gestión de alertas remota

# Arquitectura propuesta

### Diagrama de bloques:

![image](https://github.com/user-attachments/assets/2cc31a90-00c6-4d88-9772-130e6655954c)

### Hardware:

![image](https://github.com/user-attachments/assets/23af0835-569c-43cd-bd9d-7ea109e71e87)

### Software:

![DiagramaSoftware 1](https://github.com/user-attachments/assets/a619ce03-456c-445e-8866-fabf0d7d3783)


![image](https://github.com/user-attachments/assets/9b202af7-9140-4756-b15b-da67a731c144)



# Desarrollo Teórico Modular

### Criterios de diseño establecidos

![image](https://github.com/user-attachments/assets/a52ef16f-338f-475c-8107-95ab761a8010)

![image](https://github.com/user-attachments/assets/e9b95e4b-9e0b-454a-becd-b548534daf25)

### Diagramas de secuencias

![image](https://github.com/user-attachments/assets/66865c92-7c29-435d-81fc-9dedeadc0f5a)

### Diagramas de estado

![image](https://github.com/user-attachments/assets/9a91f29e-6691-46c7-9aca-0862cda313b6)

### Esquemático de Hardware

![DiagramaHardware](https://github.com/user-attachments/assets/2cda5d4a-f435-4ebf-95ab-d4042c310a53)

### Estándares de diseño de Ingeniería aplicados

![image](https://github.com/user-attachments/assets/5ff6c382-3d11-42c6-aa94-72477215f9d7)

