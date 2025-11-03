## **HU 1: Marcar preguntas del Banco como "libres"**

### Evaluación y pruebas
Para las pruebas realizadas sobre el endpoint **/docente/ensayos/crear** se ejecutaron dos casos: válidos (A1) e inválidos (A2), y ambos arrojaron los resultados esperados, redirección 302 tras la creación de un ensayo válido y respuesta 200 con errores al intentar crear un ensayo en el que le falte un campo.

### Problemas o mejoras detectadas
Si bien no se detectaron fallos en la validación de campos ni en la autenticación al momento de crear los ensayos, nos dimos cuenta de que las etiquetas se cargaban sin control de duplicados, por lo que se podrían crear dos etiquetas con el mismo nombre y generar inconsistencias en los filtros y para las estadísticas al momento de visualizar los resultados.

### Modificaciones de código

### Rationale

## **HU 3: Gráficos por etiquetas**

### Evaluación y pruebas
Para las pruebas realizadas sobre el endpoint **/docente/gráficos** se ejecutaron dos casos: acceso sin login (B1) y docente con datos (B2), y ambos arrojaron los resultados esperados, redirección 302 a login y respuesta 200 al crear un gráfico con datos válidos.

### Problemas o mejoras detectadas

### Modificaciones de código

### Rationale