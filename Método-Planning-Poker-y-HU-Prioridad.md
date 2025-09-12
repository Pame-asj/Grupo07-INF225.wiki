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
| **HU002** | Carga de resultados oficiales (Mineduc) | **5** | Ingesta + validaciones de esquema/tipos + mapeos; datos externos |
| **HU003** | Gráficos por etiquetas (docente) | **3** | Agregaciones por etiqueta + filtros + visualización |
| **HU004** | Exportar reportes (PDF/Excel) | **5** | Generación de archivo + formato + filtros aplicados; librerías gestión de archivos. |
| **HU005** | Compartir ensayo en Google Classroom | **2** | Generar y exponer un enlace directo del ensayo para copiar/pegar en Classroom (sin integración OAuth ni APIs). |

---
## HU Prioridad
Elegimos la HU001 (Preguntas libres + etiquetas) como prioridad porque es el requerimiento base del cliente para habilitar la práctica por contenido, y de ella dependen directamente las HUs futuras (por ejemplo, práctica por etiquetas del estudiante, gráficos por etiquetas para docente y estudiante, y exportación de reportes por etiqueta). Además, tiene alto impacto y bajo esfuerzo (3 SP): introduce etiquetas ("libre"), valida que las preguntas libres estén bien etiquetadas, datos consistentes para filtros, métricas y visualizaciones posteriores, reduciendo riesgo y es base en etapas siguientes.

## Descomposición en tareas (WBS) — HU-001

- **T1. Modelo** `00 h : 35 m`
  - Incorporar un **indicador de “pregunta libre”** y una **relación de etiquetas** para la pregunta (si aún no existen).
  - Habilitar **consultas** que permitan obtener preguntas libres y filtrarlas por etiquetas.
  - **DoD**: migraciones aplicadas y datos previos intactos.

- **T2. Formularios (Docente)** `01 h : 10 m`
  - Actualizar el formulario de preguntas para **mostrar el indicador “libre”** y **seleccionar etiquetas**.
  - Validación: si la pregunta se marca como **libre**, **requiere al menos una etiqueta**.  
  - Mejora: si no hay etiquetas seleccionadas, **aceptar temas como respaldo** y generar las etiquetas correspondientes.
  - **DoD**: los errores se muestran en pantalla; al editar, los campos cargan valores previos y se puede **marcar o desmarcar** “libre”.

- **T3. Vistas y permisos** `01 h : 00 m`
  - Asegurar que crear/editar pregunta **guarde** el indicador “libre”, las etiquetas y las alternativas.
  - Incorporar un **filtro visual** en el listado para **mostrar solo preguntas libres**.
  - Agregar vistas para **crear temas** y **crear etiquetas**, con retorno al Banco de Preguntas.
  - **Permisos**: el Banco de Preguntas queda **restringido a docentes**; estudiantes no acceden a edición.
  - **DoD**: un usuario estudiante no ve ni puede modificar el estado “libre”.

- **T4. Templates (Docente)** `00 h : 45 m`
  - En el formulario, **mostrar** el indicador “libre”, la selección de etiquetas y los mensajes de error.
  - En el listado, **incluir columnas** de Temas, Etiquetas y estado Libre, además del **filtro “Solo libres”**.
  - Agregar **botones** para crear tema y crear etiqueta.
  - **DoD**: al editar, el cambio de “libre” se refleja en el listado.

- **T5. Pruebas manuales** `00 h : 30 m`
  - Crear, editar y eliminar preguntas; **marcar** y **desmarcar** como libres y verificar el comportamiento.
  - Probar el **filtro de solo libres**.
  - Crear **Temas** y **Etiquetas** desde los botones y confirmarlo en el formulario/listado.
  - **DoD**: checklist de pruebas marcada en el issue con notas o capturas.

- **T6. Subir a Git** `00 h : 10 m`
 - Registrar cambios y abrir una Pull Request con **resumen de tareas y tiempos**.


**Tiempo total (aprox) 4 h : 10 m**

