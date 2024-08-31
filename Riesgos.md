# Riesgo 1: Falta de experiencia en manipulación de imágenes

**Descripción:** El equipo no tiene experiencia en la manipulación de imágenes médicas DICOM, lo que puede retrasar el desarrollo o llevar a errores en la implementación.

**Objetivo afectado:** Desarrollo del software.

**Impacto:** Alto.

**Probabilidad de ocurrencia:** Alta.

**Medidas de mitigación:** Capacitación del equipo en las bibliotecas adecuadas (Cornerstone, vtk.js), consultar con expertos, utilizar tutoriales y documentación.

**Estado del riesgo:** Activo y no mitigado.

# Riesgo 2: Complejidad técnica de las herramientas de visualización y medición

**Descripción:** La implementación de herramientas avanzadas de visualización (MIP, MPR, rotación 3D) y medición anatómica es técnicamente compleja y puede requerir tiempo y recursos adicionales.

**Objetivo afectado:** Desarrollo del software, plazos de entrega.

**Impacto:** Alto.

**Probabilidad de ocurrencia:** Media.

**Medidas de mitigación:** Prototipado incremental, consulta con la comunidad de desarrolladores, dividir el desarrollo en módulos manejables.

**Estado del riesgo:** Activo y no mitigado.

# Riesgo 3: Integración de múltiples bibliotecas y herramientas

**Descripción:** La integración de bibliotecas como Cornerstone, vtk.js, y posibles otros componentes puede generar problemas de compatibilidad y aumentar la complejidad del código.

**Objetivo afectado:** Integración y mantenimiento del software.

**Impacto:** Medio.

**Probabilidad de ocurrencia:** Media.

**Medidas de mitigación:** Documentar claramente las dependencias, realizar pruebas de integración tempranas y frecuentes, asignar tiempo para la resolución 
de conflictos.

**Estado del riesgo:** Activo y mitigado parcialmente.

# Riesgo 4: Rendimiento del software

**Descripción:** El manejo de volúmenes grandes de datos DICOM y la renderización de imágenes en 3D puede afectar el rendimiento del software, especialmente en máquinas con recursos limitados.

**Objetivo afectado:** Experiencia del usuario.

**Impacto:** Medio.

**Probabilidad de ocurrencia:** Media.

**Medidas de mitigación:** Optimización del código, utilización de técnicas de carga progresiva, pruebas de rendimiento en diferentes escenarios, pruebas de rendimiento en diferentes dispositivos.

**Estado del riesgo:** Activo y no mitigado.

# Riesgo 5: Problemas de usabilidad

**Descripción:** Las herramientas complejas como mediciones anatómicas y manipulación de imágenes pueden resultar difíciles de usar para los usuarios finales, afectando la aceptación del software.

**Objetivo afectado:** Usabilidad y aceptación del software.

**Impacto:** Medio.

**Probabilidad de ocurrencia:** Media.

**Medidas de mitigación:** Realizar pruebas de usabilidad con usuarios representativos, iterar sobre el diseño de la interfaz de usuario con base en el feedback.

**Estado del riesgo:** Activo y mitigado parcialmente.

# Riesgo 6: Desviaciones en el tiempo de desarrollo

**Descripción:** Dado que el equipo no tiene experiencia previa en algunos de los requerimientos, existe el riesgo de que los plazos se extiendan.

**Objetivo afectado:** Cronograma del proyecto.

**Impacto:** Alto.

**Probabilidad de ocurrencia:** Alta.

**Medidas de mitigación:** Realizar una planificación cuidadosa con márgenes de tiempo, mantener una comunicación constante dentro del equipo para detectar bloqueos tempranos, tener puntos de control para evaluar el rendimiento del trabajo realizado.

**Estado del riesgo:** Activo y no mitigado.

# Orden de riesgos según exposición (Impacto x Probabilidad)

**Riesgo 1:** Falta de experiencia en manipulación de imágenes (Alto x Alta).

**Riesgo 6:** Desviaciones en el tiempo de desarrollo (Alto x Alta).

**Riesgo 2:** Complejidad técnica de las herramientas (Alto x Media).

**Riesgo 3:** Integración de múltiples bibliotecas (Medio x Media).

**Riesgo 4:** Rendimiento del software (Medio x Media).

**Riesgo 5:** Problemas de usabilidad (Medio x Media).