# Servicios API Externos – Integración con SIP

El proyecto podría considerar el uso de la API SIP Red de Colegios para asegurar que los datos de colegios, cursos y estudiantes estén alineados con datos reales.

## Uso en el sistema

- **Validación de colegios:**  
  Se consulta la API para confirmar que el RBD ingresado existe.  
  `GET https://api.sip.cl/colegios`

- **Asociación de ensayos a cursos reales:**  
  Se extrae la lista de cursos asociados a un colegio válido.  
  `GET https://api.sip.cl/colegios/{rbd}/cursos`  
  Ejemplo:  
  `GET https://api.sip.cl/colegios/12345/cursos`

- **Listado de estudiantes del curso:**  
  Se obtienen los estudiantes asociados a un curso específico.  
  `GET https://api.sip.cl/colegios/{rbd}/cursos/{codigo_curso}/alumnos`  
  Ejemplo:  
  `GET https://api.sip.cl/colegios/12345/cursos/456/alumnos`

- **Validación de docentes:**  
  Se consulta la nómina oficial de funcionarios para verificar roles y autenticidad.  
  `GET https://api.sip.cl/colegios/{rbd}/personal/docentes`

## Método HTTP y parámetros

- Todos los servicios utilizan el método **GET**.
- Los **parámetros se pasan en la URL**, como el `rbd` (ID del colegio) o `codigo_curso`.
- No requiere autenticación para acceder.

### Entradas

Algunos servicios esperan ciertos parámetros en la URL. Para obtener los cursos de un colegio, se debe especificar el código RBD (ID colegio) en la forma https://api.sip.cl/colegios/{rbd}/cursos. Para obtener estudiantes, se requiere también el código del curso.

#### Parámetros requeridos por endpoint

| Endpoint                                                             | Parámetro       | Tipo     | Descripción                                    |
|----------------------------------------------------------------------|-----------------|----------|------------------------------------------------|
| `https://api.sip.cl/colegios/{rbd}/cursos`                          | `rbd`           | Integer  | Código del colegio (RBD)                       |
| `https://api.sip.cl/colegios/{rbd}/cursos/{codigo_curso}/alumnos`  | `rbd`           | Integer  | Código del colegio (RBD)                       |
|                                                                      | `codigo_curso`  | String   | Código único del curso                         |
| `https://api.sip.cl/colegios/{rbd}/personal/docentes`              | `rbd`           | Integer  | Código del colegio (RBD)                       |
| `https://api.sip.cl/colegios/{rbd}/personal/directivos`            | `rbd`           | Integer  | Código del colegio (RBD)                       |

### Formato de respuesta

Las respuestas se entregan en formato JSON con información como nombre del colegio, nivel del curso, RUT de estudiantes y profesores, etc. Formato esperado:

```json
{
  "rbd": "12345",
  "nombre": "Colegio Ejemplo",
  "direccion": "Av. Siempre Viva 742",
  "comuna": "Santiago",
  "region": "Metropolitana",
  "vigente": true
}
```

## Códigos de respuesta HTTP
| Código | Significado           | Descripción                                     |
| ------ | --------------------- | ----------------------------------------------- |
| 200    | OK                    | Respuesta exitosa con los datos solicitados     |
| 400    | Bad Request           | Parámetros incorrectos                          |
| 404    | Not Found             | No se encontró el recurso (ej. RBD inexistente) |
| 500    | Internal Server Error | Error interno del servidor externo              |

## Valor para el negocio

Estos servicios se utilizan en el sistema, por ejemplo, para validar que los ensayos se asocien solo a colegios y cursos reales, evitando registros inválidos y por la misma razón en el acceso y autenticación de los usuarios correspondientes como los docentes y estudiantes.