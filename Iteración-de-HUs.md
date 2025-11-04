## **HU 1: Marcar preguntas del Banco como "libres"**

### Evaluación y pruebas
Para las pruebas realizadas sobre el endpoint **/docente/ensayos/crear** se ejecutaron dos casos: válidos (A1) e inválidos (A2), y ambos arrojaron los resultados esperados, redirección 302 tras la creación de un ensayo válido y respuesta 200 con errores al intentar crear un ensayo en el que le falte un campo.

* Pruebas (A1/A2):

  * A1 (válido): POST /docente/ensayos/crear/ con datos mínimos → 302 (redirect) + ensayo creado en BD.

  * A2 (frontera): falta titulo → 200 (form re-render) + errores visibles en form.errors.

* Arquitectura/Concerns cubiertos:

  * Integridad/Seguridad: el flujo docente está protegido (login) y la UI valida “libre ⇒ ≥ 1 etiqueta”.

  * Modificabilidad/Testabilidad: formularios y vistas separadas; tests de endpoint reproducibles.

* Problemas o mejoras detectadas: Si bien no se detectaron fallos en la validación de campos ni en la autenticación al momento de crear los ensayos, nos dimos cuenta de que las preguntas marcadas como "libre" están disponibles al momento de crear los ensayos, lo cual no debería ser así ya que esas preguntas están pensadas para practicar y no para los ensayos, esto afecta entonces a la integridad del contenido del ensayo, altera las calificaciones y reduce la trazabilidad al no poder identificar si la pregunta fue utilizada en un ensayo o de práctica.

### Modificaciones de código
- `AutoridadDocente/forms.py`

Se filtran las preguntas mostradas en el formulario de ensayos y se restringe la selección de preguntas con `is_free=False`.
Rationale: refuerza el concern 1 de integridad y control de acceso al asegurar que las preguntas libres no puedan seleccionarse para crear ensayos, mejorando la funcional

---

### Evidencia de registro (trabajo y tiempo) — HU001 (Hito 4)

- Forms — ajuste de `EnsayoForm` para filtrar preguntas: `00 h : 25 m`
- Revisión y verificación manual en la interfaz, creación y edición de ensayo: `00 h : 20 m`

**Tiempo total**: `00 h : 45 m`

---

## **HU 3: Gráficos por etiquetas**

### Evaluación y pruebas
Para las pruebas realizadas sobre el endpoint **/docente/graficos** se ejecutaron dos casos: acceso sin login (B1) y docente con datos (B2), y ambos arrojaron los resultados esperados, redirección 302 a login y respuesta 200 al crear un gráfico con datos válidos.
* Pruebas (B1/B2):

  * B1 (acceso): no autenticado en /docente/graficos/ → 302 a login.

  * B2 (equivalencia): docente + datos de prueba por etiqueta → 200, render graficos.html y contexto consistente (labels, correctas, incorrectas, total_global).


* Arquitectura / Concerns cubiertos
  * Seguridad / Integridad: acceso solo para docentes; se ignoran IDs de etiqueta inválidos o inexistentes.
  * Rendimiento / Escalabilidad: se limita el número de etiquetas simultáneas (máx. 5) para evitar consultas pesadas.
  * Corrección: el agregado usa conteo de correctas vs. incorrectas por etiqueta, suministrando datos confiables a la UI.


* Problemas o mejoras detectadas
  * Sin datos: cuando no hay respuestas para las etiquetas seleccionadas, se muestra mensaje informativo y se sugiere ajustar filtros.
  * Selección excesiva de etiquetas: se corta a 5 para estabilidad.

### Modificaciones de código
- `AutoridadDocente/views.py`
- `AutoridadDocente/templates/graficos.html`

1) **Saneo y límite de filtros `tags` (views)**
   - Qué: Convertimos tags a int con try/except, ignoramos valores inválidos/inexistentes, eliminamos duplicados más un tope de 5 etiquetas por consulta. Exponemos selected_tag_ids ya saneados y con los warning.
   - Dónde: `AutoridadDocente/views.py` (`graficos_docente`).
   - Por qué: Seguridad/Integridad (evita id maliciosos) y Rendimiento (evita consultas con demasiados filtros).

2) **Agregación segura y template simple**
   - Qué: Calculamos en backend total, correctas e incorrectas por etiqueta, muestra también filter_warnings y mensaje “sin datos”.
   - Dónde: `AutoridadDocente/views.py`, `AutoridadDocente/templates/graficos.html`.
   - Por qué: Corrección/Transparencia (métricas únicas y consistentes) y Mantenibilidad.

---

### Evidencia de registro (trabajo y tiempo) — HU003 (Hito 4)

- Views — saneo/límite de filtros y avisos: `00 h : 50 m`
- Template — avisos + tabla + gráfico: `00 h : 35 m`
- Revisión y fixes: `00 h : 35 m`

**Tiempo total**: `02 h : 00 m`
