## **HU 1: Marcar preguntas del Banco como "libres"**

### Evaluación y pruebas
Para las pruebas realizadas sobre el endpoint **/docente/ensayos/crear** se ejecutaron dos casos: válidos (A1) e inválidos (A2), y ambos arrojaron los resultados esperados, redirección 302 tras la creación de un ensayo válido y respuesta 200 con errores al intentar crear un ensayo en el que le falte un campo.

* Pruebas (A1/A2):

  * A1 (válido): POST /docente/ensayos/crear/ con datos mínimos → 302 (redirect) + ensayo creado en BD.

  * A2 (frontera): falta titulo → 200 (form re-render) + errores visibles en form.errors.

* Arquitectura/Concerns cubiertos:

  * Integridad/Seguridad: el flujo docente está protegido (login) y la UI valida “libre ⇒ ≥ 1 etiqueta”.

  * Modificabilidad/Testabilidad: formularios y vistas separadas; tests de endpoint reproducibles.

* Problemas o mejoras detectadas: Si bien no se detectaron fallos en la validación de campos ni en la autenticación al momento de crear los ensayos, nos dimos cuenta de que las etiquetas se cargaban sin control de duplicados, por lo que se podrían crear dos etiquetas con el mismo nombre y generar inconsistencias en los filtros y para las estadísticas al momento de visualizar los resultados.

### Modificaciones de código

### Rationale

## **HU 3: Gráficos por etiquetas**

### Evaluación y pruebas
Para las pruebas realizadas sobre el endpoint **/docente/gráficos** se ejecutaron dos casos: acceso sin login (B1) y docente con datos (B2), y ambos arrojaron los resultados esperados, redirección 302 a login y respuesta 200 al crear un gráfico con datos válidos.
* Pruebas (B1/B2):

  * B1 (acceso): no autenticado en /docente/graficos/ → 302 a login.

  * B2 (equivalencia): docente + datos de prueba por etiqueta → 200, render graficos.html y contexto consistente (labels, correctas, incorrectas, total_global).

* Arquitectura/Concerns cubiertos:

  * Exactitud: agregaciones devuelven conteos correctos.

  * Rendimiento básico: página responde correctamente con dataset pequeño (sin optimizaciones aún).

* Problemas o mejoras detectadas

### Modificaciones de código

### Rationale