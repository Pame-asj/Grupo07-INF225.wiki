**Servicios API Externos – Integración con SIP**

El proyecto podría considerar el uso de la API SIP Red de Colegios para asegurar que los datos de colegios, cursos y estudiantes estén alineados con datos reales.

_Uso en el sistema_

- Validación de colegios: mediante https://api.sip.cl/colegios
- Asociación de ensayos a cursos: usando https://api.sip.cl/colegios/{rbd}/cursos
- Relación de estudiantes con su curso: mediante https://api.sip.cl/colegios/{rbd}/cursos/{codigo_curso}/alumnos
- Validación de docentes: usando https://api.sip.cl/colegios/{rbd}/personal/docentes

_Método HTTP a usar_

Todos los servicios usarían el método GET.

_Entradas_

Algunos servicios esperan ciertos parámetros en la URL. Para obtener los cursos de un colegio, se debe especificar el código RBD (ID colegio) en la forma https://api.sip.cl/colegios/{rbd}/cursos, para obtener estudiantes, se requiere también el código del curso.

_Formato de respuesta_

Las respuestas se entregan en formato JSON con información como nombre del colegio, nivel del curso, RUT de estudiantes y profesores, etc. Formato esperado:

```json
{
  "rbd": "123",
  "nombre": "NombreColegio",
  "direccion": "NombreDireccion"
}
```


Estos servicios se utilizan en el sistema, por ejemplo, para validar que los ensayos se asocien solo a colegios y cursos reales, evitando registros inválidos y por la misma razón en el acceso y autenticación de los usuarios correspondientes como los docentes y estudiantes.