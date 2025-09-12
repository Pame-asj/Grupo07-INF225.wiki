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
| **HU-001** | Preguntas “libres” + etiquetas (docente) | **3** | Form + validación + listado + filtro; ya avanzado en el repo; bajo riesgo. |
| **HU-002** | Práctica por etiquetas (estudiante) | **5** | Vista de selección, generación de práctica, navegación/resolución, guardado de intentos. |
| **HU-003** | Carga de resultados oficiales (Mineduc) | **8** | Ingesta + validaciones de esquema/tipos + mapeos + auditoría; datos externos → alta incertidumbre. **Candidata a dividir.** |
| **HU-004-A** | Gráficos por etiquetas (docente) | **5** | Agregaciones por etiqueta + filtros + visualización; requiere queries y UI. |
| **HU-004-B** | Gráficos por etiquetas (estudiante) | **3** | Similar a docente pero solo datos personales; menor complejidad. |
| **HU-005** | Exportar reportes (PDF/Excel) | **5** | Generación de archivo + formato + filtros aplicados; librerías (reportlab/xlsxwriter/CSV). |
| **HU-006** | Compartir ensayo en Google Classroom | **2** |  |
