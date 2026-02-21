# **TALLER 2: DE LA QUEJA A LA ARQUITECTURA**

# Proyecto: FlowFile

## Sección A: Evidencia de Campo (Discovery)

### 1. El Problema (Discovery)
- **¿Qué duele?:**
["Tarde mucho tiempo en encontrar un correo importante del trabajo"] 
- **Frecuencia:**
[Es un problema recurrente con una frecuencia promedio de (3/5), reportado por 4 personas.]
- **La solución soñada:**
[Que pueda organizarme la información a partir de mis hábitos de trabajo y simplificar las tareas.]

### Resultados de la sonda:

La encuesta fue realizada a 22 personas con el propósito de entender en qué áreas de su vida sienten que pierden más tiempo. A partir de las respuestas, se pudo identificar que el 36.4% de los encuestados percibe que la mayor pérdida de tiempo ocurre en el área de salud y bienestar, principalmente debido a la coordinación y solicitud de citas médicas. Muchos participantes mencionaron que estos procesos suelen ser largos, poco claros y repetitivos, lo que genera frustración y desgaste.

Así mismo, las áreas de trámites y burocracia y coordinación también obtuvieron un número significativo de respuestas, con 4 personas en cada caso. Esto demuestra que la dificultad para organizar información, cumplir procesos administrativos o actividades acordes no es un problema independiente, sino una experiencia común entre los participantes.

En general, los resultados reflejan que muchas personas sienten que invierten más tiempo del necesario en tareas que podrían simplificarse si existiera una mejor organización y gestión de la información. 

![alt text](<Captura de pantalla 2026-02-14 231612.png>) 
![alt text](<Captura de pantalla 2026-02-14 231649.png>)
![alt text](<Captura de pantalla 2026-02-14 231940.png>)

Enlace al formulario: [Formulario](https://forms.gle/iumRfGhscENdbm5Q9)

Enlace a los resultados: [Resultados formulario](https://docs.google.com/spreadsheets/d/1efriLZrANVvPCIoemXTAesvmmLtD7KxLnJZwUsD0h7w/edit?usp=sharing) 



## Sección B: Definición de requisitos (Definition)

### 2. Definición Funcional

**Historia de Usuario Principal (User Story)**:
-  Como profesional ocupado, quiero que mis correos, documentos y archivos importantes se clasifiquen automáticamente según mis hábitos de trabajo y prioridad, para acceder a ellos rápidamente, no perder inforación crítica, evitar retrasos y reducir el estrés diario.

**Criterios de Aceptación:**

- El sistema debe funcionar en dispositivos móviles, tablets y escritorio.
- La interfaz debe ser clara y comprensible para uso fácil.
- El sistema debe clasificar automáticamente los correos y documentos según la frecuencia de uso, relevancia y hábitos.
- La solución debe notificar la información más importante, para que el usuario identifique rápidamente lo prioritario.
- Los cambios deben reflejarse inmediatamente en la organización.
- El usuario debe poder buscar por palabra clave, para localizar información rápidamente.


**Requisitos Funcionales (Draft Técnico):**

- **RF-01 (Autenticación):** El sistema debe validar usuarios mediante login seguro, para que solo personas aurorizadas puedan acceder a su información.
- **RF-02 (Conexión):** El sistema debe registrar y guardar correos, documentos y metadatos en la base de datos, para asegurar el acceso rápido y confiable a la información.
- **RF-03 (Notificaciones):** El sistema debe notificar al usuario mediante alertas en la interfaz o notificaciones push cuando lleguen correos o documentos de alta prioridad, para atenderlos sin perder el tiempo.
- **RF-04 (Actualización):** El sistema debe integrar un servicio que detecte automáticamente nuevos correos o documentos en la base de datos y actualice la calsificación en tiempo real.
 - **RF-05 (Rendimiento):** El sistema debe cargar los paneles de información en menos de 3 segundos.
 - **RF-06 (escalabilidad):** El sistema debe soportar al menos 1000 documentos y correos por usuario sin afectar el rendimiento.
