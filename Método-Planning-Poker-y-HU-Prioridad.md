## Escala propuesta de Story Points
Usaremos: **1, 2, 3, 5, 8** (mayor número = más esfuerzo/incertidumbre).

- **1 SP**: muy pequeño, baja complejidad, sin riesgos.  
- **2 SP**: pequeño, algunos detalles, baja incertidumbre.  
- **3 SP**: mediano, varias tareas, integración simple.  
- **5 SP**: grande, múltiples componentes o dependencias, riesgos moderados.  
- **8 SP**: muy grande/alto riesgo; conviene **dividir** en HUs más chicas.

---

## Estimación de HUs


| ID | Título (resumen) | SP | Justificación breve |
|---|---|---:|---|
| **HU001** | Preguntas “libres” + etiquetas (docente) | **3** | Form + validación + listado + filtro; ya avanzado en el repo; bajo riesgo. |
| **HU002** | Carga de resultados oficiales (Mineduc) | **8** | Ingesta + validaciones de esquema/tipos + mapeos + auditoría; datos externos → alta incertidumbre. **Candidata a dividir.** |
| **HU003** | Gráficos por etiquetas (docente) | **5** | Agregaciones por etiqueta + filtros + visualización; requiere queries y UI. |
| **HU004** | Exportar reportes (PDF/Excel) | **5** | Generación de archivo + formato + filtros aplicados; librerías (reportlab/xlsxwriter/CSV). |
| **HU005** | Compartir ensayo en Google Classroom | **2** | Generar y exponer un enlace directo del ensayo para copiar/pegar en Classroom (sin integración OAuth ni APIs). |


## Descomposición en tareas (WBS) - HU001

- **T1. Modelo**
  - Añadir `Pregunta.is_free: bool` y `Pregunta.tags: M2M(Tag)` (si no existe).
  - Helpers de consulta: `Pregunta.libres()` y `libres_por_tags(...)`.
- **T2. Formularios (Docente)**
  - `PreguntaForm`: campos `is_free` y `tags`; validación “si es libre ⇒ ≥1 etiqueta”.
  - **Mejora**: si no hay `tags`, permitir usar `temas` como respaldo y **autogenerar tags** (slugify).
- **T3. Vistas**
  - Crear/editar pregunta: persistencia de `is_free`, `tags` y `opciones`.
  - Listado con filtro para mostrar solo libres.
  - Vistas de **crear tema** y **crear etiqueta (tag)**.
- **T4. Templates (Docente)**
  - `preguntas/formulario.html`: mostrar `is_free`, `tags`, mensajes de error.
  - `preguntas/listar.html`: columnas **Temas**, **Etiquetas**, **Libre** + filtro **Solo libres**.
  - Botones **Crear tema** y **Crear etiqueta**.
- **T5. Pruebas manuales**
  - Crear/editar/eliminar preguntas; marcar como libres; filtrar; crear temas y etiquetas.
- **T6. Sibir**
  - Subir a git


## Justificación elección HU001

Consideramos HU001 es la más importante porque entrega valor pedagógico clave, tiene alto impacto en los usuarios finales y bajo riesgo técnico, junto con ser una historia de usuario clave para el desarrollo de graficos y estudios que se realizarán en futuras adiciones. 