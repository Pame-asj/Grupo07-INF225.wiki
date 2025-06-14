**Servicios API Externos – Integración con SIP**

El proyecto podría considerar el uso de la API SIP Red de Colegios para asegurar que los datos de colegios, cursos y estudiantes estén alineados con datos reales.

_Uso en el sistema_

- Validación de colegios: mediante https://api.sip.cl/colegios
- Asociación de ensayos a cursos: usando https://api.sip.cl/colegios/{rbd}/cursos
- Relación de estudiantes con su curso: mediante https://api.sip.cl/colegios/{rbd}/cursos/{codigo_curso}/alumnos
- Validación de docentes: usando https://api.sip.cl/colegios/{rbd}/personal/docentes

_Método HTTP a usar_

Todos los servicios usarían el método GET.

_Formato de respuesta_

Las respuestas se entregan en formato JSON con información como nombre del colegio, nivel del curso, RUT de estudiantes y profesores, etc.